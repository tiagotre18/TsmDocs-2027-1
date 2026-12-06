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
1. Funciones auxiliares de introspección (_run_ros2_cli y _is_valid_ros_name)

    _run_ros2_cli ejecuta subprocesos de ros2 <comando> con subprocess.run, captura la salida estándar, aplica un timeout de 5 segundos y maneja errores de ejecución o tiempo agotado para que un fallo en la CLI no tumbe el agente.

    _is_valid_ros_name valida mediante expresión regular que nombres de paquetes, tópicos, nodos, servicios o interfaces contengan únicamente caracteres permitidos y no inicien con -, previniendo argumentos malformados o inyección de opciones en la línea de comandos.

2. Cada función decorada con @tool expone una capacidad concreta al modelo de lenguaje para consultar el sistema:

    - Entorno: get_ros_distro (lee ROS_DISTRO) y get_domain_id (lee ROS_DOMAIN_ID, por defecto '0').

    - Listado general y de Dofbot: list_topics, list_nodes, list_services, list_actions y list_dofbot_packages (filtra paquetes cuyo nombre contiene dofbot).

    - Inspección específica: list_package_executables, get_topic_info (-v), get_node_info, get_service_type y show_interface_definition.

3. Inicialización del nodo y del agente (DofbotAIAgent.__init__ y _init_llm)

    - Declara los parámetros de ROS 2: provider (por defecto 'ollama'), model (por defecto 'nemotron-3.5-bolt:latest'), base_url (por defecto '[http://172.16.8.184:11434/](http://172.16.8.184:11434/)'), enable_thinking (True) y reasoning_budget (2048).

    - _init_llm selecciona y construye el modelo según el proveedor: init_chat_model para ollama, openai y anthropic, o ChatNVIDIA para nvidia (verificando NVIDIA_AI_API_KEY).

    - Registra la lista de 12 herramientas, define el system_prompt que instruye al asistente a encadenar herramientas cuando haga falta y responder de forma concisa, crea la memoria con InMemorySaver() y arma el grafo del agente con create_agent(...).

    - Registra el ActionServer en 'agent_prompt' y el servicio 'clear_session'.

4. Gestión de metas, sesiones y streaming (goal_callback, cancel_callback, clear_session_callback, _extract_thinking_and_text y execute_callback)

    - goal_callback rechaza prompts vacíos y acepta metas válidas asociándolas a un session_id (o 'default' si viene vacío).

    - cancel_callback acepta solicitudes de cancelación de la meta activa.

    - clear_session_callback elimina los checkpoints del thread_id correspondiente en self.checkpointer y responde con éxito o error.

    - _extract_thinking_and_text normaliza tanto los content_blocks estandarizados de LangChain como el contenido de texto plano y reasoning_content en additional_kwargs, separando el razonamiento del texto final.

    - execute_callback transmite el flujo del agente con self.agent.stream(stream_mode="messages"):

        - Verifica si se solicitó cancelación (goal_handle.is_cancel_requested) para marcar la meta como cancelada.

        - Si el evento proviene del nodo "tools", publica feedback indicando qué herramienta se ejecutó.

        - Si proviene del nodo "model", anuncia llamadas a herramientas, transmite fragmentos de razonamiento (Thinking...) en feedback_msg.thinking y acumula los fragmentos de respuesta final.

        - Al terminar, marca la meta como succeed() y devuelve result.response y result.success = True (o abort() si ocurre una excepción).

5. Arranque del nodo (init_node)

    Inicializa rclpy, instancia DofbotAIAgent('dofbot_ai_agent'), lo añade a un MultiThreadedExecutor, mantiene el bucle con executor.spin() hasta KeyboardInterrupt y limpia el nodo y rclpy al finalizar.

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
1. Herramientas de introspección del entorno (get_ros_distro y get_domain_id)

    Ambas funciones están decoradas con @tool para convertir funciones normales de Python en herramientas invocables por el modelo de lenguaje.

    get_ros_distro lee os.environ.get('ROS_DISTRO') y devuelve la distribución activa de ROS 2 o un mensaje indicando que la variable no está definida.

    get_domain_id consulta os.environ.get('ROS_DOMAIN_ID', '0'), devolviendo el identificador de dominio configurado o '0' por defecto.

