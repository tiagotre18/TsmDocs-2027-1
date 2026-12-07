# Documentación de Dofbot_services (`dofbot_server.py` y `dofbot_srv_client.py`)

| Código | Description |
| ------:| ----------- |
| **Asignatura** | Temas Selectos de Mecatrónica: Formación de Desarrolladores de Robótica e Inteligencia Artificial |
| **TSM-2027-1** | Proyecto de Documentación Técnica |
| **TsmDocs-2027-1** | Sistema Robótico DOFBOT - Módulo Dofbot_services (Cliente/Servidor de Estado) |

## Contenido

- Objetivo
- Introducción
- Desarrollo
  - Servidor: dofbot_server.py
  - Cliente: dofbot_srv_client.py
- Análisis de Resultados
- Conclusiones
- Autor
- Referencias

---

# Objetivo

Documentar la implementación conjunta de los scripts `dofbot_server.py` y `dofbot_srv_client.py` que integran el módulo `Dofbot_services` en ROS 2, describiendo su arquitectura cliente-servidor basada en la interfaz personalizada `GetStatus` del paquete `dofbot_interfaces` para la consulta y validación de estado del sistema robótico DOFBOT.

---

# Introducción

El presente documento describe dos nodos de ROS 2 desarrollados en Python que operan en conjunto para establecer una comunicación síncrona de tipo solicitud-respuesta mediante el servicio `dofbot_status_srv`:

- **`dofbot_server.py`**: define el nodo servidor (`dofbot_server_node`) encargado de atender peticiones de estado, procesar la información recibida y devolver la respuesta estructurada.
- **`dofbot_srv_client.py`**: define el nodo cliente (`service_client_node`) encargado de esperar la disponibilidad del servicio con reintentos temporizados, enviar la petición con el estado solicitado y registrar la respuesta obtenida.

En arquitecturas robóticas modulares, el patrón cliente-servidor de ROS 2 resulta útil para operaciones puntuales bajo demanda (como verificaciones de estado, diagnósticos o transiciones de modo), separando la lógica de atención de peticiones de los nodos que solicitan información o coordinación.

---

# Desarrollo

## Descripción General

El módulo `Dofbot_services` está compuesto por dos nodos independientes en `rclpy` que comparten el nombre de servicio `'dofbot_status_srv'` y el tipo de mensaje `GetStatus` (`dofbot_interfaces.srv`):

1. El servidor (`DofbotSrcSrv`) expone el servicio `'dofbot_status_srv'` y permanece en ejecución continua mediante `rclpy.spin(srv_node)`, esperando solicitudes entrantes.
2. El cliente (`DofbotSrvClient`) verifica cada segundo si el servicio está activo hasta agotar un contador de 3 reintentos (`__wait_count = 3`).
3. Si el servicio responde dentro del margen de espera, el cliente construye un objeto `GetStatus.Request()`, asigna `is_robot_active = is_active` (enviando `True` en `init_client`), invoca `call_async(...)` y bloquea hasta completar el futuro con `rclpy.spin_until_future_complete(...)`.
4. El servidor ejecuta `_on_status_srv_rqt(...)`, evalúa `robot_checkup_proc = not is_active` (con un bloque marcador `# TODO: Cualquier proceso que se requiera`), asigna `is_active`, `success = True` y `string_status_message = "Todo OK"`, y retorna `response`.
5. Finalmente, el cliente imprime mediante su logger los campos `is_active`, `success` y `string_status_message` cuando el resultado es válido.

---

# Servidor: dofbot_server.py

## Descripción

Este programa implementa el nodo servidor `dofbot_server_node` mediante la clase `DofbotSrcSrv`, exponiendo el servicio `dofbot_status_srv` con tipo `GetStatus` (`dofbot_interfaces.srv`) para recibir solicitudes de estado, procesar el campo `is_robot_active` y responder con la estructura definida por la interfaz.

---

## Código Fuente

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from dofbot_interfaces.srv import GetStatus


