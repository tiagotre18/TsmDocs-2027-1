# Documentación de dofbot_agent para el Entorno ROS 2 Jazzy

| Código | Description |
| ------:| ----------- |
| **Asignatura** | Temas Selectos de Mecatrónica: Formación de Desarrolladores de Robótica e Inteligencia Artificial |
| **TSM-2027-1** | Proyecto de Documentación Técnica |
| **TsmDocs-2027-1** | Sistema Robótico DOFBOT - Configuración de Parámetros y Servidor en ROS 2 |

## Contenido

- Objetivo
- Introducción
- Desarrollo
    - parameter_srv.py
    - param_srv_launch.py
    - dofbot_config.yaml
- Análisis de Resultados
- Conclusiones
- Autor
- Referencias

---

# Objetivos
- Documentar de forma técnica y estructurada el paquete dofbot_config en ROS 2 a partir de la inspección estática de su código fuente, archivos de configuración, lanzamiento y empaquetado, estableciendo una referencia clara de su funcionamiento para entornos académicos y de desarrollo.

- Analizar el diseño y comportamiento del nodo servidor de parámetros en parameter_srv.py, incluyendo la declaración de parámetros, el uso de descriptores, la lectura de tipos de datos y la validación de cambios en tiempo de ejecución.

- Identificar las dependencias, el empaquetado y las particularidades técnicas observadas en el código fuente, como valores por defecto entre archivos, reglas de instalación y puntos pendientes de validación para facilitar su comprensión y posterior mantenimiento.

        
     

---

# Introducción

En el desarrollo de sistemas robóticos en ROS 2 separar los datos de configuración de la lógica de ejecución resulta fundamental para modificar direcciones de red, periodos de muestreo, velocidades de movimiento o nombres de articulaciones sin alterar el código de los programas cada vez que cambia el entorno de trabajo. Cuando un brazo robótico se prueba tanto en escenarios virtuales como en configuraciones de red o con distintos ajustes operativos, contar con una base ordenada de parámetros facilita mantener el comportamiento del sistema controlado y reproducible, así que dentro del espacio de trabajo del brazo robótico DOFBOT, el paquete dofbot_config concentrará la declaración y validación de parámetros, la lectura de ajustes iniciales y la puesta en marcha de este módulo.

En ROS 2 los parámetros permiten que cada nodo exponga valores configurables, reciba datos al iniciarse y acepte o rechace cambios durante la ejecución mediante llamadas de servicio o herramientas de línea de comandos. A este mecanismo se suma la posibilidad de registrar funciones de validación que revisen si un valor nuevo cumple con los límites esperados antes de aplicarlo, lo cual ayuda a prevenir configuraciones inválidas en el sistema. Asimismo, los archivos de lanzamiento coordinarán el inicio de los nodos junto con sus espacios de nombres, variables de entorno y valores de configuración, mientras que el sistema de empaquetado de Python organizará las dependencias, los archivos instalados y los puntos de entrada ejecutables del paquete.

A lo largo de esta documentación se examinarán de forma estática los archivos principales del paquete dofbot_config a partir de su código fuente, comenzando por el servidor de parámetros, siguiendo con el archivo de lanzamiento y el archivo de configuración en formato YAML, y complementando la revisión con el análisis de resultados, las conclusiones y las referencias correspondientes. De este modo, se dispondrá de una referencia técnica clara sobre la estructura, las interfaces y el comportamiento esperado del paquete cuando no se cuente con acceso directo a la máquina virtual o al entorno de red donde se realizan las pruebas.

---

# Desarrollo

## parameter_srv.py

### Descripción General
parameter_srv.py define un nodo de ROS 2 llamado ParamSrv que se encarga de administrar y validar los parámetros asociados al brazo robótico DOFBOT dentro del sistema, que durante su inicialización  el nodo declara el parámetro time_period de forma individual junto con una descripción sobre su función de muestreo de telemetría, y también registra en bloque otros parámetros relevantes como vel_lin, vel_ang, joint_names, joint_values, ip_address y robot_name, asignando valores iniciales a las velocidades y especificando el tipo de dato correspondiente para los arreglos y cadenas restantes. 
Tras registrar estos parámetros, lee el valor inicial de time_period como número decimal y asocia una función de validación que se ejecuta automáticamente cuando otro componente o usuario intenta modificar algún parámetro mientras el nodo está activo, revisando actualmente el rango de time_period y devolviendo el resultado de la comprobación.

