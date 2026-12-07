# Documentación de Telemetría DOFBOT (`Telemtry.py` y `TelemetrySubs.py`)

| Código | Description |
| ------:| ----------- |
| **Asignatura** | Temas Selectos de Mecatrónica: Formación de Desarrolladores de Robótica e Inteligencia Artificial |
| **TSM-2027-1** | Proyecto de Documentación Técnica |
| **TsmDocs-2027-1** | Sistema Robótico DOFBOT - Módulo de Telemetría (Publicador y Suscriptor) |

## Contenido

- Objetivo
- Introducción
- Desarrollo
  - Publicador: Telemtry.py
  - Suscriptor: TelemetrySubs.py
- Análisis de Resultados
- Conclusiones
- Autor
- Referencias

---

# Objetivo

Documentar la implementación conjunta de los scripts `Telemtry.py` y `TelemetrySubs.py` en ROS 2, describiendo el flujo de publicación periódica y suscripción de datos de telemetría mediante el tipo de mensaje personalizado `Telemetry` del paquete `dofbot_interfaces` en el tópico `'telemtry'` para el sistema robótico DOFBOT.

---

# Introducción

El presente documento describe dos nodos de ROS 2 desarrollados en Python que operan bajo el patrón publicador-suscriptor para transmitir información de telemetría del manipulador robótico DOFBOT:

- **`Telemtry.py`**: define el nodo publicador (`telem_node`) encargado de emitir periódicamente un mensaje `Telemetry` con el estado y la pose (`arm_pose`) del manipulador en el tópico `'telemtry'`.
- **`TelemetrySubs.py`**: define el nodo suscriptor (`tel_node_sub`) encargado de escuchar el tópico `'telemtry'` y registrar mediante su *logger* el estado y las coordenadas de posición recibidas.

En sistemas robóticos basados en ROS 2, el modelo publicador-suscriptor permite distribuir datos periódicos —como estado operativo, posición y orientación— hacia múltiples nodos de monitoreo, registro o visualización de forma desacoplada.

---

# Desarrollo

## Descripción General

El módulo de telemetría está conformado por dos nodos independientes construidos con `rclpy` que intercambian mensajes del tipo `Telemetry` (`dofbot_interfaces.msg`) a través del tópico `'telemtry'` con profundidad de cola `10`:

1. El nodo publicador (`TelemetryNode` como `"telem_node"`) crea el publicador sobre `'telemtry'` y un temporizador de `1.0` segundo enlazado a `_on_telem_clk`.
2. Cada vez que vence el temporizador de `1.0` segundo, `_on_telem_clk` instancia `Telemetry()`, asigna `status = "Active"`, fija `arm_pose.position` en `(0.0, 0.0, 0.0)` y `arm_pose.orientation` en `(w=1.0, x=-1.0, y=-1.0, z=-1.0)` (manteniendo comentadas las asignaciones anteriores de `status` y `pos_x/pos_y/pos_z`), y publica el mensaje mediante `self.__telem_pub.publish(telemetry_msg)`.
3. El nodo suscriptor (`TelemetrySubscriptor` como `'tel_node_sub'`) registra la suscripción al tópico `'telemtry'` con el *callback* `_on_telemy_clbk`.
4. Al recibir un mensaje `tel_msg: Telemetry`, `_on_telemy_clbk` construye una cadena con `tel_msg.status` y las componentes `tel_msg.arm_pose.position.x`, `y` y `z`, y la imprime mediante `self.get_logger().info(msg_str)`.
5. Ambos scripts ejecutan su ciclo de eventos continuo con `rclpy.spin(...)` y liberan el contexto ROS 2 al finalizar con `rclpy.shutdown()`.

---

# Publicador: Telemtry.py

## Descripción

Este programa implementa el nodo publicador `"telem_node"` mediante la clase `TelemetryNode`, enviando mensajes `Telemetry` (`dofbot_interfaces.msg`) cada `1.0` segundo al tópico `'telemtry'` con estado y estructura `arm_pose` (posición y orientación).

