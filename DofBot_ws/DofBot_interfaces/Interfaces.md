# Documentación de `dofbot_interface` (`dofbot_interfaces`)

| Código | Description |
| ------:| ----------- |
| **Asignatura** | Temas Selectos de Mecatrónica: Formación de Desarrolladores de Robótica e Inteligencia Artificial |
| **TSM-2027-1** | Proyecto de Documentación Técnica |
| **TsmDocs-2027-1** | Sistema Robótico DOFBOT - Paquete de Interfaces (`dofbot_interface` / `dofbot_interfaces`) |

## Contenido

- Objetivo
- Introducción
- Desarrollo
  - Acción: AgentPrompt.action
  - Servicio: ClearSession.srv
  - Servicio: GetStatus.srv
  - Mensaje: telemetry.msg
  - Mensaje: Snapshot.msg
  - Configuración de compilación: CMakeLists.txt
- Análisis de Resultados
- Conclusiones
- Autor
- Referencias

---

# Objetivo

Documentar la definición y configuración del paquete de interfaces `dofbot_interface` (declarado como proyecto `dofbot_interfaces` en `CMakeLists.txt`) para el sistema robótico DOFBOT en ROS 2, abarcando las interfaces de acción (`AgentPrompt.action`), servicios (`ClearSession.srv` y `GetStatus.srv`), mensajes (`telemetry.msg` y `Snapshot.msg`) y la generación de código mediante `rosidl_generate_interfaces`.

---

# Introducción

El presente documento describe los archivos de definición de interfaces y la configuración de construcción del paquete `dofbot_interface` (`dofbot_interfaces`) utilizado en el proyecto DOFBOT sobre ROS 2:

- **`AgentPrompt.action`**: define una acción con objetivo (`Goal`), resultado (`Result`) y retroalimentación (`Feedback`) para el envío de instrucciones o *prompts* a un agente y la consulta de su estado o razonamiento en curso.
- **`ClearSession.srv`**: define un servicio de solicitud-respuesta para limpiar o restablecer una sesión identificada por `session_id`.
- **`GetStatus.srv`**: define un servicio de solicitud-respuesta para consultar o validar el estado operativo del robot (`is_robot_active` / `is_active`, `success` y `string_status_message`).
- **`telemetry.msg`**: define la estructura de mensaje de telemetría con el estado del robot (`status`) y la pose del brazo (`geometry_msgs/Pose arm_pose`).
- **`Snapshot.msg`**: define la estructura de mensaje para reportar métricas y datos de la tarjeta Jetson en el robot (`cpu`, `time`, `ram`, `disk` e `ip_addr`).
- **`CMakeLists.txt`**: configura el paquete `dofbot_interfaces` con `ament_cmake` y `rosidl_default_generators`, declarando las interfaces anteriores, la dependencia en `geometry_msgs` y la exportación de `rosidl_default_runtime`.

Centralizar los contratos de datos en un paquete dedicado de interfaces permite que distintos nodos de ROS 2 (como publicadores, suscriptores, clientes, servidores y nodos de acción) intercambien información tipada y consistente sin acoplar sus implementaciones.

---

# Desarrollo

## Descripción General

El paquete de interfaces `dofbot_interface` (nombre de proyecto `dofbot_interfaces`) agrupa los contratos de comunicación utilizados por los módulos del sistema robótico DOFBOT:

1. La interfaz de acción `AgentPrompt.action` estructura interacciones prolongadas o iterativas con `Goal` (`prompt`, `session_id`), `Feedback` (`status`, `thinking`) y `Result` (`response`, `success`).
2. Los servicios `ClearSession.srv` y `GetStatus.srv` establecen intercambios síncronos de solicitud-respuesta para la gestión de sesiones y la verificación de estado del robot, respectivamente.
3. Los mensajes `telemetry.msg` y `Snapshot.msg` estandarizan el transporte de datos periódicos o de instantánea, incluyendo la pose del brazo (`geometry_msgs/Pose`) y el estado de recursos de la tarjeta Jetson.
4. El archivo `CMakeLists.txt` (`CMakeList.txt`) coordina la generación de las interfaces en tiempo de compilación mediante `rosidl_generate_interfaces(${PROJECT_NAME} ...)` con `DEPENDENCIES geometry_msgs` y exporta `rosidl_default_runtime`.

---

# Acción: AgentPrompt.action

## Descripción

Define una interfaz de acción de ROS 2 (`AgentPrompt`) dividida en tres secciones separadas por `---`: `Goal` (petición inicial con el *prompt* y el identificador de sesión), `Result` (respuesta final y bandera de éxito) y `Feedback` (estado intermedio y texto de razonamiento o *thinking* durante la ejecución).

---

## Código Fuente