2. Inicialización del nodo y del agente (DofbotAIAgent.__init__ y _init_llm)

    El constructor hereda de Node, declara los parámetros provider, model y base_url y lee sus valores como cadenas.

    Por otro lado _init_llm normaliza provider a minúsculas y usa init_chat_model con temperature=0 para reducir la variabilidad en las respuestas y favorecer el uso preciso de herramientas:
     - model_provider='ollama' y base_url, requiere un modelo con soporte nativo de tool calling.
     - openai y anthropic inicializan el modelo correspondiente leyendo sus respectivas claves API desde las variables de entorno.
     - Y en caso de tener otro proveedor lanza ValueError indicando los proveedores soportados en este script (ollama, openai o anthropic).

    Define la lista self.tools con ambas herramientas, redacta un system_prompt con instrucciones y ejemplos breves de salida para que el agente responda de forma concisa, y crea el agente mediante create_agent(model=self.llm, tools=self.tools, system_prompt=system_prompt) (sin checkpointer de memoria persistente).

    Registra la suscripción a /agent/prompt y el publicador a /agent/response con cola de tamaño 10.

3. Ejecución de consultas y manejo de mensajes (query_agent y prompt_callback)

    query_agent invoca self.agent.invoke({"messages": [{"role": "user", "content": user_input}]}), toma el último mensaje de result["messages"] y extrae su contenido ya sea como atributo .text o convirtiendo .content a cadena. Si ocurre una excepción, registra el error con self.get_logger().error(...) y devuelve un mensaje con el prefijo "Error:".

    prompt_callback registra la consulta entrante, llama a self.query_agent(msg.data), registra la respuesta, construye un mensaje std_msgs.msg.String con response_msg.data = reply y lo publica en /agent/response.

4. Ciclo de vida del nodo (init_node)

    Inicializa rclpy, crea la instancia DofbotAIAgent('dofbot_ai_agent'), ejecuta rclpy.spin(node) para atender los mensajes entrantes, captura KeyboardInterrupt para una salida limpia y en el bloque finally destruye el nodo y apaga rclpy.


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
1. Inicialización y espera de servidores (DofbotAgentClient.__init__ y wait_for_servers)

    - El constructor hereda de Node con el nombre 'dofbot_agent_client', almacena session_id (por defecto 'user_1') e inicializa el ActionClient para 'agent_prompt' y el cliente de servicio para 'clear_session'.

    - También define _thinking_buffer y _is_thinking para controlar el renderizado en una sola línea de los fragmentos de razonamiento recibidos.

    - wait_for_servers registra un mensaje informativo y espera de forma bloqueante (wait_for_server() y wait_for_service()) hasta que ambos extremos estén disponibles en el grafo de ROS 2.

2. Renderizado en una línea del razonamiento y feedback (_print_single_line_thinking, _finish_thinking_line y feedback_callback)

    - _print_single_line_thinking limpia retornos de carro y saltos de línea del token recibido, lo acumula en _thinking_buffer, calcula el ancho disponible según shutil.get_terminal_size y reescribe la misma línea en consola (\r\033 2K) mostrando solo los últimos caracteres que caben en pantalla.

    - _finish_thinking_line limpia la línea temporal de razonamiento en cuanto deja de llegar thinking o antes de mostrar un estado o respuesta final, restableciendo el buffer y la bandera _is_thinking.

    - feedback_callback inspecciona feedback_msg.feedback: si hay contenido en fb.thinking, llama a _print_single_line_thinking; en caso contrario, si fb.status tiene valor y es distinto de "Thinking...", limpia la línea de razonamiento e imprime el estado con formato [Status].

3. Envío de prompts y limpieza de sesión (send_prompt y clear_session)

    - send_prompt reinicia el estado de thinking, construye AgentPrompt.Goal() con prompt y self.session_id, envía la meta de forma asíncrona (send_goal_async) registrando self.feedback_callback y espera la aceptación con rclpy.spin_until_future_complete.

    - Si la meta es rechazada (not goal_handle.accepted), informa el error y retorna. Si es aceptada, espera el resultado (get_result_async()), cierra la línea de thinking y muestra result.response en verde si result.success es verdadero o el mensaje de fallo en rojo en caso contrario.

   -  clear_session construye ClearSession.Request() con self.session_id, llama al servicio de forma asíncrona (call_async), espera la respuesta y muestra el mensaje resultante.

4. Bucle interactivo por consola (init_node)

    - Inicializa rclpy, toma sys.argv[1] como session_id (o "user_1" si no se pasa argumento), crea el cliente y espera a los servidores.

    - Imprime las instrucciones de uso ('/clear' para limpiar la memoria de sesión y 'exit', 'quit' o Ctrl+C para salir) y entra en un bucle while rclpy.ok(): que lee la entrada del usuario, despacha /clear, sale si se pide o invoca client.send_prompt(user_input).

    - Captura KeyboardInterrupt y EOFError para salir limpiamente, y en finally destruye el nodo y apaga rclpy.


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