Documentación de Dofbot_services (dofbot_server.py y dofbot_srv_client.py)CódigoDescriptionAsignaturaTemas Selectos de Mecatrónica: Formación de Desarrolladores de Robótica e Inteligencia ArtificialTSM-2027-1Proyecto de Documentación TécnicaTsmDocs-2027-1Sistema Robótico DOFBOT - Módulo Dofbot_services (Cliente/Servidor de Estado)ContenidoObjetivoIntroducciónDesarrolloAnálisis de ResultadosConclusionesAutorReferenciasObjetivoDocumentar la implementación conjunta de los scripts dofbot_server.py y dofbot_srv_client.py que integran el módulo Dofbot_services en ROS 2, describiendo su arquitectura cliente-servidor basada en la interfaz personalizada GetStatus del paquete dofbot_interfaces para la consulta y validación de estado del sistema robótico DOFBOT.IntroducciónEl presente documento describe dos nodos de ROS 2 desarrollados en Python que operan en conjunto para establecer una comunicación síncrona de tipo solicitud-respuesta mediante el servicio dofbot_status_srv:dofbot_server.py: define el nodo servidor (dofbot_server_node) encargado de atender peticiones de estado, procesar la información recibida y devolver la respuesta estructurada.dofbot_srv_client.py: define el nodo cliente (service_client_node) encargado de esperar la disponibilidad del servicio con reintentos temporizados, enviar la petición con el estado solicitado y registrar la respuesta obtenida.En arquitecturas robóticas modulares, el patrón cliente-servidor de ROS 2 resulta útil para operaciones puntuales bajo demanda (como verificaciones de estado, diagnósticos o transiciones de modo), separando la lógica de atención de peticiones de los nodos que solicitan información o coordinación.DesarrolloDescripción GeneralEl módulo Dofbot_services está compuesto por dos nodos independientes en rclpy que comparten el nombre de servicio 'dofbot_status_srv' y el tipo de mensaje GetStatus (dofbot_interfaces.srv):El servidor (DofbotSrcSrv) expone el servicio 'dofbot_status_srv' y permanece en ejecución continua mediante rclpy.spin(srv_node), esperando solicitudes entrantes.El cliente (DofbotSrvClient) verifica cada segundo si el servicio está activo hasta agotar un contador de 3 reintentos (__wait_count = 3).Si el servicio responde dentro del margen de espera, el cliente construye un objeto GetStatus.Request(), asigna is_robot_active = is_active (enviando True en init_client), invoca call_async(...) y bloquea hasta completar el futuro con rclpy.spin_until_future_complete(...).El servidor ejecuta _on_status_srv_rqt(...), evalúa robot_checkup_proc = not is_active (con un bloque marcador # TODO: Cualquier proceso que se requiera), asigna is_active, success = True y string_status_message = "Todo OK", y retorna response.Finalmente, el cliente imprime mediante su logger los campos is_active, success y string_status_message cuando el resultado es válido.Código Fuentedofbot_server.pyPython#!/usr/bin/env python3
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
dofbot_srv_client.pyPython#!/usr/bin/env python3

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
Análisis del CódigoImportaciones y Tipo de Servicio Compartido (dofbot_server.py y dofbot_srv_client.py)Python#!/usr/bin/env python3
import rclpy
from rclpy.node import Node
from dofbot_interfaces.srv import GetStatus
Ambos scripts utilizan el intérprete python3 y se apoyan en las siguientes importaciones:rclpy: biblioteca cliente de ROS 2 para Python que gestiona la inicialización, ejecución y cierre del contexto ROS.Node: clase base de la cual heredan DofbotSrcSrv y DofbotSrvClient.GetStatus: definición del servicio importada desde dofbot_interfaces.srv, que estructura los campos de solicitud (request.is_robot_active) y respuesta (response.is_active, response.success y response.string_status_message).Inicialización del Nodo Servidor y Creación del Servicio (dofbot_server.py)Pythonclass DofbotSrcSrv(Node):
    def __init__(self, node_name):
        super().__init__(node_name)
    # creacion del servidor
        self.__status_server = self.create_service(
            GetStatus,
            'dofbot_status_srv',
            self._on_status_srv_rqt
        )
        self.get_logger().info(f"'{node_name}' inicializado, status_srv listo.")
La clase DofbotSrcSrv inicializa el nodo con super().__init__(node_name) y registra el servidor mediante self.create_service(...):Tipo de servicio: GetStatus.Nombre del servicio: 'dofbot_status_srv'.Función callback: self._on_status_srv_rqt, ejecutada cada vez que llega una petición.Registro informativo: notifica mediante get_logger().info(...) que el nodo y el servicio están listos.Procesamiento de Peticiones y Construcción de Respuesta (dofbot_server.py)Python    def _on_status_srv_rqt(self, request:GetStatus.Request, response:GetStatus.Response):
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
El método _on_status_srv_rqt recibe request y response y realiza las siguientes acciones:Registra en consola la recepción de la petición ("Recibi una petición...").Extrae el booleano request.is_robot_active y evalúa robot_checkup_proc = not is_active, dejando el comentario # TODO: Cualquier proceso que se requiera como punto de extensión para rutinas de verificación o lógica de control adicionales.Completa los campos de response (is_active, success = True y string_status_message = "Todo OK") y devuelve response al cliente.Ciclo de Vida del Nodo Servidor (dofbot_server.py)Pythondef init_node(args=None):
    rclpy.init(args=args)
    srv_node = DofbotSrcSrv('dofbot_server_node')
    rclpy.spin(srv_node)
    rclpy.shutdown()

if __name__ == "__main__":
    init_node()
La función init_node inicializa rclpy, instancia DofbotSrcSrv('dofbot_server_node'), mantiene el nodo activo escuchando peticiones mediante rclpy.spin(srv_node) y libera los recursos con rclpy.shutdown() al finalizar.Inicialización del Cliente y Contador de Espera (dofbot_srv_client.py)Pythonclass DofbotSrvClient(Node):
    def __init__(self, node_name):
        super().__init__(node_name)
        self.__srv_client = self.create_client(
            GetStatus,
            'dofbot_status_srv'
        )
        self.__wait_count = 3
        self.get_logger().info(f"Cliente inicializado...")
La clase DofbotSrvClient hereda de Node y configura:self.__srv_client: cliente ROS 2 asociado al servicio 'dofbot_status_srv' con interfaz GetStatus.self.__wait_count = 3: número máximo de reintentos de espera antes de abortar la solicitud si el servidor no responde.Espera del Servicio, Llamada Asíncrona y Sincronización (dofbot_srv_client.py)Python    def call_service(self, is_active:bool):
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
El método call_service(is_active: bool) gestiona la conexión y el intercambio de datos:Espera al servicio en intervalos de 1.0 segundo mediante wait_for_service(timeout_sec=1.0).Decrementa __wait_count en cada intento y, si llega a 0, emite una advertencia ("Excedido en tiempor abortando la llamada.") y retorna None.Restablece self.__wait_count = 3 cuando el servicio está disponible.Construye GetStatus.Request(), asigna peticion.is_robot_active = is_active, envía la solicitud de forma asíncrona con call_async(...), espera la respuesta con rclpy.spin_until_future_complete(self, future=self.future) y retorna self.future.result().Ejecución Principal del Cliente y Lectura de Respuesta (dofbot_srv_client.py)Pythondef init_client(args=None):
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
La función init_client crea el nodo "service_client_node", llama a service_client.call_service(True) y, si resultado no es None, muestra por consola los valores de resultado.is_active, resultado.success y resultado.string_status_message antes de llamar a rclpy.shutdown().Análisis de ResultadosLos códigos dofbot_server.py y dofbot_srv_client.py implementan la estructura de comunicación de servicio de ROS 2 para el módulo Dofbot_services, pero aún no incorporan lecturas reales de sensores ni comandos físicos sobre el manipulador DOFBOT (la lógica actual en _on_status_srv_rqt invierte is_robot_active mediante not is_active y mantiene un bloque # TODO pendiente de integración). Por ello, su validación en esta etapa corresponde al flujo lógico de comunicación y manejo de respuesta del servicio, y no al control de movimiento físico del robot.Cuando ambos nodos se ejecutan en un entorno ROS 2 con el paquete dofbot_interfaces compilado y en el PATH / entorno sourced, se espera el siguiente comportamiento:Si dofbot_server_node está activo y service_client_node invoca call_service(True), el servidor recibe la petición, calcula robot_checkup_proc = False (not True) y devuelve is_active = False, success = True y string_status_message = "Todo OK", lo cual el cliente registra mediante su logger.Si dofbot_server_node no está disponible, el cliente realiza reintentos de 1 segundo hasta agotar los 3 intentos configurados y aborta la llamada devolviendo None sin bloquear indefinidamente.Para ejecutar y verificar ambos nodos en condiciones operativas se requieren:Entorno ROS 2 configurado y espacio de trabajo con dofbot_interfaces compilado (source install/setup.bash).Permisos de ejecución o invocación mediante Python (python3) sobre dofbot_server.py y dofbot_srv_client.py.Implementación posterior de la lógica de diagnóstico o hardware en el bloque # TODO de _on_status_srv_rqt si se requiere reflejar el estado real del manipulador DOFBOT.ConclusionesDe La Parra Treviño Aldo SantiagoLa revisión conjunta de dofbot_server.py y dofbot_srv_client.py permitió observar cómo se desacopla la atención de peticiones de estado de la lógica que las solicita mediante un servicio de ROS 2. Asimismo, se identificó la importancia de definir contratos de datos claros en dofbot_interfaces para mantener consistencia entre el servidor y el cliente.López González Pamela Citlali AtletlEl análisis del cliente DofbotSrvClient mostró cómo el uso de un tiempo de espera acotado y un contador de reintentos evita que un nodo quede bloqueado indefinidamente cuando el servicio aún no está disponible. Esta práctica mejora la robustez de la comunicación en sistemas robóticos distribuidos.Montiel García GermánA través del estudio de _on_status_srv_rqt y call_service se comprendió el ciclo completo de intercambio de mensajes en rclpy, desde la creación de GetStatus.Request() hasta la sincronización con rclpy.spin_until_future_complete(...) y la lectura de los campos de respuesta. También se evidenció cómo el bloque # TODO prepara el servidor para integrar verificaciones reales del sistema en etapas posteriores.Deloya Marín ErickLa estructuración de ambos scripts en clases que heredan de Node y en funciones de inicialización (init_node e init_client) facilita su mantenimiento y reutilización dentro del proyecto DOFBOT. Contar con una base modular permite ampliar el servicio con nuevas comprobaciones o parámetros sin alterar el esquema general de comunicación.AutorInicialesIntegranteDSPTDe La Parra Treviño Aldo SantiagoLGPCALópez González Pamela Citlali AtletlMGGMontiel García GermánDMEDeloya Marín ErickReferenciasMacenski, S., Foote, T., Gerkey, B., Lalancette, C., & Woodall, W. (2022). Robot Operating System 2: Design, Architecture, and Uses in the Wild. Science Robotics, 7(66), eabm6074.Quigley, M., Gerkey, B., & Smart, W. D. (2015). Programming Robots with ROS: A Practical Introduction to the Robot Operating System. O'Reilly Media.Open Robotics. (2024). ROS 2 Documentation: Jazzy Jalisco Documentation — Understanding ROS 2 Services. Open Robotics.Python Software Foundation. (2024). Python 3 Documentation. Python Software Foundation.
