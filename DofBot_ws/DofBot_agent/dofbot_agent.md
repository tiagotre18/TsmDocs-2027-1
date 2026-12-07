# Documentación de dofbot_agent para el Entorno ROS 2 Jazzy

| Código | Description |
| ------:| ----------- |
| **Asignatura** | Temas Selectos de Mecatrónica: Formación de Desarrolladores de Robótica e Inteligencia Artificial |
| **TSM-2027-1** | Proyecto de Documentación Técnica |
| **TsmDocs-2027-1** | Sistema Robótico DOFBOT - Paquete de Configuración y Descripción del Entorno en ROS 2 |

## Contenido

- Objetivo
- Introducción
- Desarrollo
    - ai_agent_action_srv
    - ai_agent
    - dofbot_agent_client
- Análisis de Resultados
- Conclusiones
- Autor
- Referencias

---

# Objetivos
- Documentar la arquitectura y flujo del agente.


     Registrar cómo opera el nodo principal (DofbotAIAgent) mediante la acción /agent_prompt, su manejo de memoria por session_id, el reporte de estado/razonamiento y la limpieza de sesión con /clear_session.

- Documentar las herramientas de introspección disponibles.


     Detallar las capacidades del agente para consultar variables de entorno (ROS_DISTRO, ROS_DOMAIN_ID), listar nodos, tópicos, servicios, acciones y paquetes relacionados con Dofbot, e inspeccionar interfaces y nodos.

- Documentar las interfaces de comunicación.


     Dejar asentado el uso del cliente interactivo por terminal (DofbotAgentClient) y del flujo basado en tópicos (/agent/prompt y /agent/response) para referencia y mantenimiento del proyecton.

        
     

---

# Introducción

En este documento se presentará la documentación técnica del paquete dofbot_agent, desarrollado dentro del entorno ROS 2 Jazzy con el propósito de integrar un agente basado en Modelos de Lenguaje Grande (LLMs) para asistir en la inspección y diagnóstico del sistema y del grafo computacional de ROS 2. A lo largo de las siguientes secciones se detallará la estructura y funcionamiento de los tres archivos principales del paquete (ai_agent.py, ai_agent_action_srv.py y dofbot_agent_client.py), explicando cómo el LLM opera como motor de razonamiento dentro de un agente que coordina herramientas, parámetros de configuración, memoria por sesión e interfaces de comunicación de ROS 2.

En primer lugar, se abordará la implementación inicial en ai_agent.py, donde el nodo DofbotAIAgent emplea tópicos de ROS 2 (/agent/prompt y /agent/response) para recibir consultas en texto, invocar al agente con herramientas decoradas con tool (como ROS_DISTRO y ROS_DOMAIN_ID) y publicar respuestas mediante parámetros configurables de proveedor (ollama, openai o anthropic) y modelo. Posteriormente, se analizará la evolución de esta arquitectura en ai_agent_action_srv.py hacia un servidor de acciones de ROS 2 (/agent_prompt) con ejecutor multihilo (MultiThreadedExecutor), donde se expondrá cómo las acciones permiten monitorear metas con feedback en tiempo real (estado y razonamiento), obtener resultados y gestionar cancelaciones o abortos, además de conservar el contexto por session_id (InMemorySaver) y habilitar el servicio /clear_session para limpiar la memoria de una sesión. Finalmente, se describirá el funcionamiento de dofbot_agent_client.py, que implementa el cliente interactivo (DofbotAgentClient) encargado de enviar prompts desde consola, visualizar el progreso del razonamiento en tiempo real y administrar la sesión del usuario.

---

# Desarrollo

## ai_agent_action_srv

### Descripción General

ai_agent_action_srv define el nodo principal DofbotAIAgent, el cual implementa un agente de inteligencia artificial en ROS 2 expuesto como un servidor de acciones (/agent_prompt) acompañado de un servicio (/clear_session) para limpiar la memoria de conversación.

A diferencia de una consulta simple sin estado, este script combina ROS 2 con LangChain y LangGraph para que el agente pueda:

- Conectarse a distintos proveedores de LLM, en este caso soporta ollama (por defecto hacia un servidor en red), openai, anthropic y nvidia (ChatNVIDIA), configurables mediante parámetros de ROS 2 y variables de entorno.

- Inspeccionar el entorno y el grafo de ROS 2, el cual ejecuta comandos seguros de la CLI ros2 mediante herramientas decoradas con @tool para consultar variables de entorno, listar nodos, tópicos, servicios, acciones y paquetes dofbot, o revisar información detallada de nodos, tópicos, servicios e interfaces.

- Mantener memoria por sesión y almacena el historial de mensajes por session_id (thread_id) usando InMemorySaver.

- Transmitir progreso en tiempo real, ya que envía feedback continuo al cliente con el estado actual, la ejecución o llamada de herramientas y los bloques de razonamiento (thinking) antes de entregar la respuesta final.

---

### Código Fuente