---

## Código Fuente

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from dofbot_interfaces.msg import Telemetry

class TelemetryNode(Node):
    def __init__(self, node_name):
        super().__init__(node_name)
        self.__telem_pub = self.create_publisher(Telemetry,'telemtry',10)
        self._telem_timer = self.create_timer(1.0, self._on_telem_clk)
        self.get_logger().info(f"[{node_name}] inicializado")

    def _on_telem_clk(self):
        telemetry_msg = Telemetry()
        #telemetry_msg.status = 'ACTIVE'
        #telemetry_msg.pos_x = 0.0
        #telemetry_msg.pos_y = 0.0
        #telemetry_msg.pos_z = 0.0

        telemetry_msg.status = "Active"
        telemetry_msg.arm_pose.position.x = 0.0
        telemetry_msg.arm_pose.position.y = 0.0
        telemetry_msg.arm_pose.position.z = 0.0

        telemetry_msg.arm_pose.orientation.w = 1.0
        telemetry_msg.arm_pose.orientation.x = -1.0
        telemetry_msg.arm_pose.orientation.y = -1.0
        telemetry_msg.arm_pose.orientation.z = -1.0

        self.__telem_pub.publish(telemetry_msg)

def init_node(args=None):
    rclpy.init(args=args)
    telemetry_node = TelemetryNode("telem_node")
    rclpy.spin(telemetry_node)
    rclpy.shutdown()

if __name__ == '__main__':
    init_node()
```

---

## Análisis del Código

### Importaciones y definición de `TelemetryNode`

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from dofbot_interfaces.msg import Telemetry

class TelemetryNode(Node):
    def __init__(self, node_name):
        super().__init__(node_name)
        self.__telem_pub = self.create_publisher(Telemetry,'telemtry',10)
        self._telem_timer = self.create_timer(1.0, self._on_telem_clk)
        self.get_logger().info(f"[{node_name}] inicializado")
```

Inicializa el nodo con `super().__init__(node_name)` y configura:

- `self.__telem_pub`: publicador de mensajes `Telemetry` en el tópico `'telemtry'` con tamaño de cola `10`.
- `self._telem_timer`: temporizador periódico de `1.0` segundo asociado al método `self._on_telem_clk`.
- Mensaje de inicio mediante `get_logger().info(f"[{node_name}] inicializado")`.

---

### Callback del temporizador y armado del mensaje `Telemetry`

```python
    def _on_telem_clk(self):
        telemetry_msg = Telemetry()
        #telemetry_msg.status = 'ACTIVE'
        #telemetry_msg.pos_x = 0.0
        #telemetry_msg.pos_y = 0.0
        #telemetry_msg.pos_z = 0.0

        telemetry_msg.status = "Active"
        telemetry_msg.arm_pose.position.x = 0.0
        telemetry_msg.arm_pose.position.y = 0.0
        telemetry_msg.arm_pose.position.z = 0.0

        telemetry_msg.arm_pose.orientation.w = 1.0
        telemetry_msg.arm_pose.orientation.x = -1.0
        telemetry_msg.arm_pose.orientation.y = -1.0
        telemetry_msg.arm_pose.orientation.z = -1.0

        self.__telem_pub.publish(telemetry_msg)
```

En cada disparo del temporizador:

- Crea una instancia de `Telemetry()`.
- Asigna `telemetry_msg.status = "Active"` y establece `arm_pose.position` en `(0.0, 0.0, 0.0)` y `arm_pose.orientation` en `(w=1.0, x=-1.0, y=-1.0, z=-1.0)`, dejando comentadas las asignaciones previas (`'ACTIVE'` y `pos_x`, `pos_y`, `pos_z`).
- Publica el mensaje con `self.__telem_pub.publish(telemetry_msg)`.

---

### Función de inicialización del nodo publicador