```action
# Goal
string prompt
string session_id
---
# Result
string response
bool success
---
# Feedback
string status
string thinking
```

---

## Análisis del Código

### Sección `Goal`

```action
# Goal
string prompt
string session_id
```

Declara los campos de entrada de la acción: `prompt` (`string`) para el texto o instrucción enviada al agente y `session_id` (`string`) para asociar la solicitud a una sesión específica.

---

### Sección `Result`

```action
---
# Result
string response
bool success
```

Define los datos devueltos al concluir la acción: `response` (`string`) con el resultado textual generado y `success` (`bool`) indicando si la operación se completó satisfactoriamente.

---

### Sección `Feedback`

```action
---
# Feedback
string status
string thinking
```

Establece los campos emitidos periódicamente mientras la acción está activa: `status` (`string`) para el estado de avance y `thinking` (`string`) para el contenido intermedio o de procesamiento del agente.

---

## Resultado Esperado

Al compilar el paquete con `rosidl_generate_interfaces`, ROS 2 genera los tipos y estructuras correspondientes para `AgentPrompt` (`Goal`, `Result` y `Feedback`) listos para ser importados y utilizados por servidores y clientes de acción.

---

# Servicio: ClearSession.srv

## Descripción

Define una interfaz de servicio de ROS 2 (`ClearSession`) con una solicitud (`Request`) que recibe el identificador de sesión (`session_id`) y una respuesta (`Response`) que indica el resultado de la limpieza (`success`) y un mensaje descriptivo (`message`).

---

## Código Fuente

```srv
string session_id
---
bool success
string message
```

---

## Análisis del Código

### Solicitud (`Request`)

```srv
string session_id
```

Especifica el parámetro de entrada `session_id` de tipo `string` para identificar la sesión que se desea limpiar o reiniciar.

---

### Respuesta (`Response`)

```srv
---
bool success
string message
```

Define los campos devueltos por el servidor: `success` (`bool`) para reportar si la sesión se limpió correctamente y `message` (`string`) para proporcionar información adicional o detalle de la operación.

---

## Resultado Esperado

Durante la compilación del espacio de trabajo, se generan las clases de solicitud y respuesta de `ClearSession` para permitir llamadas síncronas o asíncronas entre clientes y servidores de gestión de sesión.

---

# Servicio: GetStatus.srv

## Descripción

Define una interfaz de servicio de ROS 2 (`GetStatus`) destinada a consultar o validar el estado del robot, recibiendo `is_robot_active` en la petición y devolviendo `is_active`, `success` y `string_status_message` en la respuesta.

---

## Código Fuente

```srv
# Descriptor del mensaje del servicio para obtener el estado del robot

# Contenido de la peticion (request) del servicio
bool is_robot_active

---

# Contenido de la respuesta (response) del servicio
# Estructura del mensaje de respuesta del servidor
bool is_active 
# Banderas del resultado del proceso
bool success
string string_status_message
```

---

## Análisis del Código

### Petición (`Request`)

```srv
# Descriptor del mensaje del servicio para obtener el estado del robot

# Contenido de la peticion (request) del servicio
bool is_robot_active
```

Declara el campo booleano `is_robot_active` como entrada de la solicitud hacia el servidor de estado.

---

### Respuesta (`Response`)

```srv
---

# Contenido de la respuesta (response) del servicio
# Estructura del mensaje de respuesta del servidor
bool is_active 
# Banderas del resultado del proceso
bool success
string string_status_message
```

Define tres campos de salida: `is_active` (`bool`) para el estado reportado, `success` (`bool`) como bandera del resultado del proceso y `string_status_message` (`string`) para el mensaje de estado.

---

## Resultado Esperado

Una vez generado el paquete de interfaces, los nodos servidor y cliente pueden instanciar `GetStatus.Request()` y `GetStatus.Response()` con los campos tipados correspondientes.

---

# Mensaje: telemetry.msg

## Descripción

Define la estructura del mensaje de telemetría del DOFBOT (`Telemetry`), compuesto por una cadena de estado (`status`) y una pose completa (`arm_pose`) del tipo `geometry_msgs/Pose`, conservando comentada una versión anterior basada en campos escalares de posición (`pos_x`, `pos_y`, `pos_z`).

---

## Código Fuente

```msg
# Dofbot telemetry message
# Mensaje de interface para telemetria

# Asi era antes
#string status # Descripcion del estado del robot
#float32 pos_x # posicion del efector final en x
#float32 pos_y # posicion del efector final en y
#float32 pos_z # posicion del efector final en z

string status
geometry_msgs/Pose arm_pose
```

---

## Análisis del Código

### Campos activos y evolución respecto a la versión comentada

```msg
# Asi era antes
#string status # Descripcion del estado del robot
#float32 pos_x # posicion del efector final en x
#float32 pos_y # posicion del efector final en y
#float32 pos_z # posicion del efector final en z

string status
geometry_msgs/Pose arm_pose
```