```
#!/usr/bin/env python3

import os
import subprocess
import re 

import rclpy
from rclpy.node import Node
from rclpy.action import ActionServer, CancelResponse, GoalResponse
from rclpy.callback_groups import ReentrantCallbackGroup
from rclpy.executors import MultiThreadedExecutor

from langchain.tools import tool
from langchain.chat_models import init_chat_model
from langchain.agents import create_agent
from langgraph.checkpoint.memory import InMemorySaver
from langchain_nvidia_ai_endpoints import ChatNVIDIA

from dofbot_interfaces.action import AgentPrompt
from dofbot_interfaces.srv import ClearSession

def _run_ros2_cli(args: list[str], label: str) -> str:
    """Helper to execute a ros2 CLI introspection command safely."""
    try:
        result = subprocess.run(
            ['ros2', *args],
            capture_output=True,
            text=True,
            check=True,
            timeout=5.0,
        )
        output = result.stdout.strip()
        if not output:
            return f"No {label} found."
        return f"Available ROS 2 {label}:\n{output}"
    except subprocess.TimeoutExpired:
        return f"Error listing {label}: ros2 CLI command timed out."
    except subprocess.CalledProcessError as e:
        err = e.stderr.strip() if e.stderr else str(e)
        return f"Error listing {label}: {err}"
    except Exception as e:
        return f"Error listing {label}: {str(e)}"

def _is_valid_ros_name(name: str) -> bool:
    """Validate that a ROS 2 identifier (package, topic, node, service) contains safe characters."""
    return bool(name and not name.startswith('-') and re.match(r'^[a-zA-Z0-9_/~]+$', name))

@tool
def get_ros_distro() -> str:
    """Get the current ROS 2 distribution name from the ROS_DISTRO environment variable."""
    ros_distro = os.environ.get('ROS_DISTRO')
    if ros_distro:
        return f"Current ROS distribution: {ros_distro}"
    return "The ROS_DISTRO environment variable is not set."


@tool
def get_domain_id() -> str:
    """Get the current ROS_DOMAIN_ID. Defaults to 0 if not set."""
    domain_id = os.environ.get('ROS_DOMAIN_ID', '0')
    return f"Current ROS domain ID: {domain_id}"

@tool
def list_topics() -> str:
    """List all available ROS 2 topics currently active in the system."""
    return _run_ros2_cli(['topic', 'list'], 'topics')


@tool
def list_nodes() -> str:
    """List all running ROS 2 nodes currently active in the system."""
    return _run_ros2_cli(['node', 'list'], 'nodes')

@tool
def list_services() -> str:
    """List all available ROS 2 services currently active in the system."""
    return _run_ros2_cli(['service', 'list'], 'services')

@tool
def list_actions() -> str:
    """List all available ROS 2 actions currently active in the system."""
    return _run_ros2_cli(['action', 'list'], 'actions')

@tool
def list_dofbot_packages() -> str:
    """List all installed ROS 2 packages related to Dofbot (matching 'dofbot')."""
    try:
        result = subprocess.run(
            ['ros2', 'pkg', 'list'],
            capture_output=True,
            text=True,
            check=True,
            timeout=5.0,
        )
        dofbot_pkgs = [
            line.strip()
            for line in result.stdout.splitlines()
            if 'dofbot' in line.lower()
        ]
        if not dofbot_pkgs:
            return "No Dofbot ROS 2 packages found."
        return "Available Dofbot ROS 2 packages:\n" + "\n".join(dofbot_pkgs)
    except subprocess.TimeoutExpired:
        return "Error listing Dofbot packages: ros2 CLI command timed out."
    except subprocess.CalledProcessError as e:
        err = e.stderr.strip() if e.stderr else str(e)
        return f"Error listing Dofbot packages: {err}"
    except Exception as e:
        return f"Error listing Dofbot packages: {str(e)}"

@tool
def list_package_executables(package_name: str) -> str:
    """List all executables available inside a specific ROS 2 package.

    Args:
        package_name: Name of the ROS 2 package (e.g., 'dofbot_interfaces' or 'demo_nodes_cpp').
    """
    pkg = package_name.strip()
    if not _is_valid_ros_name(pkg):
        return f"Invalid package name: '{package_name}'"
    return _run_ros2_cli(['pkg', 'executables', pkg], f"executables in '{pkg}'")

@tool
def get_topic_info(topic_name: str) -> str:
    """Get detailed information about a ROS 2 topic, including message type, publisher count, and subscriber count.

    Args:
        topic_name: Full name of the ROS 2 topic (e.g., '/joint_states' or '/tf').
    """
    topic = topic_name.strip()
    if not topic.startswith('/'):
        topic = f'/{topic}'
    if not _is_valid_ros_name(topic):
        return f"Invalid topic name: '{topic_name}'"
    return _run_ros2_cli(['topic', 'info', '-v', topic], f"info for topic '{topic}'")

@tool
def get_node_info(node_name: str) -> str:
    """Get subscribers, publishers, services, and actions associated with a running ROS 2 node.

    Args:
        node_name: Full name of the running ROS 2 node (e.g., '/dofbot_ai_agent').
    """
    node = node_name.strip()
    if not node.startswith('/'):
        node = f'/{node}'
    if not _is_valid_ros_name(node):
        return f"Invalid node name: '{node_name}'"
    return _run_ros2_cli(['node', 'info', node], f"info for node '{node}'")

@tool
def get_service_type(service_name: str) -> str:
    """Get the interface type of an active ROS 2 service.

    Args:
        service_name: Full name of the ROS 2 service (e.g., '/clear_session').
    """
    srv = service_name.strip()
    if not srv.startswith('/'):
        srv = f'/{srv}'
    if not _is_valid_ros_name(srv):
        return f"Invalid service name: '{service_name}'"
    return _run_ros2_cli(['service', 'type', srv], f"type for service '{srv}'")

@tool
def show_interface_definition(interface_name: str) -> str:
    """Show the field definitions of a ROS 2 message, service, or action interface.

    Args:
        interface_name: Full interface name (e.g., 'dofbot_interfaces/action/AgentPrompt' or 'sensor_msgs/msg/JointState').
    """
    iface = interface_name.strip()
    if not _is_valid_ros_name(iface):
        return f"Invalid interface name: '{interface_name}'"
    return _run_ros2_cli(['interface', 'show', iface], f"definition for '{iface}'")
    

class DofbotAIAgent(Node):
    def __init__(self, node_name: str = 'dofbot_ai_agent'):
        super().__init__(node_name)

        self.declare_parameter('provider', 'ollama')
        # Reasoning-capable models such as DeepSeek-R1/Qwen3 on Ollama, OpenAI o-series/GPT-5, or Claude with extended thinking
        self.declare_parameter('model', 'nemotron-3.5-bolt:latest') #'gemma4:26b'
        self.declare_parameter('base_url', 'http://172.16.8.184:11434/')    # 'http://localhost:11434'
        self.declare_parameter('enable_thinking', True)
        self.declare_parameter('reasoning_budget', 2048)

        provider = self.get_parameter('provider').get_parameter_value().string_value
        model_name = self.get_parameter('model').get_parameter_value().string_value
        base_url = self.get_parameter('base_url').get_parameter_value().string_value
        enable_thinking = self.get_parameter('enable_thinking').get_parameter_value().bool_value
        reasoning_budget = self.get_parameter('reasoning_budget').get_parameter_value().integer_value

        self.llm = self._init_llm(
            provider=provider,
            model_name=model_name,
            base_url=base_url,
            enable_thinking=enable_thinking,
            reasoning_budget=reasoning_budget,
        )
        self.tools = [
            get_ros_distro,
            get_domain_id,
            list_topics,
            list_nodes,
            list_services,
            list_actions,
            list_dofbot_packages,
            list_package_executables,
            get_topic_info,
            get_node_info,
            get_service_type,
            show_interface_definition,
        ]

        system_prompt = (
            "You are a ROS 2 system information assistant. "
            "You can inspect the ROS 2 environment, packages, and active computation graph using these tools:\n"
            "- get_ros_distro: Get the current ROS distribution name\n"
            "- get_domain_id: Get the current ROS_DOMAIN_ID\n"
            "- list_topics: List all available ROS 2 topics\n"
            "- list_nodes: List all running ROS 2 nodes\n"
            "- list_services: List all available ROS 2 services\n"
            "- list_actions: List all available ROS 2 actions\n"
            "- list_dofbot_packages: List all installed Dofbot ROS 2 packages\n"
            "- list_package_executables(package_name): List executables inside a specific ROS 2 package\n"
            "- get_topic_info(topic_name): Get message type, publishers, and subscribers for a topic\n"
            "- get_node_info(node_name): Get publishers, subscribers, services, and actions for a node\n"
            "- get_service_type(service_name): Get the interface type of a ROS 2 service\n"
            "- show_interface_definition(interface_name): Show the fields of a msg, srv, or action interface\n\n"
            "Chain tools when needed (for example, list Dofbot packages first before inspecting executables). "
            "Return only the necessary information and results concisely."
        )

        # InMemorySaver stores multi-turn chat history keyed by thread_id (session_id)
        self.checkpointer = InMemorySaver()

        self.agent = create_agent(
            model=self.llm,
            tools=self.tools,
            system_prompt=system_prompt,
            checkpointer=self.checkpointer
        )

        self.callback_group = ReentrantCallbackGroup()

        self._action_server = ActionServer(
            self,
            AgentPrompt,
            'agent_prompt',
            execute_callback=self.execute_callback,
            goal_callback=self.goal_callback,
            cancel_callback=self.cancel_callback,
            callback_group=self.callback_group
        )

        # Service Server to wipe session memory on demand
        self._clear_session_srv = self.create_service(
            ClearSession,
            'clear_session',
            self.clear_session_callback,
            callback_group=self.callback_group
        )

        self.get_logger().info(
            f"Dofbot AI Agent ready ({provider}:{model_name}, thinking={enable_thinking}) | "
            f"Tools: {[t.name for t in self.tools]} | "
            f"Action: /agent_prompt | Service: /clear_session"
        )

    def _init_llm(self, provider: str, model_name: str, base_url: str, enable_thinking: bool, reasoning_budget: int):
        """Initialize an Ollama, OpenAI, or Anthropic model with optional reasoning extraction."""
        provider = provider.lower()

        if provider == 'ollama':
            # reasoning=True separates <think> blocks into reasoning_content on supported models
            return init_chat_model(
                model=model_name,
                model_provider='ollama',
                base_url=base_url,
                temperature=0,
                reasoning=enable_thinking
            )
        elif provider == 'openai':
            kwargs = {"reasoning_effort": "medium"} if enable_thinking else {}
            return init_chat_model(
                model=model_name,
                model_provider='openai',
                **kwargs
            )
        elif provider == 'anthropic':
            kwargs = {"thinking": {"type": "enabled", "budget_tokens": 2048}} if enable_thinking else {}
            return init_chat_model(
                model=model_name,
                model_provider='anthropic',
                **kwargs
            )
        elif provider == 'nvidia':
            nvidia_api_key = os.environ.get('NVIDIA_AI_API_KEY')
            if not nvidia_api_key:
                raise EnvironmentError(
                    "NVIDIA_AI_API_KEY environment variable is not set."
                )

            # ChatNVIDIA expects the base '/v1' URL and appends '/chat/completions' internally
            raw_url = 'https://integrate.api.nvidia.com/v1' # base_url.strip() or 'https://integrate.api.nvidia.com/v1'
            nvidia_base_url = raw_url.removesuffix('/chat/completions')

            effective_budget = reasoning_budget if enable_thinking else 0
            selected_model = model_name or 'nvidia/nemotron-3.5-super-vl-120b-a12'

            return ChatNVIDIA(
                model=selected_model,
                api_key=nvidia_api_key,
                base_url=nvidia_base_url,
                temperature=0.1,
                top_p=0.9,
                max_completion_tokens=8192,
                model_kwargs={"reasoning_budget": effective_budget},
            )
        else:
            raise ValueError(
                f"Unsupported provider '{provider}'. Use 'nvidia', 'ollama', 'openai', or 'anthropic'."
                )

    def clear_session_callback(self, request, response):
        """Wipe stored conversation checkpoints for the requested session_id."""
        session_id = request.session_id.strip() or "default"
        try:
            self.checkpointer.delete_thread(session_id)
            response.success = True
            response.message = f"Session '{session_id}' memory cleared."
            self.get_logger().info(response.message)
        except Exception as e:
            response.success = False
            response.message = f"Failed to clear session '{session_id}': {str(e)}"
            self.get_logger().error(response.message)
        return response    

    def goal_callback(self, goal_request):
        if not goal_request.prompt.strip():
            self.get_logger().warn("Rejected empty prompt goal.")
            return GoalResponse.REJECT
        session = goal_request.session_id.strip() or "default"
        self.get_logger().info(f"Accepted goal [session='{session}']: '{goal_request.prompt}'")
        return GoalResponse.ACCEPT

    def cancel_callback(self, goal_handle):
        self.get_logger().info("Received cancel request for active prompt.")
        return CancelResponse.ACCEPT

    def _extract_thinking_and_text(self, token) -> tuple[str, str]:
        """Extract normalized reasoning/thinking chunks and final text chunks from an AIMessageChunk."""
        thinking_parts = []
        text_parts = []

        # 1. Check LangChain 1.x standardized content_blocks
        if hasattr(token, "content_blocks") and token.content_blocks:
            for block in token.content_blocks:
                b_type = block.get("type")
                if b_type in ("reasoning", "thinking"):
                    thinking_parts.append(block.get("reasoning") or block.get("thinking") or "")
                elif b_type == "text":
                    text_parts.append(block.get("text", ""))
        else:
            # 2. Fallback for raw string content + additional_kwargs['reasoning_content']
            if isinstance(token.content, str) and token.content:
                text_parts.append(token.content)
            extra_reasoning = getattr(token, "additional_kwargs", {}).get("reasoning_content")
            if extra_reasoning:
                thinking_parts.append(extra_reasoning)

        return "".join(thinking_parts), "".join(text_parts)

    def execute_callback(self, goal_handle):
        feedback_msg = AgentPrompt.Feedback()
        result = AgentPrompt.Result()

        # Fall back to 'default' if the client leaves session_id empty
        session_id = goal_handle.request.session_id.strip() or "default"
        config = {"configurable": {"thread_id": session_id}}

        feedback_msg.status = f"Processing prompt in session '{session_id}'..."
        feedback_msg.thinking = ""
        goal_handle.publish_feedback(feedback_msg)

        final_reply_chunks = []

        try:
            # stream_mode="messages" yields (token, metadata) tuples in real time
            for token, metadata in self.agent.stream(
                {"messages": [{"role": "user", "content": goal_handle.request.prompt}]},
                config=config,
                stream_mode="messages"
            ):
                if goal_handle.is_cancel_requested:
                    goal_handle.canceled()
                    result.response = "Prompt execution canceled by client."
                    result.success = False
                    return result

                node_name = metadata.get("langgraph_node", "")

                # Tool execution output node
                if node_name == "tools":
                    tool_name = getattr(token, "name", "tool")
                    feedback_msg.status = f"Executed tool: {tool_name}"
                    feedback_msg.thinking = ""
                    goal_handle.publish_feedback(feedback_msg)
                    continue

                # LLM generation node
                if node_name == "model":
                    # Announce tool call requests as status feedback
                    if getattr(token, "tool_call_chunks", None):
                        for tc in token.tool_call_chunks:
                            if tc.get("name"):
                                feedback_msg.status = f"Calling tool: {tc['name']}"
                                feedback_msg.thinking = ""
                                goal_handle.publish_feedback(feedback_msg)

                    thinking_text, answer_text = self._extract_thinking_and_text(token)

                    if thinking_text:
                        feedback_msg.status = "Thinking..."
                        feedback_msg.thinking = thinking_text
                        goal_handle.publish_feedback(feedback_msg)

                    if answer_text:
                        final_reply_chunks.append(answer_text)

            final_reply = "".join(final_reply_chunks).strip()
            goal_handle.succeed()
            result.response = final_reply
            result.success = True
            self.get_logger().info(f"Goal succeeded [session='{session_id}']: {final_reply}")
            return result

        except Exception as e:
            self.get_logger().error(f"Agent execution failed: {e}")
            goal_handle.abort()
            result.response = f"Error: {str(e)}"
            result.success = False
            return result


def init_node(args=None):
    rclpy.init(args=args)
    node = DofbotAIAgent('dofbot_ai_agent')

    executor = MultiThreadedExecutor()
    executor.add_node(node)

    try:
        executor.spin()
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.shutdown()


if __name__ == '__main__':
    init_node()

```