```python
def init_node(args=None):
    rclpy.init(args=args)
    telemetry_node = TelemetryNode("telem_node")
    rclpy.spin(telemetry_node)
    rclpy.shutdown()

if __name__ == '__main__':
    init_node()
```

Inicializa `rclpy`, crea la instancia `TelemetryNode("telem_node")`, mantiene el nodo en ejecución con `rclpy.spin(telemetry_node)` y cierra `rclpy` al detenerse.

---

## Resultado Esperado

Con el entorno ROS 2 cargado y `dofbot_interfaces` disponible, el nodo `"telem_node"` registra su inicialización y publica un mensaje `Telemetry` en `'telemtry'` cada `1.0` segundo con `status = "Active"` y los valores definidos en `arm_pose`.

---

# Suscriptor: TelemetrySubs.py

## Descripción

Este programa implementa el nodo suscriptor `'tel_node_sub'` mediante la clase `TelemetrySubscriptor`, recibiendo mensajes `Telemetry` (`dofbot_interfaces.msg`) desde el tópico `'telemtry'` y registrando el estado y la posición en consola.

---

## Código Fuente

```python
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node 
from dofbot_interfaces.msg import Telemetry

class TelemetrySubscriptor(Node):
    def __init__(self, node_name):
        super().__init__(node_name)
        self.__telem_sub = self.create_subscription(
            Telemetry,
            'telemtry',
            self._on_telemy_clbk,
            10
        )
        self.get_logger().info(f"Nodo {node_name} inicializado...")

    def _on_telemy_clbk(self, tel_msg:Telemetry):
        #msg_str = f"Recibi-> [{tel_msg.status}] pos: [x={tel_msg.pos_x}, y={tel_msg.pos_y}, z={tel_msg.pos_z}]"
        msg_str = f"Recibi-> [{tel_msg.status}] pos: [x={tel_msg.arm_pose.position.x}, y={tel_msg.arm_pose.position.y}, z={tel_msg.arm_pose.position.z}]"
        self.get_logger().info(msg_str)

def init_node(args=None):
    rclpy.init(args=args)
    tel_node_sub = TelemetrySubscriptor('tel_node_sub')
    rclpy.spin(tel_node_sub)
    rclpy.shutdown()

if __name__ == "__main__":
    init_node()
```

---

## Análisis del Código

### Inicialización y suscripción al tópico `'telemtry'`

```python
class TelemetrySubscriptor(Node):
    def __init__(self, node_name):
        super().__init__(node_name)
        self.__telem_sub = self.create_subscription(
            Telemetry,
            'telemtry',
            self._on_telemy_clbk,
            10
        )
        self.get_logger().info(f"Nodo {node_name} inicializado...")
```

Configura la suscripción mediante `self.create_subscription(...)` sobre el tipo `Telemetry`, el nombre de tópico `'telemtry'`, la función *callback* `self._on_telemy_clbk` y calidad de servicio con cola `10`, notificando el inicio mediante `get_logger().info(...)`.

---

### Callback de recepción y registro de telemetría

```python
    def _on_telemy_clbk(self, tel_msg:Telemetry):
        #msg_str = f"Recibi-> [{tel_msg.status}] pos: [x={tel_msg.pos_x}, y={tel_msg.pos_y}, z={tel_msg.pos_z}]"
        msg_str = f"Recibi-> [{tel_msg.status}] pos: [x={tel_msg.arm_pose.position.x}, y={tel_msg.arm_pose.position.y}, z={tel_msg.arm_pose.position.z}]"
        self.get_logger().info(msg_str)
```

Al llegar cada mensaje `tel_msg: Telemetry`, formatea `msg_str` con `tel_msg.status` y `tel_msg.arm_pose.position.x`, `y` y `z` (conservando comentada la línea anterior con `pos_x`, `pos_y` y `pos_z`) y lo imprime con `self.get_logger().info(msg_str)`.

---

### Función de inicialización del nodo suscriptor