class DofbotSrcSrv(Node):
    def __init__(self, node_name):
        super().__init__(node_name)
    # creacion del servidor
        self.__status_server = self.create_service(
            GetStatus,
            'dofbot_status_srv',
            self._on_status_srv_rqt
        )
        self.get_logger().info(f"'{node_name}' inicializado, status_srv listo.")

    def _on_status_srv_rqt(self, request:GetStatus.Request, response:GetStatus.Response):
        self.get_logger().info("Recibi una petición...")
        # Tratamiento / procesamiento de la peticion
        is_active = request.is_robot_active
        # TODO: Cualquier proceso que se requiera
        robot_checkup_proc = not is_active

        # Preparación de la respuesta del servicio
        response.is_active = robot_checkup_proc
        response.success = True
        response.string_status_message = "Todo OK"

        return response


def init_node(args=None):
    rclpy.init(args=args)
    srv_node = DofbotSrcSrv('dofbot_server_node')
    rclpy.spin(srv_node)
    rclpy.shutdown()

if __name__ == "__main__":
    init_node()
```

---

## Análisis del Código

### Importaciones y definición del nodo

```python
#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from dofbot_interfaces.srv import GetStatus
```

Se importa la biblioteca cliente `rclpy`, la clase base `Node` y el tipo de servicio `GetStatus` desde `dofbot_interfaces.srv`.

---

### Inicialización y creación del servidor

```python
class DofbotSrcSrv(Node):
    def __init__(self, node_name):
        super().__init__(node_name)
    # creacion del servidor
        self.__status_server = self.create_service(
            GetStatus,
            'dofbot_status_srv',
            self._on_status_srv_rqt
        )
        self.get_logger().info(f"'{node_name}' inicializado, status_srv listo.")
```

Inicializa el nodo con `super().__init__(node_name)`, crea el servidor del servicio `'dofbot_status_srv'` con tipo `GetStatus` y enlaza la función *callback* `self._on_status_srv_rqt`.

---

### Procesamiento de la petición y respuesta

```python
    def _on_status_srv_rqt(self, request:GetStatus.Request, response:GetStatus.Response):
        self.get_logger().info("Recibi una petición...")
        # Tratamiento / procesamiento de la peticion
        is_active = request.is_robot_active
        # TODO: Cualquier proceso que se requiera
        robot_checkup_proc = not is_active

        # Preparación de la respuesta del servicio
        response.is_active = robot_checkup_proc
        response.success = True
        response.string_status_message = "Todo OK"

        return response
```

Atiende cada solicitud entrante:

- Registra la recepción mediante `get_logger().info(...)`.
- Lee `request.is_robot_active` y calcula `robot_checkup_proc = not is_active` (con el marcador `# TODO: Cualquier proceso que se requiera`).
- Asigna `response.is_active`, `response.success = True` y `response.string_status_message = "Todo OK"`.

---

### Arranque y ciclo de vida del servidor

```python
def init_node(args=None):
    rclpy.init(args=args)
    srv_node = DofbotSrcSrv('dofbot_server_node')
    rclpy.spin(srv_node)
    rclpy.shutdown()

if __name__ == "__main__":
    init_node()
```

Inicializa `rclpy`, instancia `DofbotSrcSrv('dofbot_server_node')`, mantiene el nodo en escucha continua con `rclpy.spin(srv_node)` y cierra el contexto con `rclpy.shutdown()`.

---

## Resultado Esperado

Si el paquete `dofbot_interfaces` está compilado y el entorno ROS 2 está cargado, el nodo se inicia mostrando un mensaje informativo indicando que `'dofbot_server_node'` está inicializado y `status_srv` listo, y queda a la espera de peticiones en `'dofbot_status_srv'`.

---

# Cliente: dofbot_srv_client.py

## Descripción

Este programa implementa el nodo cliente `service_client_node` mediante la clase `DofbotSrvClient`. Espera la disponibilidad del servicio `dofbot_status_srv` con reintentos limitados, envía una petición `GetStatus.Request` con `is_robot_active` y registra los campos de respuesta recibidos.

---

## Código Fuente

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from dofbot_interfaces.srv import GetStatus