---

### Análisis del Código


#### Interfaces y dependencias principales

En la acción expuesta al enviar una meta, el cliente aporta el prompt del usuario y el session_id para asociar la conversación a un hilo de memoria, durante la ejecución, el servidor publica mensajes de feedback con status  y thinking, donde  al finalizar devuelve  la respuesta textual y success indicando si la operación concluyó correctamente o falló/se canceló. Se usa una acción en lugar de un simple tópico o servicio porque consultar un modelo de lenguaje y ejecutar herramientas puede tardar varios segundos y conviene monitorear el avance, recibir feedback o cancelar la tarea.


El servicio expuesto expone un servicio de ROS 2 basado en dofbot_interfaces/srv/ClearSession que permite a un cliente solicitar el borrado del historial conversacional almacenado para un session_id específico (o 'default' si se omite) dentro del checkpointer en memoria, devolviendo una confirmación de éxito o error.

Por otro lado MultiThreadedExecutor y ReentrantCallbackGroup,al trabajar con una acción que puede tardar en responder  y un servicio que puede invocarse en cualquier momento para limpiar la sesión, un ejecutor de un solo hilo podría quedarse bloqueado. Combinar MultiThreadedExecutor con ReentrantCallbackGroup permite que los callbacks del servidor de acciones y del servicio se atiendan de forma concurrente sin trabar el nodo.