El programa puede ponerse en marcha directamente como script de Python o mediante la función init_node configurada como punto de entrada en el paquete, y aunque no depende de otros archivos propios del paquete para arrancar el nodo, sí puede recibir valores externos mediante argumentos de lanzamiento o archivos de configuración YAML cuando se integra con el resto del sistema.


---

### Código Fuente

```
#!/usr/bin/env python3

import rclpy
from rclpy.node import Node
from rclpy.parameter import Parameter
from rcl_interfaces.msg import ParameterDescriptor, SetParametersResult

class ParamSrv(Node):
    def __init__(self, node_name):
        super().__init__(node_name)
        # Para declara un solo parametro
        self.declare_parameter(
            name='time_period',
            value=0.01,
            descriptor=ParameterDescriptor(description="telemetry sampling time in sec.")
        )
        # Para declara varios parametros
        self.declare_parameters(
            namespace='',
            parameters=[
                ('vel_lin', 0.1),
                ('vel_ang', 0.25),
                ('joint_names', rclpy.Parameter.Type.STRING_ARRAY),
                ('joint_values', rclpy.Parameter.Type.DOUBLE_ARRAY),
                ('ip_address', rclpy.Parameter.Type.STRING),
                ('robot_name', rclpy.Parameter.Type.STRING)
            ]
        )
        # Para obtener el valor de un parametro 
        self._time_period = self.get_parameter('time_period').get_parameter_value().double_value
        # Para ageragr una funcion de validacion
        self.add_on_set_parameters_callback(self._on_parameters_change)

        self.get_logger().info(f"Parameter Server [{node_name}] initialized. time period = {self._time_period}")

    def _on_parameters_change(self, params:list[Parameter]):
        success = True
        # Para validar el valor(es) deseado necesitamos recorrer 
        # toda la lista de parameters
        for param in params:
            if param.name == 'time_period':
                if param.value < 0.0 or param.value > 10.0: 
                    self.get_logger().warn(f"Parameter {param.name} debe ser mayor a cero y menor a 10.0.")
                    success = False
            # TODO: Aqui van las demás validaciones en caso de ser necesarias 

        result_msg = SetParametersResult()
        result_msg.successful = success
        result_msg.reason = "Proceso exitos" if success else "Error en la validacion"

        return result_msg

def init_node(args=None):
    rclpy.init(args=args)
    param_srv_node = ParamSrv('param_srv')
    try:
        rclpy.spin(param_srv_node)
    except KeyboardInterrupt:
        param_srv_node.get_logger().warn("keybord interrupt (SIGITN) received. Shutting down...")
    finally:
        rclpy.shutdown()

if __name__ == "__main__":
    init_node()

```

---

### Análisis del Código

#### Dpendencias principales

Son los módulos externos, parámetros, callbacks de validación y puntos de entrada que el archivo utiliza para integrarse con ROS 2 y con otros componentes del sistema, ya que, estos definen los tipos de datos y mecanismos mediante los cuales el nodo lee o modifica configuraciones, responde a cambios de parámetros y arranca o detiene su ejecución.
- Utiliza rclpy para crear el nodo y ejecutar su ciclo de vida, rclpy.parameter.Parameter para representar los parámetros recibidos, y rcl_interfaces.msg para emplear ParameterDescriptor al describir parámetros y SetParametersResult al reportar el resultado de las validaciones.

- El parámetro con descriptor tiene time_period con valor 0.01 y una descripción sobre el tiempo de muestreo de telemetría en segundos, además de leer su valor decimal al iniciar el nodo y mostrarlo en el registro informativo.

- Los parámetros declarados en grupo se registran en vel_lin con valor 0.1, vel_ang con valor 0.25, joint_names como arreglo de cadenas, joint_values como arreglo de números decimales, ip_address como cadena y robot_name como cadena.

- El callback de validación se registra en _on_parameters_change con add_on_set_parameters_callback para revisar los parámetros modificados, comprobar que time_period esté dentro del rango entre 0.0 y 10.0, emitir una advertencia en el logger si no cumple y devolver un SetParametersResult con el estado y el motivo.

- la función de inicio dada por init_node srive para inicializar rclpy, instanciar ParamSrv con el nombre 'param_srv', mantener el bucle de eventos activo con rclpy.spin, atender KeyboardInterrupt con un mensaje de advertencia y cerrar rclpy en el bloque final.


---

#### Funcionamiento

Al ejecutarse crea el nodo ParamSrv, registra los parámetros y su función de validación, mantiene el nodo activo escuchando eventos y gestiona tanto las actualizaciones de parámetros como el cierre del proceso.