class DofbotSrvClient(Node):
    def __init__(self, node_name):
        super().__init__(node_name)
        self.__srv_client = self.create_client(
            GetStatus,
            'dofbot_status_srv'
        )
        self.__wait_count = 3
        self.get_logger().info(f"Cliente inicializado...")

    def call_service(self, is_active:bool):
        self.get_logger().info("Waiting for service...")
        while not self.__srv_client.wait_for_service(timeout_sec=1.0):
            if self.__wait_count == 0:
                self.get_logger().warn("Excedido en tiempor abortando la llamada.")
                return None

            self.get_logger().info(f"Intento {self.__wait_count}:esperando por el servicio 1 seg.")
            self.__wait_count = self.__wait_count -1

        self.__wait_count = 3
        peticion = GetStatus.Request()
        peticion.is_robot_active = is_active
        self.future = self.__srv_client.call_async(request=peticion)
        rclpy.spin_until_future_complete(self, future=self.future)
        return self.future.result()

def init_client(args=None):
    rclpy.init(args=args)
    service_client = DofbotSrvClient("service_client_node")
    resultado = service_client.call_service(True)
    if resultado:
        service_client.get_logger().info(f"Resultado de la llamada: is_active ({resultado.is_active})")
        service_client.get_logger().info(f"Resultado del proceso: success: {resultado.success}")
        service_client.get_logger().info(f"Mensaje del proceso: {resultado.string_status_message}")

    rclpy.shutdown()

if __name__ == "__main__":
    init_client()
```

---

## Análisis del Código

### Inicialización del cliente y reintentos

```python
class DofbotSrvClient(Node):
    def __init__(self, node_name):
        super().__init__(node_name)
        self.__srv_client = self.create_client(
            GetStatus,
            'dofbot_status_srv'
        )
        self.__wait_count = 3
        self.get_logger().info(f"Cliente inicializado...")
```

Crea el cliente asociado a `'dofbot_status_srv'` con interfaz `GetStatus` y fija `self.__wait_count = 3` como límite de intentos de espera.

---

### Espera del servicio, petición asíncrona y espera de respuesta

```python
    def call_service(self, is_active:bool):
        self.get_logger().info("Waiting for service...")
        while not self.__srv_client.wait_for_service(timeout_sec=1.0):
            if self.__wait_count == 0:
                self.get_logger().warn("Excedido en tiempor abortando la llamada.")
                return None

            self.get_logger().info(f"Intento {self.__wait_count}:esperando por el servicio 1 seg.")
            self.__wait_count = self.__wait_count -1

        self.__wait_count = 3
        peticion = GetStatus.Request()
        peticion.is_robot_active = is_active
        self.future = self.__srv_client.call_async(request=peticion)
        rclpy.spin_until_future_complete(self, future=self.future)
        return self.future.result()
```

Gestiona el ciclo de solicitud:

- Consulta la disponibilidad cada `1.0` segundo mediante `wait_for_service(timeout_sec=1.0)` y decrementa `__wait_count`.
- Si `__wait_count` llega a `0`, registra una advertencia y retorna `None`.
- Cuando está disponible, restablece `self.__wait_count = 3`, arma `GetStatus.Request()` con `is_robot_active = is_active`, llama a `call_async(...)` y espera con `rclpy.spin_until_future_complete(self, future=self.future)`.

---

### Ejecución principal y registro de resultados

```python
def init_client(args=None):
    rclpy.init(args=args)
    service_client = DofbotSrvClient("service_client_node")
    resultado = service_client.call_service(True)
    if resultado:
        service_client.get_logger().info(f"Resultado de la llamada: is_active ({resultado.is_active})")
        service_client.get_logger().info(f"Resultado del proceso: success: {resultado.success}")
        service_client.get_logger().info(f"Mensaje del proceso: {resultado.string_status_message}")

    rclpy.shutdown()

if __name__ == "__main__":
    init_client()