Dependencias importantes:
- rclpy es una biblioteca cliente de ROS 2 en Python para crear el nodo, parámetros, servidor de acciones, servicio, logger y ejecutores.
- langchain y langgraph proveen la interfaz unificada de modelos (init_chat_model), el decorador @tool, la construcción del agente (create_agent), la transmisión de mensajes (stream) y la memoria por sesión (InMemorySaver).
- langchain_nvidia_ai_endpoints aporta ChatNVIDIA para conectarse a modelos alojados en NVIDIA NIM / API de NVIDIA cuando se selecciona el proveedor nvidia.
- dofbot_interfaces son un paquete de interfaces personalizadas del proyecto que define la estructura de la acción AgentPrompt y del servicio ClearSession. 


---

#### Funcionamiento
1. Ejecución segura de comandos CLI y validación de identificadores. 

1. La función auxiliar _run_ros2_cli invoca ros2 mediante subprocess.run con capture_output=True, text=True, check=True y un tiempo límite de 5.0 segundos, devolviendo la salida formateada o un mensaje controlado ante TimeoutExpired, CalledProcessError o excepciones generales. Por su parte, _is_valid_ros_name comprueba que el identificador no esté vacío, no empiece con - y coincida con el patrón ^[a-zA-Z0-9_/~]+$ para evitar argumentos inválidos o inyección de opciones antes de pasar nombres a la CLI.

2. La herramienta get_ros_distro lee os.environ.get('ROS_DISTRO') e informa la distribución activa o indica que no está definida. La herramienta get_domain_id obtiene os.environ.get('ROS_DOMAIN_ID', '0') y devuelve el identificador de dominio actual del entorno.

3. Las herramientas list_topics, list_nodes, list_services y list_actions delegan en _run_ros2_cli con los subcomandos correspondientes (topic list, node list, service list y action list). Adicionalmente, list_dofbot_packages ejecuta ros2 pkg list con timeout=5.0 y filtra las líneas que contienen dofbot en minúsculas para devolver únicamente los paquetes relacionados con el brazo robótico.

4. Las herramientas list_package_executables, get_topic_info, get_node_info, get_service_type y show_interface_definition limpian el argumento recibido, anteponen / cuando corresponde en nombres de tópicos, nodos o servicios y validan el nombre con _is_valid_ros_name. Tras validar, ejecutan respectivamente ros2 pkg executables <pkg>, ros2 topic info -v <topic>, ros2 node info <node>, ros2 service type <srv> y ros2 interface show <iface>.

5. En DofbotAIAgent.__init__, el nodo declara los parámetros provider ('ollama'), model ('nemotron-3.5-bolt:latest'), base_url ('[http://172.16.8.184:11434/](http://172.16.8.184:11434/)'), enable_thinking (True) y reasoning_budget (2048). Luego extrae cada parámetro con get_parameter(...).get_parameter_value() según su tipo (string_value, bool_value o integer_value) y pasa esos valores a _init_llm.

6. El método _init_llm convierte provider a minúsculas y configura el modelo correspondiente. Para ollama usa init_chat_model con model_provider='ollama', base_url, temperature=0 y reasoning=enable_thinking; para openai y anthropic usa init_chat_model añadiendo reasoning_effort="medium" o thinking={"type": "enabled", "budget_tokens": 2048} si enable_thinking es verdadero; para nvidia exige NVIDIA_AI_API_KEY, normaliza la URL base eliminando /chat/completions, calcula effective_budget (reasoning_budget o 0) e instancia ChatNVIDIA con temperature=0.1, top_p=0.9 y max_completion_tokens=8192, lanzando EnvironmentError o ValueError si falta la clave o el proveedor no es soportado.

7. El constructor agrupa las doce herramientas @tool, redacta el system_prompt con la descripción de las herramientas y las instrucciones de encadenamiento y concisión, crea InMemorySaver() como self.checkpointer y construye self.agent mediante create_agent. Después crea un ReentrantCallbackGroup, registra el ActionServer de AgentPrompt en 'agent_prompt' y crea el servicio ClearSession en 'clear_session', registrando finalmente un mensaje informativo en el logger con proveedor, modelo, estado de razonamiento, herramientas e interfaces.