1. Arranque e inicialización. init_node llama a rclpy.init, crea la instancia de ParamSrv con el nombre 'param_srv' y ejecuta el constructor de la clase base Node.

2. Declaración de parámetros. El constructor declara time_period con su valor inicial y su ParameterDescriptor, y luego declara vel_lin, vel_ang, joint_names, joint_values, ip_address y robot_name mediante declare_parameters.

3. Lectura y registro inicial. El nodo obtiene el valor decimal de time_period, asocia _on_parameters_change como callback de cambio de parámetros y escribe en el logger informativo que el servidor de parámetros quedó inicializado junto con el valor de time_period.

4. Ejecución y validación de cambios. El programa entra en rclpy.spin y, ante cada intento de modificar parámetros, _on_parameters_change recorre la lista recibida, revisa que time_period no sea menor que 0.0 ni mayor que 10.0, registra una advertencia si el valor está fuera de rango y regresa un SetParametersResult indicando si el proceso fue exitoso o hubo error en la validación.

5. Cierre del nodo. Si ocurre KeyboardInterrupt, el nodo registra una advertencia de interrupción y, al salir del bloque principal, el bloque finally llama a rclpy.shutdown para finalizar el entorno de ROS 2.
---

## param_srv_launch.py

### Descripción General

DEfine la inicialización del nodo param_srv del paquete dofbot_config con valores obtenidos desde variables de entorno. Al ejecutarse, consulta las variables de entorno ROBOT_NAME e IPADDR asignando 'VIRTUAL' y '127.0.0.1' como valores predeterminados cuando no están definidas, construye una acción de tipo Node con el nombre del robot en minúsculas como espacio de nombres y como parámetro robot_name junto con la dirección IP como parámetro ip_address, agrega esa acción a un objeto LaunchDescription y devuelve dicho objeto al sistema de lanzamiento.

Para ejecutarse requiere los módulos LaunchDescription de launch, Node de launch_ros.actions y os de la biblioteca estándar de Python, además de contar con el paquete dofbot_config y su ejecutable param_srv.

---

### Código Fuente

```
# 1.Importar las librerias y funciones necesarias para
# crear las acciones de ros launch
from launch import LaunchDescription
from launch.substitutions import LaunchConfiguration, EnvironmentVariable
from launch_ros.actions import Node
# 2. Importar las librerias utilitarias 
# # en este caso, acceso a las funciones del SO
# import re # REGEX - Regular Expressions
import os # Libreria de python para acceder  las funciones del SO

# ROS2_NAMESPACE_PATTERN = re.compile(r"^[a-z0-9_]+$")

# def validate_robot_name()

# 3. Funcion para definir las acciones del nodo(s)
# y otros elementos de ROS a utilizar
def generate_launch_description():
    # Si existe la variable de entorno 'ROBOT_NAME' obtiene el nombre
    # de lo contrario coloca la palabra 'VIRTUAL'
    robot_name = os.getenv('ROBOT_NAME', 'VIRTUAL')
    robot_ip = os.getenv('IPADDR', '127.0.0.1') 
    # Nota: 127.0.0.1 es la direccion que recibe localhost

    # 4. Crear el objeto LaunchDescription
    ld = LaunchDescription()
    
    # 5. Determinamos los elementos a ejecutar
    # 5.1 Definimos un nodo y los elementos con los cuales se ejecutara
    param_srv_node = Node(
        package='dofbot_config',
        executable='param_srv',
        namespace=robot_name.lower(),
        parameters=[{
            'robot_name': robot_name.lower(),
            'ip_address': robot_ip
        }]
    )

    # 6. Agregamos todas las acciones a lanzar en el orden necesario
    ld.add_action(param_srv_node)

    # 7. Regresamos el objeto LaunchDescription con 
    # las acciones ya configuradas
    return ld


```

---

### Análisis del Código


#### Interfaces y dependencias principales

DEpende de los módulos externos, variables de entorno, atributos del nodo y puntos de entrada que el archivo utiliza para configurar y arrancar el nodo desde ROS 2, ya que se define de dónde provienen los valores iniciales, cómo se organiza el espacio de nombres del nodo y qué función espera ROS 2 para ejecutar el lanzamiento.

- Módulos de lanzamiento y sistema operativo. Importa LaunchDescription desde launch, Node desde launch_ros.actions y os desde la biblioteca estándar de Python, además de incluir importaciones de LaunchConfiguration, EnvironmentVariable y líneas comentadas asociadas a expresiones regulares y validación de nombre de robot.