El mensaje expone `string status` y `geometry_msgs/Pose arm_pose` (que agrupa `position` y `orientation`), reemplazando el esquema anterior comentado que separaba `pos_x`, `pos_y` y `pos_z` como flotantes de 32 bits.

---

## Resultado Esperado

Al compilar con `DEPENDENCIES geometry_msgs`, el tipo `Telemetry` queda disponible en `dofbot_interfaces.msg` con acceso a los atributos `status` y `arm_pose` (`position` y `orientation`).

---

# Mensaje: Snapshot.msg

## Descripción

Define la estructura del mensaje `SnapShot` para encapsular información del reporte de la tarjeta Jetson en el robot, incluyendo uso de CPU (`cpu`), marca o cadena de tiempo (`time`), arreglos de dos elementos para memoria RAM (`ram`) y disco (`disk`), y dirección IP (`ip_addr`).

---

## Código Fuente

```msg
# Mensaje para envolver el contenido del reporte de
# la tarjeta Jetson en el Robot
float32 cpu
string time
float32[2] ram
float32[2] disk
string ip_addr
```

---

## Análisis del Código

### Campos del reporte de la tarjeta Jetson

```msg
# Mensaje para envolver el contenido del reporte de
# la tarjeta Jetson en el Robot
float32 cpu
string time
float32[2] ram
float32[2] disk
string ip_addr
```

Cada campo representa un dato específico del reporte:

- `float32 cpu`: valor flotante de 32 bits para la métrica de CPU.
- `string time`: cadena con la información temporal del reporte.
- `float32[2] ram`: arreglo estático de dos valores `float32` para datos de memoria RAM.
- `float32[2] disk`: arreglo estático de dos valores `float32` para datos de almacenamiento en disco.
- `string ip_addr`: cadena con la dirección IP de la tarjeta Jetson.

---

## Resultado Esperado

Tras compilar `dofbot_interfaces`, los nodos publicadores y suscriptores pueden utilizar `SnapShot` desde `dofbot_interfaces.msg` para transmitir los campos de telemetría del sistema embarcado.

---

# Configuración de compilación: CMakeLists.txt

## Descripción

Configura la construcción del paquete `dofbot_interfaces` en ROS 2 mediante `ament_cmake` y `rosidl_default_generators`, declarando los archivos de mensajes, servicios y acción, incluyendo `geometry_msgs` como dependencia y exportando `rosidl_default_runtime`.

---

## Código Fuente

```cmake
cmake_minimum_required(VERSION 3.8)
project(dofbot_interfaces)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# 1. dependencias necesarias
find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)
# 1a. Si se incluye mensajes ya existentes hay que incluir la refrencia al 
# paquete del mensaje
find_package(geometry_msgs REQUIRED)


# 2. Localizacion de descriptores de mensajes
rosidl_generate_interfaces(${PROJECT_NAME}
  # Aqui se colocan los archivos de descripcion de los mensajes a generar
  "msg/Telemetry.msg"
  "msg/SnapShot.msg"
  "srv/GetStatus.srv"
  "srv/ClearSession.srv"
  "action/AgentPrompt.action"
  # Dependenias de otros mensajes que esten incluidos en el mensaje
  #  personalizado a generar
  DEPENDENCIES geometry_msgs
)

# 3. Exportar el resultado de la genracion 
ament_export_dependencies(rosidl_default_runtime)

ament_package()
```

---

## Análisis del Código

### Encabezado del proyecto y opciones de compilación

```cmake
cmake_minimum_required(VERSION 3.8)
project(dofbot_interfaces)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()
```

Establece la versión mínima de CMake (`3.8`), nombra el proyecto como `dofbot_interfaces` y habilita advertencias estrictas (`-Wall -Wextra -Wpedantic`) para compiladores GNU C++ o Clang.

---

### Búsqueda de dependencias

```cmake
# 1. dependencias necesarias
find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)
# 1a. Si se incluye mensajes ya existentes hay que incluir la refrencia al 
# paquete del mensaje
find_package(geometry_msgs REQUIRED)
```

Localiza `ament_cmake` (sistema de construcción del paquete), `rosidl_default_generators` (generador de interfaces ROS 2) y `geometry_msgs` (necesario por el campo `geometry_msgs/Pose` de `Telemetry`).

---

### Generación de interfaces y exportación en tiempo de ejecución