8. El método goal_callback rechaza metas con prompt vacío y acepta las válidas normalizando session_id a "default" cuando se omite. El método cancel_callback acepta solicitudes de cancelación con CancelResponse.ACCEPT, mientras que clear_session_callback normaliza session_id, llama a self.checkpointer.delete_thread(session_id) y rellena response.success y response.message manejando posibles excepciones.

9. El método _extract_thinking_and_text inspecciona token.content_blocks cuando existe para separar bloques de tipo reasoning o thinking de los bloques de tipo text. Si no hay content_blocks, recurre a token.content cuando es cadena de texto y a additional_kwargs.get("reasoning_content") para devolver una tupla con el razonamiento acumulado y el texto normalizado.

10. En execute_callback, se obtiene session_id, se arma config = {"configurable": {"thread_id": session_id}} y se publica el primer feedback_msg indicando que se procesa el prompt en la sesión. A continuación se itera sobre self.agent.stream(..., config=config, stream_mode="messages"), comprobando goal_handle.is_cancel_requested para cancelar si procede, publicando Executed tool: <nombre> cuando langgraph_node == "tools", y cuando langgraph_node == "model" anunciando llamadas en tool_call_chunks, publicando Thinking... con feedback_msg.thinking si hay razonamiento y acumulando answer_text en final_reply_chunks.

11. Al terminar el bucle de streaming sin errores, execute_callback une final_reply_chunks, llama a goal_handle.succeed(), asigna result.response y result.success = True y registra el resultado en el *logger; si ocurre una excepción, registra el error, llama a goal_handle.abort()y devuelveresult.success = False. Finalmente, init_nodeinicializarclpy, crea DofbotAIAgent('dofbot_ai_agent'), lo registra en MultiThreadedExecutor, ejecuta executor.spin()hastaKeyboardInterrupty destruye el nodo y apagarclpyenfinally`.

---

## ai_agent

### Descripción General
Aquí se define la clase DofbotAIAgent (instanciada como el nodo dofbot_ai_agent), la cual implementa una versión inicial o ligera de un agente de inteligencia artificial en ROS 2 comunicada mediante tópicos (std_msgs/msg/String).

A diferencia de ai_agent_action_srv.py, este script es más directo y sin estado persistente entre consultas:

- Tiene una interfaz por tópicos, donde recibe preguntas como mensajes de texto en /agent/prompt y publica las respuestas generadas por el agente en /agent/response.

- Puedes seleccionar el modelo y el proveedor, permitiendo configurar en tiempo de ejecución el proveedor (ollama, openai o anthropic), el modelo (por defecto gemma4:26b) y la URL base (por defecto hacia un servidor Ollama en red) mediante parámetros de ROS 2.

- Tiene herramientas básicas del entorno que integra herramientas decoradas con @tool (get_ros_distro y get_domain_id) para consultar las variables de entorno ROS_DISTRO y ROS_DOMAIN_ID.

- Hace una ejecución síncrona y sin memoria entre turno,donde construye el agente con create_agent y responde a cada mensaje recibido mediante self.agent.invoke(...) dentro de un ejecutor estándar (rclpy.spin), sin guardar historial de sesión ni reportar feedback de razonamiento en tiempo real.
### Código Fuente
```
#!/usr/bin/env python3

import os
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

# Utilizamos LangChain para interatuar entre el LLM y las herrameintas
# necesarias para el agente
# from langchain.tools import BaseTool, tool
# from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain.tools import tool
from langchain.chat_models import init_chat_model
from langchain.agents import create_agent

# 1. Define tools as standalone functions using the @tool decorator
@tool
def get_ros_distro() -> str:
    """Get the current ROS 2 distribution name from the ROS_DISTRO environment variable."""
    ros_distro = os.environ.get('ROS_DISTRO')
    if ros_distro:
        return f"Current ROS distribution: {ros_distro}"
    return "The ROS_DISTRO environment variable is not set."

@tool
def get_domain_id() -> str:
    """Get the current ROS_DOMAIN_ID. Defaults to 0 if not set."""
    domain_id = os.environ.get('ROS_DOMAIN_ID', '0')
    return f"Current ROS domain ID: {domain_id}"


class DofbotAIAgent(Node):
    def __init__(self, node_name):
        super().__init__(node_name)

        # 2. Declare ROS 2 parameters to switch LLM providers at runtime
        self.declare_parameter('provider', 'ollama')   # 'ollama', 'openai', 'anthropic'
        self.declare_parameter('model', 'gemma4:26b')    # e.g., 'gemma4:26b', 'gpt-4o-mini', 'claude-sonnet-4-5'
        self.declare_parameter('base_url', 'http://172.16.8.184:11434/')    # 'http://localhost:11434'        
        provider = self.get_parameter('provider').get_parameter_value().string_value
        model_name = self.get_parameter('model').get_parameter_value().string_value
        base_url = self.get_parameter('base_url').get_parameter_value().string_value

        # 3. Initialize the chat model using LangChain 1.5's unified factory
        self.llm = self._init_llm(provider, model_name, base_url)
        self.tools = [get_ros_distro, get_domain_id]

        system_prompt = (
            "You are a ROS 2 system information assistant. "
            "You can check ROS 2 system status using these tools:\n"
            "- get_ros_distro: Get the current ROS distribution name\n"
            "- get_domain_id: Get the current ROS_DOMAIN_ID\n\n"
            "Return only the necessary information and results. e.g.\n"
            "Human: What ROS distribution am I using?\n"
            "AI: Current ROS distribution: humble\n"
            "Human: What is my ROS domain ID?\n"
            "AI: Current ROS domain ID: 0"
        )

        # 4. Create the agent graph (replaces legacy AgentExecutor)
        self.agent = create_agent(
            model=self.llm,
            tools=self.tools,
            system_prompt=system_prompt
        )

        # 5. ROS 2 Topic interface for sending prompts and receiving replies
        self.sub = self.create_subscription(String, '/agent/prompt', self.prompt_callback, 10)
        self.pub = self.create_publisher(String, '/agent/response', 10)

        self.get_logger().info(
            f"Dofbot AI Agent initialized ({provider}:{model_name}). Listening on /agent/prompt..."
        )

    def _init_llm(self, provider: str, model_name: str, base_url: str):
        """Initialize an Ollama, OpenAI (ChatGPT), or Anthropic (Claude) model."""
        provider = provider.lower()
        if provider == 'ollama':
            # Model must support native tool calling (e.g., llama3.2, llama3.1, qwen2.5)
            return init_chat_model(
                model=model_name,
                model_provider='ollama',
                base_url=base_url,
                temperature=0
            )
        elif provider == 'openai':
            # Reads OPENAI_API_KEY from environment
            return init_chat_model(
                model=model_name,
                model_provider='openai',
                temperature=0
            )
        elif provider == 'anthropic':
            # Reads ANTHROPIC_API_KEY from environment
            return init_chat_model(
                model=model_name,
                model_provider='anthropic',
                temperature=0
            )
        else:
            raise ValueError(f"Unsupported provider '{provider}'. Use 'ollama', 'openai', or 'anthropic'.")

    def query_agent(self, user_input: str) -> str:
        """Run the LangChain 1.5 agent loop and return the final assistant text."""
        try:
            result = self.agent.invoke({
                "messages": [{"role": "user", "content": user_input}]
            })
            # In LangChain 1.5+, messages may return content as a string or structured blocks
            final_msg = result["messages"][-1]
            return final_msg.text if hasattr(final_msg, "text") else str(final_msg.content)
        except Exception as e:
            self.get_logger().error(f"Agent execution failed: {e}")
            return f"Error: {str(e)}"

    def prompt_callback(self, msg: String):
        """Process incoming String messages on /agent/prompt and publish to /agent/response."""
        self.get_logger().info(f"Received query: {msg.data}")
        reply = self.query_agent(msg.data)
        self.get_logger().info(f"Agent reply: {reply}")

        response_msg = String()
        response_msg.data = reply
        self.pub.publish(response_msg)