- Variables de entorno de entrada. Lee ROBOT_NAME con valor predeterminado 'VIRTUAL' e IPADDR con valor predeterminado '127.0.0.1' mediante os.getenv.

- Acción de nodo en ROS 2. Instancia Node configurando el paquete 'dofbot_config', el ejecutable 'param_srv', el espacio de nombres robot_name.lower() y una lista con un diccionario de parámetros que asigna 'robot_name' con robot_name.lower() e 'ip_address' con robot_ip.

- Función de entrada del lanzador. Define generate_launch_description para construir, poblar y devolver el objeto LaunchDescription que ROS 2 interpreta al cargar el archivo.


---

#### Funcionamiento

Al cargarse el archivo se obtienen los valores de entorno, se crea el contenedor de acciones, se configura el nodo con su espacio de nombres y parámetros, se agrega el nodo al lanzamiento y se entrega la descripción resultante.

1. Lectura de variables de entorno. generate_launch_description consulta ROBOT_NAME usando 'VIRTUAL' si no existe y consulta IPADDR usando '127.0.0.1' si no existe.

2. Creación de la descripción de lanzamiento. Se crea una instancia vacía de LaunchDescription asignada a la variable ld.

3. Configuración del nodo. Se define param_srv_node mediante Node apuntando al paquete 'dofbot_config' y al ejecutable 'param_srv', estableciendo el espacio de nombres en minúsculas a partir de robot_name y enviando los parámetros 'robot_name' en minúsculas y 'ip_address' con el valor de robot_ip.

4. Registro de la acción. Se añade param_srv_node a ld mediante ld.add_action.

5. Retorno de la descripción. La función devuelve ld con la acción configurada para que el sistema de lanzamiento de ROS 2 ponga en marcha el nodo.
---
## dofbot_config.yaml

### Descripción General

El archivo define un conjunto base de parámetros en formato YAML para el sistema robótico DOFBOT, en él se agrupan bajo el comodín de alcance amplio y la sección ros__parameters valores relacionados con la dirección IP del robot, los nombres de las seis articulaciones, sus valores articulares iniciales en cero, el identificador o modo del robot, el periodo de muestreo y las velocidades angular y lineal.

Para funcionar depende del cargador de parámetros del entorno de ejecución o de los nodos y archivos de lanzamiento que lo incorporen al iniciar componentes del sistema. No ejecuta código por sí mismo ni define comportamientos activos, sino que provee valores de configuración listos para ser leídos por nodos compatibles con los nombres de parámetros declarados.

---

### Código Fuente

```
# /**: Es un comodín (wildcard) que permite que cualquier nodo cargue estos parámetros. 
# Si es necsario que solo un nodo específico los use, se debe cambiar /** por el nombre de tu nodo (por ejemplo, /nombre_nodo)
/**:
  ros__parameters: #ros__parameters: Es la sección obligatoria donde ROS 2 busca las variables.
    ip_address: 192.168.200.128
    joint_names:
      - base_joint
      - arm_joint_1
      - arm_joint_2
      - arm_joint_3
      - arm_joint_4
      - arm_joint_5
    joint_values:
      - 0.0
      - 0.0
      - 0.0
      - 0.0
      - 0.0
      - 0.0
    robot_name: VIRTUAL
    time_period: 0.01
    vel_ang: 0.15
    vel_lin: 0.20


```

---

### Análisis del Código


#### Interfaces y dependencias principales

Etablecen el alcance dentro del grafo de nodos, los nombres y tipos de datos esperados y el soporte necesario para cargar archivos YAML en ROS 2.