```

Instancia `"service_client_node"`, ejecuta `call_service(True)` y, si hay resultado válido, imprime `is_active`, `success` y `string_status_message` antes de llamar a `rclpy.shutdown()`.

---

## Resultado Esperado

Si el servidor está activo, el cliente registra los valores devueltos (`is_active`, `success` y `string_status_message`). Si no hay servidor disponible, reintenta 3 veces a intervalos de 1 segundo, advierte que se excedió el tiempo y finaliza sin bloquearse indefinidamente.

---

# Análisis de Resultados

Los códigos `dofbot_server.py` y `dofbot_srv_client.py` implementan la estructura de comunicación de servicio de ROS 2 para el módulo `Dofbot_services`, pero aún no incorporan lecturas reales de sensores ni comandos físicos sobre el manipulador DOFBOT (la lógica actual en `_on_status_srv_rqt` invierte `is_robot_active` mediante `not is_active` y mantiene un bloque `# TODO` pendiente de integración). Por ello, su validación en esta etapa corresponde al flujo lógico de comunicación y manejo de respuesta del servicio, y no al control de movimiento físico del robot.

La ejecución y comprobación de ambos nodos requiere:

- Entorno ROS 2 configurado y espacio de trabajo con `dofbot_interfaces` compilado (`source install/setup.bash`).
- Ejecución de `dofbot_server.py` y `dofbot_srv_client.py` con `python3` (o mediante puntos de entrada configurados).
- Integración posterior de la lógica de diagnóstico o hardware en el bloque `# TODO` de `_on_status_srv_rqt` si se desea reflejar el estado real del DOFBOT.

---

# Conclusiones

### De La Parra Treviño Aldo Santiago

La revisión conjunta de `dofbot_server.py` y `dofbot_srv_client.py` permitió observar cómo se desacopla la atención de peticiones de estado de la lógica que las solicita mediante un servicio de ROS 2. Asimismo, se identificó la importancia de definir contratos de datos claros en `dofbot_interfaces` para mantener consistencia entre el servidor y el cliente.

Contar con una interfaz tipada como `GetStatus` evita discrepancias entre los campos enviados por el cliente y los devueltos por el servidor, facilitando el mantenimiento conforme crece el proyecto.

### López González Pamela Citlali Atletl

El análisis del cliente `DofbotSrvClient` mostró cómo el uso de un tiempo de espera acotado y un contador de reintentos evita que un nodo quede bloqueado indefinidamente cuando el servicio aún no está disponible. Esta práctica mejora la robustez de la comunicación en sistemas robóticos distribuidos.

Además, comprobar explícitamente si `resultado` no es `None` antes de leer sus atributos protege la ejecución del cliente ante escenarios donde el servidor no responde dentro de la ventana de espera.

### Montiel García Germán

A través del estudio de `_on_status_srv_rqt` y `call_service` se comprendió el ciclo completo de intercambio de mensajes en `rclpy`, desde la creación de `GetStatus.Request()` hasta la sincronización con `rclpy.spin_until_future_complete(...)` y la lectura de los campos de respuesta. También se evidenció cómo el bloque `# TODO` prepara el servidor para integrar verificaciones reales del sistema en etapas posteriores.

La evaluación `robot_checkup_proc = not is_active` deja clara la naturaleza de prueba lógica de esta versión inicial y señala exactamente dónde incorporar comprobaciones reales del manipulador.

### Deloya Marín Erick

La estructuración de ambos scripts en clases que heredan de `Node` y en funciones de inicialización (`init_node` e `init_client`) facilita su mantenimiento y reutilización dentro del proyecto DOFBOT. Contar con una base modular permite ampliar el servicio con nuevas comprobaciones o parámetros sin alterar el esquema general de comunicación.

Documentar este par de nodos desde el inicio deja una referencia clara para su integración posterior con otros nodos de control, diagnóstico o supervisión del sistema robótico.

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

Macenski, S., Foote, T., Gerkey, B., Lalancette, C., & Woodall, W. (2022). *Robot Operating System 2: Design, Architecture, and Uses in the Wild*. Science Robotics, 7(66), eabm6074.

Quigley, M., Gerkey, B., & Smart, W. D. (2015). *Programming Robots with ROS: A Practical Introduction to the Robot Operating System*. O'Reilly Media.

Open Robotics. (2024). *ROS 2 Documentation: Jazzy Jalisco Documentation — Understanding ROS 2 Services*. Open Robotics.

Python Software Foundation. (2024). *Python 3 Documentation*. Python Software Foundation.