def init_node(args=None):
    rclpy.init(args=args)
    node = DofbotAIAgent('dofbot_ai_agent')
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        pass
    finally:
        node.destroy_node()
        rclpy.shutdown()

if __name__ == '__main__':
    init_node()

```
### Análisis del Código

#### Interfaces y dependencias principales
- La suscripción (/agent/prompt) recibe mensajes de tipo std_msgs/msg/String con el texto de la consulta del usuario y dispara el método prompt_callback, al apoyarse en un mensaje estándar de texto en lugar de una interfaz personalizada con session_id o feedback, es ideal para pruebas rápidas por consola, como publicando una vez en /agent/prompt y observando /agent/response con ros2 topic echo, aunque no ofrece seguimiento de progreso ni cancelación.

- La publicación (/agent/response) publica mensajes de tipo std_msgs/msg/String con la respuesta final producida por el agente tras procesar el prompt.

- Los parámetros de ROS 2 declaran un provider (por defecto 'ollama'), model (por defecto 'gemma4:26b') y base_url (por defecto '[http://172.16.8.184:11434/](http://172.16.8.184:11434/)') para cambiar el proveedor, modelo o endpoint sin modificar el código fuente.

Dependencias importantes:

- rclpy y std_msgs permiten crear el nodo, los parámetros, el suscriptor, el publicador, el registro de logs y el bucle de ejecución (rclpy.spin).

- langchain aporta el decorador @tool, la inicialización unificada del modelo mediante init_chat_model y la construcción del grafo del agente con create_agent.

- Las variables de entorno consultan ROS_DISTRO y ROS_DOMAIN_ID en las herramientas, y delega en el entorno las credenciales de proveedores externos como OPENAI_API_KEY o ANTHROPIC_API_KEY según corresponda.

#### Funcionamiento
1. get_ros_distro, esta función decorada con @tool lee os.environ.get('ROS_DISTRO') para obtener la distribución activa de ROS 2 en el entorno actual. Si la variable existe, devuelve una cadena indicando la distribución actual; si no está definida, retorna un mensaje explicando que ROS_DISTRO no se encuentra configurada.

2. La herramienta de consulta del identificador de dominio (get_domain_id)consulta os.environ.get('ROS_DOMAIN_ID', '0') para recuperar el dominio de ROS 2 activo. Si ROS_DOMAIN_ID no está establecida en el entorno, devuelve '0' como valor predeterminado dentro del mensaje de respuesta.

3. La declaración y lectura de parámetros del nodo (DofbotAIAgent.__init__) al instanciarse, el constructor llama a super().__init__(node_name) y declara los parámetros provider ('ollama'), model ('gemma4:26b') y base_url ('[http://172.16.8.184:11434/](http://172.16.8.184:11434/)'). A continuación lee cada uno con get_parameter(...).get_parameter_value().string_value para preparar la configuración del modelo.

4. La se lección e inicialización del modelo de lenguaje (_init_llm) convierte provider a minúsculas y utiliza init_chat_model con temperature=0 para favorecer respuestas consistentes y el uso correcto de herramientas. Para ollama pasa model, model_provider='ollama', base_url y temperature=0; para openai y anthropic invoca init_chat_model con el model_provider respectivo y temperature=0 (apoyándose en las variables de entorno de API correspondientes), mientras que para cualquier otro valor lanza ValueError indicando los proveedores admitidos.

5. Configuración de herramientas, prompt del sistema y grafo del agente. En el constructor se agrupa la lista self.tools con get_ros_distro y get_domain_id, se define system_prompt con el rol de asistente de información del sistema ROS 2 y ejemplos de formato conciso, y se construye self.agent mediante create_agent sin memoria persistente entre turnos.

6. El nodo crea una suscripción al tópico /agent/prompt de tipo String asociada a prompt_callback con tamaño de cola 10, y crea un publicador en /agent/response de tipo String también con cola 10. Al finalizar la inicialización, registra un mensaje informativo en el logger con el proveedor, el modelo y el tópico de escucha.

7. Al recibir el texto del usuario, query_agent ejecuta self.agent.invoke({"messages": [{"role": "user", "content": user_input}]}) de forma síncrona. Toma el último elemento de result["messages"], extrae final_msg.text si el atributo existe o convierte final_msg.content a str, y ante cualquier excepción registra el error con self.get_logger().error y devuelve un texto iniciando con "Error:".

8. Cuando llega un mensaje String en /agent/prompt, prompt_callback registra la consulta recibida en el *logger, llama a self.query_agent(msg.data)y anota la respuesta obtenida. Después crea un objetoString, asigna response_msg.data = replyy lo publica en/agent/response`.

9. La función init_node inicializa rclpy, instancia DofbotAIAgent('dofbot_ai_agent') y entra en rclpy.spin(node) para procesar los mensajes entrantes. Ante una interrupción por teclado (KeyboardInterrupt) captura la excepción sin detenerse abruptamente, y en el bloque finally destruye el nodo y llama a rclpy.shutdown para liberar los recursos de ROS 2.


## dofbot_agent_client
### Descripción General
Aquí se define la clase DofbotAgentClient (instanciada como el nodo dofbot_agent_client), la cual actúa como un cliente interactivo por terminal para comunicarse con el agente implementado en ai_agent_action_srv.py.