- Utiliza el comodín /** para que cualquier nodo pueda cargar los valores y agrupa las variables bajo la clave ros__parameters requerida por ROS 2.

- Define ip_address con el valor 192.168.200.128 y robot_name con el valor VIRTUAL.

- Declara joint_names con base_joint, arm_joint_1, arm_joint_2, arm_joint_3, arm_joint_4 y arm_joint_5, junto con joint_values inicializado con seis valores 0.0.

- Establece time_period en 0.01, vel_ang en 0.15 y vel_lin en 0.20.

- Requiere un nodo  que lea el archivo YAML y asigne los parámetros a los nodos del sistema.


---

#### Funcionamiento

Al ser leído, el sistema interpreta la estructura jerárquica del archivo y aplica cada parámetro a los nodos que coincidan con el alcance definido.

1. El sistema de parámetros de ROS 2 evalúa la clave /**, permitiendo que los valores definidos dentro de ros__parameters estén disponibles para cualquier nodo compatible.

2. Lectura de parámetros escalares. Se cargan los valores individuales ip_address, robot_name, time_period, vel_ang y vel_lin con sus respectivos valores numéricos o de texto.

3. Se cargan las secuencias joint_names con los seis identificadores articulares y joint_values con los seis valores flotantes iniciales en 0.0.

4. Los nodos que declaren estos mismos nombres de parámetros reciben los valores cargados desde el archivo al iniciar o al actualizar su configuración.

# Análisis de Resultados

dofbot_config establece una estructura ordenada y coherente en ROS 2 para centralizar y validar los parámetros operativos del brazo robótico DOFBOT a través de parameter_srv.py, param_srv_launch.py y dofbot_config.yaml dentro de un paquete ament_python. La revisión estática de estos archivos y de la organización de carpetas del paquete confirma que el diseño separa adecuadamente la declaración y comprobación de parámetros del lanzamiento y de los valores de configuración, lo cual facilita mantener la trazabilidad del sistema aun cuando no se cuente con ejecución en vivo.

Asimismo, el contraste entre los componentes del paquete evidencia aspectos puntuales que conviene alinear en futuras iteraciones, tales como completar las validaciones pendientes para el resto de parámetros en parameter_srv.py, unificar o definir con claridad la precedencia entre los valores por defecto del nodo, las variables de entorno del lanzador y los datos de dofbot_config.yaml, y asegurar que la regla de instalación de archivos de lanzamiento en setup.py incluya param_srv_launch.py. 
---

# Conclusiones

### De La Parra Treviño Aldo Santiago

Se comprobó que revisar el código y la estructura del paquete con atención permite detectar detalles clave de integración, como el nombre del archivo de lanzamiento frente a la regla de instalación en setup.py, y dejar el reporte bien fundamentado incluso cuando no se pueden correr pruebas en vivo.

### López González Pamela Citlali Atletl

La organización del paquete en carpetas como dofbot_config, launch, config, resource y test, junto con los archivos de empaquetado de Python, define cómo se ordenan los módulos y cómo se instalan los recursos del proyecto y además incluso sin contar con ejecución en vivo en el entorno de pruebas, una revisión estática detallada y comparativa de los archivos y sus reglas de instalación permite detectar inconsistencias técnicas y documentar con precisión el estado real del paquete.


### Montiel García Germán

Separar la definición y validación de parámetros en el paquete dofbot_config permite organizar de forma clara los valores operativos del brazo robótico DOFBOT sin mezclar esos datos directamente con la lógica de ejecución de otros nodos. También centralizar elementos como el periodo de muestreo, las velocidades lineal y angular, los nombres y valores articulares, el nombre del robot y la dirección IP facilita mantener una base de configuración ordenada y comprensible para el sistema.

### Deloya Marín Erick

El nodo ParamSrv no solo declara parámetros individuales y en grupo al iniciar, sino que también incorpora un mecanismo de revisión cuando se solicitan cambios durante la ejecución, comprobando en este caso que el periodo de muestreo se mantenga dentro de un rango definido y devolviendo un resultado explícito. DE esta forma evitamos configuraciones fuera de margen en tiempo de ejecución y que deja una base clara para extender la comprobación hacia los demás parámetros pendientes.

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

- Open Robotics, "Parameters — ROS 2 Documentation: Jazzy," ROS.org. [En línea]. Disponible en: https://docs.ros.org/en/jazzy/Concepts/Basic/About-Parameters.html
- Open Robotics, "Understanding parameters — ROS 2 Documentation: Jazzy," ROS.org. [En línea]. Disponible en: https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html
- Open Robotics, "Migrating YAML parameter files from ROS 1 to ROS 2 — ROS 2 Documentation: Foxy," ROS.org. [En línea]. Disponible en: https://docs.ros.org/en/foxy/How-To-Guides/Parameters-YAML-files-migration-guide.html
- Open Robotics, "Managing large projects — ROS 2 Documentation: Humble," ROS.org. [En línea]. Disponible en: https://docs.ros.org/en/humble/Tutorials/Intermediate/Launch/Using-ROS2-Launch-For-Large-Projects.html
- Open Robotics, "Parameters — ROS 2 Documentation: Lyrical," ROS.org. [En línea]. Disponible en: https://docs.ros.org/en/lyrical/ROS-Framework/About-Parameters.html