```python
def init_node(args=None):
    rclpy.init(args=args)
    tel_node_sub = TelemetrySubscriptor('tel_node_sub')
    rclpy.spin(tel_node_sub)
    rclpy.shutdown()

if __name__ == "__main__":
    init_node()
```

Inicializa `rclpy`, instancia `TelemetrySubscriptor('tel_node_sub')`, permanece a la escucha de mensajes con `rclpy.spin(tel_node_sub)` y finaliza `rclpy` al cerrar.

---

## Resultado Esperado

Cuando `"telem_node"` publica en `'telemtry'` y `'tel_node_sub'` está activo, el suscriptor imprime cada segundo una línea con el formato `Recibi-> [Active] pos: [x=0.0, y=0.0, z=0.0]`.

---

# Análisis de Resultados

Los scripts `Telemtry.py` y `TelemetrySubs.py` establecen el canal de publicación y suscripción de telemetría en ROS 2 mediante el mensaje `Telemetry` (`dofbot_interfaces.msg`) y el tópico `'telemtry'`, pero en su estado actual asignan valores constantes de prueba en `TelemetryNode` (`status = "Active"`, posición `(0.0, 0.0, 0.0)` y orientación `(w=1.0, x=-1.0, y=-1.0, z=-1.0)`) en lugar de leer datos en tiempo real de cinemática, servomotores o sensores del manipulador DOFBOT. Asimismo, el suscriptor formatea `status` y `arm_pose.position` sin imprimir los campos de `arm_pose.orientation`.

La ejecución y validación de ambos nodos requiere:

- Entorno ROS 2 configurado y espacio de trabajo con `dofbot_interfaces` compilado (`source install/setup.bash`).
- Ejecución de `Telemtry.py` y `TelemetrySubs.py` con `python3` compartiendo el mismo dominio y nombre de tópico `'telemtry'`.
- Sustitución futura de los valores fijos en `_on_telem_clk` por mediciones o cálculos reales del DOFBOT cuando se integre con el hardware o la cinemática del brazo.

---

# Conclusiones

### De La Parra Treviño Aldo Santiago

La revisión conjunta de `Telemtry.py` y `TelemetrySubs.py` permitió observar cómo el patrón publicador-suscriptor de ROS 2 habilita un flujo continuo y desacoplado para transmitir datos de telemetría cada segundo en el tópico `'telemtry'`. Asimismo, se destacó la importancia de alinear la estructura del mensaje `Telemetry` entre ambos nodos al migrar de campos planos anteriores (`pos_x`, `pos_y`, `pos_z`) hacia `arm_pose`.

### López González Pamela Citlali Atletl

El análisis del suscriptor `TelemetrySubscriptor` evidenció cómo el registro estructurado mediante `self.get_logger().info(...)` facilita verificar en tiempo real que los mensajes publicados llegan con los campos esperados. Contar con un nodo consumidor dedicado permite validar el canal de comunicación antes de conectar interfaces gráficas, registradores de datos o nodos de supervisión.

### Montiel García Germán

A través del estudio de `_on_telem_clk` y `_on_telemy_clbk` se comprendió cómo se combinan un temporizador periódico (`create_timer(1.0, ...)`) con la serialización y lectura de estructuras anidadas como `arm_pose.position` y `arm_pose.orientation` en `rclpy`. También se identificó que los valores constantes actuales sirven como línea base para validar el transporte de datos antes de enlazar lecturas reales del robot.

### Deloya Marín Erick

La organización de ambos scripts en clases que heredan de `Node` y funciones `init_node` brinda una estructura uniforme y fácil de mantener dentro del módulo de telemetría del DOFBOT. Esta base facilita ampliar la publicación con datos reales del manipulador o incorporar nuevos suscriptores sin modificar la arquitectura general del tópico.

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

Open Robotics. (2024). *ROS 2 Documentation: Jazzy Jalisco Documentation — Topics*. Open Robotics.

Python Software Foundation. (2024). *Python 3 Documentation*. Python Software Foundation.