Su función es brindar una interfaz de consola sencilla y visualmente legible para conversar con el agente manteniendo la identidad de sesión:
- Envía prompts mediante acción donde se conecta con el servidor de acciones /agent_prompt (AgentPrompt) enviando el texto del usuario y el session_id activo.
- Tiene una visualización en tiempo real del razonamiento y estado donde recibe el feedback del servidor y renderiza el progreso del razonamiento (thinking) en una sola línea dinámica en la terminal, además de mostrar cambios de estado ([Status]) y la respuesta final.
- Conecta con el servicio /clear_session (ClearSession) para borrar el historial almacenado de la sesión actual mediante el comando /clear, y permite aceptar un session_id por argumento de línea de comandos (con 'user_1' como valor por defecto).
### Código Fuente
```
#!/usr/bin/env python3

import sys
import shutil
import rclpy
from rclpy.node import Node
from rclpy.action import ActionClient

from dofbot_interfaces.action import AgentPrompt
from dofbot_interfaces.srv import ClearSession


class DofbotAgentClient(Node):
    def __init__(self, session_id: str = 'user_1'):
        super().__init__('dofbot_agent_client')
        self.session_id = session_id
        self._action_client = ActionClient(self, AgentPrompt, 'agent_prompt')
        self._clear_client = self.create_client(ClearSession, 'clear_session')

        # Track streaming state for single-line thinking output
        self._thinking_buffer = ""
        self._is_thinking = False

    def wait_for_servers(self):
        self.get_logger().info("Waiting for /agent_prompt action and /clear_session service...")
        self._action_client.wait_for_server()
        self._clear_client.wait_for_service()

    def _print_single_line_thinking(self, token: str):
        """Append thinking tokens and render the tail cleanly on a single terminal line."""
        # Flatten newlines so the terminal never wraps onto a new line
        clean_token = token.replace('\r', ' ').replace('\n', ' ')
        self._thinking_buffer += clean_token
        self._is_thinking = True

        term_width = shutil.get_terminal_size((80, 20)).columns
        prefix = "\033[90m[Thinking] "
        suffix = "\033[0m"
        max_text_len = max(10, term_width - 13)

        # Keep the most recent characters that fit within the terminal width
        visible_text = self._thinking_buffer[-max_text_len:]
        sys.stdout.write(f"\r\033[2K{prefix}{visible_text}{suffix}")
        sys.stdout.flush()

    def _finish_thinking_line(self):
        """Clear the temporary thinking line once reasoning finishes."""
        if self._is_thinking:
            sys.stdout.write("\r\033[2K")
            sys.stdout.flush()
            self._thinking_buffer = ""
            self._is_thinking = False

    def feedback_callback(self, feedback_msg):
        fb = feedback_msg.feedback
        if fb.thinking:
            self._print_single_line_thinking(fb.thinking)
        elif fb.status and fb.status != "Thinking...":
            self._finish_thinking_line()
            print(f"\033[36m[Status]\033[0m {fb.status}")

    def send_prompt(self, prompt: str):
        self._thinking_buffer = ""
        self._is_thinking = False

        goal_msg = AgentPrompt.Goal()
        goal_msg.prompt = prompt
        goal_msg.session_id = self.session_id

        send_goal_future = self._action_client.send_goal_async(
            goal_msg,
            feedback_callback=self.feedback_callback
        )
        rclpy.spin_until_future_complete(self, send_goal_future)
        goal_handle = send_goal_future.result()

        if not goal_handle.accepted:
            print("\033[31m[Error]\033[0m Goal rejected by server.")
            return

        result_future = goal_handle.get_result_async()
        rclpy.spin_until_future_complete(self, result_future)
        self._finish_thinking_line()

        result = result_future.result().result
        if result.success:
            print(f"\033[32mAI:\033[0m {result.response}\n")
        else:
            print(f"\033[31m[Failed]\033[0m {result.response}\n")

    def clear_session(self):
        req = ClearSession.Request()
        req.session_id = self.session_id
        future = self._clear_client.call_async(req)
        rclpy.spin_until_future_complete(self, future)
        res = future.result()
        color = "\033[32m" if res.success else "\033[31m"
        print(f"{color}[Session]\033[0m {res.message}\n")


def init_node(args=None):
    rclpy.init(args=args)
    session_id = sys.argv[1] if len(sys.argv) > 1 else "user_1"
    client = DofbotAgentClient(session_id=session_id)
    client.wait_for_servers()

    # run as: ros2 run <your_package> dofbot_agent_client session_alpha
    print(f"\nConnected to Dofbot AI Agent (session_id='{session_id}').")
    print("Commands: '/clear' to wipe session memory, 'exit' or Ctrl+C to quit.\n")

    try:
        while rclpy.ok():
            user_input = input("You: ").strip()
            if not user_input:
                continue
            if user_input.lower() in ("exit", "quit"):
                break
            if user_input.lower() == "/clear":
                client.clear_session()
                continue

            client.send_prompt(user_input)
    except (KeyboardInterrupt, EOFError):
        print()
    finally:
        client.destroy_node()
        rclpy.shutdown()


if __name__ == '__main__':
    init_node()

```

### Análisis del Código

#### Interfaces y dependencias principales

- /agent_prompt es el cliente y utiliza rclpy.action.ActionClient con la interfaz dofbot_interfaces/action/AgentPrompt para enviar metas (prompt y session_id), recibir feedback continuo (thinking y status) y esperar el resultado final (success y response).

- El cliente de servicio, que es /clear_session, crea un cliente de servicio con dofbot_interfaces/srv/ClearSession para solicitar la limpieza del historial de conversación asociado a self.session_id cuando el usuario ejecuta /clear.

- La interfaz de consola interactiva combina lectura por input(), códigos ANSI de color para distinguir [Thinking], [Status], AI: [Session] y errores, y detección del ancho de terminal (shutil.get_terminal_size) para evitar que el texto de razonamiento desborde o llene la pantalla con saltos de línea.

Dependencias importantes:

- rclpy que gestiona el nodo, el ActionClient, el cliente de servicio, los futures y el ciclo de vida de ROS 2.

- dofbot_interfaces:aporta las definiciones de la acción AgentPrompt y del servicio ClearSession.

- La librería estándar de Python  sys permite leer el session_id desde sys.argv y escribir directamente en sys.stdout, por su parte shutil obtiene las columnas disponibles de la terminal.

#### Funcionamiento
1. Toma la clase Node con el nombre 'dofbot_agent_client', incorpora session_id con 'user_1' como base, añade el ActionClient de AgentPrompt en 'agent_prompt' y el cliente del servicio ClearSession en 'clear_session', y deja listas _thinking_buffer vacía y _is_thinking en False para ir armando la línea dinámica de razonamiento.

2. Deja un aviso en el logger indicando que aguarda por /agent_prompt y /clear_session, y luego espera paso a paso con wait_for_server() y wait_for_service() hasta que ambos extremos respondan en ROS 2.