```cmake
# 2. Localizacion de descriptores de mensajes
rosidl_generate_interfaces(${PROJECT_NAME}
  # Aqui se colocan los archivos de descripcion de los mensajes a generar
  "msg/Telemetry.msg"
  "msg/SnapShot.msg"
  "srv/GetStatus.srv"
  "srv/ClearSession.srv"
  "action/AgentPrompt.action"
  # Dependenias de otros mensajes que esten incluidos en el mensaje
  #  personalizado a generar
  DEPENDENCIES geometry_msgs
)

# 3. Exportar el resultado de la genracion 
ament_export_dependencies(rosidl_default_runtime)

ament_package()
```

Registra las cinco interfaces (`"msg/Telemetry.msg"`, `"msg/SnapShot.msg"`, `"srv/GetStatus.srv"`, `"srv/ClearSession.srv"` y `"action/AgentPrompt.action"`), asocia `DEPENDENCIES geometry_msgs`, exporta `rosidl_default_runtime` para los paquetes que consuman estas interfaces y finaliza con `ament_package()`.

---

## Resultado Esperado

Al compilar con `colcon build` y cargar `install/setup.bash`, ROS 2 genera los encabezados y módulos correspondientes a `dofbot_interfaces` para las interfaces `Telemetry`, `SnapShot`, `GetStatus`, `ClearSession` y `AgentPrompt`.

---

# Análisis de Resultados

Los archivos de definición (`AgentPrompt.action`, `ClearSession.srv`, `GetStatus.srv`, `telemetry.msg` y `Snapshot.msg`) junto con `CMakeLists.txt` establecen el catálogo de interfaces de comunicación para el sistema DOFBOT. En las definiciones proporcionadas se observa la coexistencia de nombres y rutas en minúsculas o variantes en los encabezados (`telemetry.msg` y `Snapshot.msg` frente a `"msg/Telemetry.msg"` y `"msg/SnapShot.msg"` en `CMakeLists.txt`, así como `CMakeList.txt` en el título del envío frente a `CMakeLists.txt` estándar), por lo que la compilación exitosa en ROS 2 depende de que las rutas y nombres de archivo en el sistema de archivos coincidan exactamente con lo declarado en `CMakeLists.txt` (además de contar con `<member_of_group>rosidl_interface_packages</member_of_group>` y las dependencias correspondientes en `package.xml`).

La verificación de este paquete de interfaces requiere:

- Ubicación de cada descriptor en su subcarpeta correspondiente (`msg/`, `srv/`, `action/`) con nombres coherentes con `rosidl_generate_interfaces` en `CMakeLists.txt`.
- Declaración de `rosidl_default_generators`, `rosidl_default_runtime` y `geometry_msgs` en `package.xml` junto con el grupo de interfaces.
- Compilación del espacio de trabajo (`colcon build`) y carga del entorno (`source install/setup.bash`) previa a la ejecución de cualquier nodo que importe `dofbot_interfaces`.

---

# Conclusiones

### De La Parra Treviño Aldo Santiago

La revisión de las definiciones de `dofbot_interface` (`dofbot_interfaces`) permitió apreciar cómo la separación entre acciones, servicios y mensajes permite modelar distintos tipos de interacción dentro del sistema DOFBOT: desde flujos continuos de telemetría hasta consultas puntuales de estado o ejecución de tareas con retroalimentación. Contar con interfaces centralizadas facilita mantener la coherencia entre los módulos del proyecto.

### López González Pamela Citlali Atletl

El análisis de `ClearSession.srv`, `GetStatus.srv` y `AgentPrompt.action` evidenció cómo el diseño explícito de campos de entrada, salida y retroalimentación aporta claridad sobre los datos que circula cada operación. Además, incluir campos como `success` y mensajes descriptivos (`message`, `string_status_message`, `status`) sienta bases claras para manejar estados y resultados en los nodos consumidores.

### Montiel García Germán

A través del estudio de `telemetry.msg`, `Snapshot.msg` y `CMakeLists.txt` se comprendió cómo se integran tipos externos como `geometry_msgs/Pose` y arreglos de tamaño fijo (`float32[2]`) dentro de interfaces personalizadas mediante `rosidl_generate_interfaces` y `DEPENDENCIES geometry_msgs`. Asimismo, se destacó la importancia de verificar la correspondencia exacta de nombres de archivo y rutas al compilar el paquete.

### Deloya Marín Erick

La organización de los descriptores de interfaz en un paquete independiente (`dofbot_interfaces`) favorece la escalabilidad y el mantenimiento del proyecto DOFBOT, ya que permite añadir o evolucionar mensajes, servicios y acciones sin mezclar las definiciones de datos con la lógica de control de los nodos. Este documento consolida la referencia de interfaces para el resto de los módulos del sistema.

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

Open Robotics. (2024). *ROS 2 Documentation: Jazzy Jalisco Documentation — Creating custom ROS 2 msg and srv files*. Open Robotics.

Open Robotics. (2024). *ROS 2 Documentation: Jazzy Jalisco Documentation — Understanding ROS 2 actions*. Open Robotics.