3. Toma cada fragmento de razonamiento, le quita retornos de carro y saltos de línea para que no brinque de renglón, lo suma a _thinking_buffer, activa _is_thinking = True, mide el ancho de la terminal con shutil.get_terminal_size((80, 20)).columns, recorta el tramo final que cabe en pantalla y lo escribe encima de la misma línea con sys.stdout.write (\r\033[2K) y sys.stdout.flush().

4. Revisa si _is_thinking está activo y, si lo está, borra el renglón temporal con \r\033[2K y flush(), vacía _thinking_buffer y devuelve _is_thinking a False para dejar el espacio limpio.

5. Recibe feedback_msg.feedback, pasa fb.thinking a _print_single_line_thinking cuando viene con texto de razonamiento y, cuando llega un fb.status distinto de "Thinking...", limpia primero la línea de razonamiento y muestra el estado en cian con [Status].

6. Limpia el estado de razonamiento previo, llena AgentPrompt.Goal() con prompt y self.session_id, envía la meta mediante self._action_client.send_goal_async(..., feedback_callback=self.feedback_callback) y espera la confirmación con rclpy.spin_until_future_complete(self, send_goal_future) para obtener goal_handle.

7. Si goal_handle.accepted es falso, muestra el aviso de rechazo en rojo y corta ahí; si fue aceptada, espera goal_handle.get_result_async() con rclpy.spin_until_future_complete, cierra la línea de razonamiento con _finish_thinking_line() y presenta result.response en verde si result.success es verdadero o en rojo bajo [Failed] si no lo fue.

8. Prepara ClearSession.Request() con req.session_id = self.session_id, llama al servicio con self._clear_client.call_async(req), espera el resultado mediante rclpy.spin_until_future_complete y muestra res.message con [Session] en verde o rojo según res.success.

9. Inicializa rclpy, toma sys.argv[1] o usa "user_1" por omisión, crea DofbotAgentClient, llama a client.wait_for_servers(), imprime la guía rápida de comandos y entra en while rclpy.ok(): leyendo input("You: ").strip() para omitir vacíos, salir con "exit" o "quit", limpiar con "/clear" o enviar cada consulta con client.send_prompt(user_input).

10. Atrapa KeyboardInterrupt y EOFError para imprimir un salto de línea limpio sin dejar la consola pegada, y en el bloque finally destruye el nodo con client.destroy_node() y cierra rclpy.shutdown().


# Análisis de Resultados

En la demostración que hizo el profesor en clase sobre su máquina virtual, el agente consultaba el entorno de esa máquina mediante sus herramientas (@tool) y comandos de introspección de ROS 2 para obtener información como la distribución, el identificador de dominio, nodos, tópicos, servicios, acciones y paquetes relacionados con Dofbot, en lugar de responder con datos genéricos. Con la configuración del system prompt y temperaturas bajas (temperature=0 en ai_agent.py y en Ollama dentro de ai_agent_action_srv.py, o 0.1 en NVIDIA), el agente devolvía respuestas acotadas a lo consultado y señalaba cuando no tenía un dato o herramienta disponible en lugar de inventarlo.

En el comportamiento de los archivos del paquete se ven diferencias concretas ai_agent.py atiende mensajes en los tópicos /agent/prompt y /agent/response de manera síncrona y sin guardar historial entre consultas, mientras que ai_agent_action_srv.py y dofbot_agent_client.py emplean la acción /agent_prompt y el servicio /clear_session para conservar historial por session_id, mostrar estados y fragmentos de razonamiento en una línea de la consola y limpiar la memoria de sesión cuando se solicita.

Lo visto en clase dependió de la red de la facultad, del servidor configurado y de las credenciales disponibles en el equipo del profesor, por lo que al no contar con ese acceso o con las llaves en una máquina virtual local no es posible ejecutar las llamadas remotas, y el análisis se apoya en la revisión del código fuente y en lo observado durante la sesión.

---

# Conclusiones

### De La Parra Treviño Aldo Santiago

Al revisar el paquete, comprendemos la diferencia entre el modelo que razona y el agente que reúne las instrucciones, las herramientas y la memoria para asistir en ROS 2, ya que vimos que las herramientas permiten consultar información real del sistema y de los elementos activos del robot en lugar de responder con datos inventados, y que la configuración del comportamiento y de la temperatura ayuda a que el agente dé respuestas breves e indique cuando no cuenta con un dato o una función para obtenerlo.

### López González Pamela Citlali Atletl

Al comparar los archivos del paquete, notamos cómo cambia el funcionamiento según el tipo de comunicación de ROS 2 que se utilice donde wl archivo basado en tópicos resuelve consultas sencillas de forma directa y sin guardar historial entre mensajes, mientras que el servidor de acciones incorpora seguimiento de avances, lectura del razonamiento mientras se genera la respuesta, posibilidad de cancelar y limpieza de la memoria de conversación cuando se necesita.


### Montiel García Germán

Con el estudio del cliente de terminal junto con el servidor de acciones, observamos cómo se facilita la interacción del usuario al mantener el contexto de una conversación y ofrecer una forma rápida de borrar ese historial para empezar de nuevo. También vimos que mostrar el progreso del razonamiento en una sola línea en consola hace más cómoda la lectura mientras el modelo procesa lo que se le pide.

### Deloya Marín Erick

El análisis del código nos permitió ver cómo el agente puede configurarse para trabajar con distintos proveedores de modelos y servidores sin cambiar la lógica con la que consulta el entorno de ROS 2 donde s a su vez, entendemos que ejecutar las consultas en vivo depende de tener acceso a la red y a las credenciales del servidor correspondiente, por lo que documentar el código fuente y lo visto en clase nos permite explicar su funcionamiento aun sin poder correrlo en nuestras máquinas virtuales.

---

# Autor

| Iniciales | Integrante |
|-----------:|-----------|
| **DSPT** | De La Parra Treviño Aldo Santiago |
| **LGPCA** | López González Pamela Citlali Atletl |
| **MGG** | Montiel García Germán |
| **DME** | Deloya Marín Erick |

---

# Referencias

- Open Robotics, "ROS 2 Jazzy Jalisco Documentation," ROS.org. [En línea]. Disponible en: https://docs.ros.org/en/jazzy/

- LangChain, "LangChain Documentation," Python.LangChain.com. [En línea]. Disponible en: https://python.langchain.com/

- LangChain, "LangGraph Documentation," LangChain-AI.GitHub.io. [En línea]. Disponible en: https://langchain-ai.github.io/langgraph/

- Open Robotics, "Understanding actions — ROS 2 Documentation: Jazzy," ROS.org. [En línea]. Disponible en: https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html

- Open Robotics, "Writing an action server and client (Python) — ROS 2 Documentation: Jazzy," ROS.org. [En línea]. Disponible en: https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Writing-an-Action-Server-Client/Py.html

- Python Software Foundation, "subprocess — Subprocess management," Docs.Python.org. [En línea]. Disponible en: https://docs.python.org/3/library/subprocess.html