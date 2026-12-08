# Documentación Técnica del Controlador DOFBOT (`Arm_Lib.py`)

| Código | Description |
| :--- | :--- |
| **Asignatura** | Temas Selectos de Mecatrónica: Formación de Desarrolladores de Robótica e Inteligencia Artificial |
| **TSM-2027-1** | Proyecto de Documentación Técnica |
| **TsmDocs-2027-1** | Sistema Robótico DOFBOT - Módulo Driver y Control de Actuadores (`Arm_Lib`) |

## Contenido

* [Objetivo](#objetivo)
* [Introducción](#introducción)
* [Desarrollo](#desarrollo)
  * [1. Inicialización y Comunicación I²C](#1-inicialización-y-comunicación-ic)
  * [2. Control de Servomotores Seriales (Escritura y Sincronización)](#2-control-de-servomotores-seriales-escritura-y-sincronización)
  * [3. Lectura, Diagnóstico y Configuración de Servomotores](#3-lectura-diagnóstico-y-configuración-de-servomotores)
  * [4. Control de Servomotores PWM](#4-control-de-servomotores-pwm)
  * [5. Gestión de Grupos de Acciones y Modo Aprendizaje](#5-gestión-de-grupos-de-acciones-y-modo-aprendizaje)
  * [6. Periféricos Integrados y Sistema (LEDs RGB, Buzzer y Placa)](#6-periféricos-integrados-y-sistema-leds-rgb-buzzer-y-placa)
* [Análisis Técnico](#análisis-técnico)
* [Conclusiones](#conclusiones)
* [Autor](#autor)
* [Referencias](#referencias)

---

## Objetivo

Documentar la arquitectura, métodos y funcionamiento interno de la biblioteca `Arm_Lib.py`, encargada de gestionar la comunicación de bajo nivel mediante el protocolo I²C entre el sistema operativo y la tarjeta controladora del manipulador robótico DOFBOT para el accionamiento de servomotores y periféricos integrados.

## Introducción

En el desarrollo de software para sistemas robóticos, la comunicación entre los programas de control de alto nivel y el hardware de actuación requiere una capa intermedia que traduzca instrucciones lógicas en comandos de bajo nivel. Dentro de la arquitectura del proyecto, el archivo `Arm_Lib.py` cumple exactamente esta función como biblioteca principal de control (*driver*), proporcionando una interfaz orientada a objetos mediante la clase `Arm_Device` para interactuar con la tarjeta controladora del manipulador robótico DOFBOT.

A nivel de comunicación, el código implementa el protocolo serial **I²C** utilizando la biblioteca estándar `smbus` de Python desde una placa **NVIDIA Jetson**. En el constructor de la clase (`__init__`), se inicializa la conexión sobre el bus `1` (`smbus.SMBus(1)`) apuntando a la dirección de dispositivo `0x15` (`self.addr = 0x15`). Toda la interacción con el hardware se realiza mediante operaciones de lectura y escritura de bytes y bloques de datos (`write_byte_data`, `write_i2c_block_data`, `read_byte_data` y `read_word_data`), encapsulando el manejo de registros hexadecimales y operaciones a nivel de bits (*bit-shifting* y máscaras `0xFF`) para que los programas externos puedan operar mediante llamadas a métodos simples.

Respecto al control de movimiento, el código gestiona dos tipos de actuadores:
1. **Servomotores de bus serial (ID 1 al 6):** El archivo incluye métodos para controlar servos de forma individual (`Arm_serial_servo_write` y `Arm_serial_servo_write_any`) o simultánea (`Arm_serial_servo_write6` y `Arm_serial_servo_write6_array`). Internamente, el código recibe ángulos en grados y los convierte mediante interpolación lineal a valores numéricos de posición antes de enviarlos por I²C: para los servos con ID `1, 2, 3, 4` y `6` mapea un rango de `0° a 180°` a valores entre `900 y 3100`, mientras que para el servo con ID `5` mapea un rango de `0° a 270°` a valores entre `380 y 3700`. Además, para los servos `2, 3` y `4`, el código invierte el ángulo ingresado mediante la operación `180 - angle`.
2. **Servomotores PWM:** Mediante el método `Arm_PWM_servo_write`, el módulo permite enviar ángulos directos (`0° a 180°`) a canales PWM específicos (`1 a 6`) o de forma simultánea (`id = 0`) sin realizar la conversión a pulsos de los servos seriales.

Finalmente, la biblioteca integra funciones complementarias de diagnóstico, configuración y control de periféricos presentes en la placa, entre las que se encuentran:
* **Lectura y configuración de servos:** Obtención del ángulo actual (`Arm_serial_servo_read` y `Arm_serial_servo_read_any`), verificación de estado de conexión (`Arm_ping_servo`), calibración y lectura de estado del punto neutro (`Arm_serial_servo_write_offset_switch` y `Arm_serial_servo_write_offset_state`), control de activación o liberación de torque (`Arm_serial_set_torque`) y reasignación de identificadores (`Arm_serial_set_id`).
* **Secuencias de movimiento:** Grabación, consulta, ejecución y borrado de grupos de acciones almacenados en memoria (`Arm_Action_Study`, `Arm_Read_Action_Num`, `Arm_Action_Mode` y `Arm_Clear_Action`).
* **Periféricos y sistema:** Control de color para iluminación RGB (`Arm_RGB_set` y `Arm_Product_Select`), configuración del botón físico (`Arm_Button_Mode`), activación y apagado del zumbador acústico (`Arm_Buzzer_On` y `Arm_Buzzer_Off`), consulta de versión de hardware (`Arm_get_hardversion`) y reinicio de la tarjeta controladora (`Arm_reset`).



#!/usr/bin/env python3
#coding: utf-8
import smbus
import time
# Versión de la biblioteca: V0.0.4

# ==============================================================================
# CLASE PRINCIPAL: Arm_Device
# Controlador de bajo nivel (driver) para el manipulador robótico DOFBOT
# ==============================================================================
class Arm_Device(object):

    # --------------------------------------------------------------------------
    # 1. INICIALIZACIÓN Y CONFIGURACIÓN DEL BUS I²C
    # --------------------------------------------------------------------------
    def __init__(self):
        self.addr = 0x15               # Dirección esclava I²C de la tarjeta controladora
        self.bus = smbus.SMBus(1)      # Inicializa el bus I²C 1 (puerto GPIO en NVIDIA Jetson)

    # --------------------------------------------------------------------------
    # 2. CONTROL DE MOVIMIENTO DE SERVOMOTORES SERIALES
    # --------------------------------------------------------------------------

    # Controla el ángulo de un servo individual (id: 1-6; si id=0 mueve los 6 servos)
    # Parámetros: id (int), angle (0-180° o 0-270° en servo 5), time (tiempo en ms)
    def Arm_serial_servo_write(self, id, angle, time):
        if id == 0:  # Modo de control simultáneo para los 6 servomotores
            self.Arm_serial_servo_write6(angle, angle, angle, angle, angle, angle, time)
        elif id == 2 or id == 3 or id == 4:  # Servos con orientación física invertida
            angle = 180 - angle
            # Mapeo lineal de grados (0-180) a pulsos de posición (900-3100)
            pos = int((3100 - 900) * (angle - 0) / (180 - 0) + 900)
            # División de posición y tiempo en bytes alto (H) y bajo (L)
            value_H = (pos >> 8) & 0xFF
            value_L = pos & 0xFF
            time_H = (time >> 8) & 0xFF
            time_L = time & 0xFF
            try:
                # Envía trama al registro 0x10 + id
                self.bus.write_i2c_block_data(self.addr, 0x10 + id, [value_H, value_L, time_H, time_L])
            except:
                print('Arm_serial_servo_write I2C error')
        elif id == 5:  # Servo 5 (muñeca) con rango extendido de 0 a 270 grados
            # Mapeo lineal de grados (0-270) a pulsos de posición (380-3700)
            pos = int((3700 - 380) * (angle - 0) / (270 - 0) + 380)
            value_H = (pos >> 8) & 0xFF
            value_L = pos & 0xFF
            time_H = (time >> 8) & 0xFF
            time_L = time & 0xFF
            try:
                self.bus.write_i2c_block_data(self.addr, 0x10 + id, [value_H, value_L, time_H, time_L])
            except:
                print('Arm_serial_servo_write I2C error')
        else:  # Servos 1 y 6 con rango estándar de 0 a 180 grados sin inversión
            pos = int((3100 - 900) * (angle - 0) / (180 - 0) + 900)
            value_H = (pos >> 8) & 0xFF
            value_L = pos & 0xFF
            time_H = (time >> 8) & 0xFF
            time_L = time & 0xFF
            try:
                self.bus.write_i2c_block_data(self.addr, 0x10 + id, [value_H, value_L, time_H, time_L])
            except:
                print('Arm_serial_servo_write I2C error')

    # Controla cualquier servo serial en el bus (id: 1-250; id=0 envía comando global)
    # Rango estándar: 0-180° mapeado a 900-3100 pulsos
    def Arm_serial_servo_write_any(self, id, angle, time):
        if id != 0:  # Envío a un ID específico mediante el registro 0x19
            pos = int((3100 - 900) * (angle - 0) / (180 - 0) + 900)
            value_H = (pos >> 8) & 0xFF
            value_L = pos & 0xFF
            time_H = (time >> 8) & 0xFF
            time_L = time & 0xFF
            try:
                self.bus.write_i2c_block_data(self.addr, 0x19, [id & 0xff, value_H, value_L, time_H, time_L])
            except:
                print('Arm_serial_servo_write_any I2C error')
        elif id == 0:  # Transmisión grupal a todos los servos mediante el registro 0x17
            pos = int((3100 - 900) * (angle - 0) / (180 - 0) + 900)
            value_H = (pos >> 8) & 0xFF
            value_L = pos & 0xFF
            time_H = (time >> 8) & 0xFF
            time_L = time & 0xFF
            try:
                self.bus.write_i2c_block_data(self.addr, 0x17, [value_H, value_L, time_H, time_L])
            except:
                print('Arm_serial_servo_write_any I2C error')

    # Calibra el punto neutro (offset) con un clic en el registro 0x1c
    # Parámetros: id (1-6 para fijar offset actual, 0 para restaurar valores de fábrica)
    def Arm_serial_servo_write_offset_switch(self, id):
        try:
            if id > 0 and id < 7:
                self.bus.write_byte_data(self.addr, 0x1c, id)
            elif id == 0:
                self.bus.write_byte_data(self.addr, 0x1c, 0x00)
                time.sleep(.5)
        except:
            print('Arm_serial_servo_write_offset_switch I2C error')

    # Lee el estado de la calibración de punto neutro desde el registro 0x1b
    # Retorna: 0 (ID no encontrado), 1 (calibración exitosa), 2 (fuera de rango)
    def Arm_serial_servo_write_offset_state(self):
        try:
            self.bus.write_byte_data(self.addr, 0x1b, 0x01)
            time.sleep(.001)
            state = self.bus.read_byte_data(self.addr, 0x1b)
            return state
        except:
            print('Arm_serial_servo_write_offset_state I2C error')
        return None

    # Controla simultáneamente los 6 servos recibiendo una lista/arreglo de ángulos (joints)
    # Rango permitido: S1-S4 y S6 (0-180°), S5 (0-270°)
    def Arm_serial_servo_write6_array(self, joints, time):
        s1, s2, s3, s4, s5, s6 = joints[0], joints[1], joints[2], joints[3], joints[4], joints[5]
        if s1 > 180 or s2 > 180 or s3 > 180 or s4 > 180 or s5 > 270 or s6 > 180:
            print("The parameter input range is not within 0-180!")
            return
        try:
            # Conversión de ángulo a pulsos para cada articulación (invirtiendo S2, S3 y S4)
            pos = int((3100 - 900) * (s1 - 0) / (180 - 0) + 900)
            value1_H = (pos >> 8) & 0xFF
            value1_L = pos & 0xFF

            s2 = 180 - s2
            pos = int((3100 - 900) * (s2 - 0) / (180 - 0) + 900)
            value2_H = (pos >> 8) & 0xFF
            value2_L = pos & 0xFF

            s3 = 180 - s3
            pos = int((3100 - 900) * (s3 - 0) / (180 - 0) + 900)
            value3_H = (pos >> 8) & 0xFF
            value3_L = pos & 0xFF

            s4 = 180 - s4
            pos = int((3100 - 900) * (s4 - 0) / (180 - 0) + 900)
            value4_H = (pos >> 8) & 0xFF
            value4_L = pos & 0xFF

            pos = int((3700 - 380) * (s5 - 0) / (270 - 0) + 380)
            value5_H = (pos >> 8) & 0xFF
            value5_L = pos & 0xFF

            pos = int((3100 - 900) * (s6 - 0) / (180 - 0) + 900)
            value6_H = (pos >> 8) & 0xFF
            value6_L = pos & 0xFF

            time_H = (time >> 8) & 0xFF
            time_L = time & 0xFF

            # Empaquetado de 12 bytes de posición y 2 bytes de tiempo
            data = [value1_H, value1_L, value2_H, value2_L, value3_H, value3_L,
                    value4_H, value4_L, value5_H, value5_L, value6_H, value6_L]
            timeArr = [time_H, time_L]
            s_id = 0x1d
            # Escritura del tiempo en registro 0x1e y posiciones en registro 0x1d
            self.bus.write_i2c_block_data(self.addr, 0x1e, timeArr)
            self.bus.write_i2c_block_data(self.addr, s_id, data)
        except:
            print('Arm_serial_servo_write6 I2C error')

    # Controla simultáneamente los 6 servos pasando cada ángulo como parámetro individual
    def Arm_serial_servo_write6(self, s1, s2, s3, s4, s5, s6, time):
        if s1 > 180 or s2 > 180 or s3 > 180 or s4 > 180 or s5 > 270 or s6 > 180:
            print("The parameter input range is not within 0-180!")
            return
        try:
            # Conversión de ángulo a pulsos para cada articulación (invirtiendo S2, S3 y S4)
            pos = int((3100 - 900) * (s1 - 0) / (180 - 0) + 900)
            value1_H = (pos >> 8) & 0xFF
            value1_L = pos & 0xFF

            s2 = 180 - s2
            pos = int((3100 - 900) * (s2 - 0) / (180 - 0) + 900)
            value2_H = (pos >> 8) & 0xFF
            value2_L = pos & 0xFF

            s3 = 180 - s3
            pos = int((3100 - 900) * (s3 - 0) / (180 - 0) + 900)
            value3_H = (pos >> 8) & 0xFF
            value3_L = pos & 0xFF

            s4 = 180 - s4
            pos = int((3100 - 900) * (s4 - 0) / (180 - 0) + 900)
            value4_H = (pos >> 8) & 0xFF
            value4_L = pos & 0xFF

            pos = int((3700 - 380) * (s5 - 0) / (270 - 0) + 380)
            value5_H = (pos >> 8) & 0xFF
            value5_L = pos & 0xFF

            pos = int((3100 - 900) * (s6 - 0) / (180 - 0) + 900)
            value6_H = (pos >> 8) & 0xFF
            value6_L = pos & 0xFF

            time_H = (time >> 8) & 0xFF
            time_L = time & 0xFF

            # Empaquetado de 12 bytes de posición y 2 bytes de tiempo
            data = [value1_H, value1_L, value2_H, value2_L, value3_H, value3_L,
                    value4_H, value4_L, value5_H, value5_L, value6_H, value6_L]
            timeArr = [time_H, time_L]
            s_id = 0x1d
            # Escritura del tiempo en registro 0x1e y posiciones en registro 0x1d
            self.bus.write_i2c_block_data(self.addr, 0x1e, timeArr)
            self.bus.write_i2c_block_data(self.addr, s_id, data)
        except:
            print('Arm_serial_servo_write6 I2C error')

    # --------------------------------------------------------------------------
    # 3. LECTURA DE POSICIÓN, DIAGNÓSTICO Y CONFIGURACIÓN DE SERVOMOTORES
    # --------------------------------------------------------------------------

    # Lee el ángulo actual de un servo específico (id: 1-6)
    # Retorna: ángulo en grados (0-180° o 0-270° en servo 5), o None en caso de error
    def Arm_serial_servo_read(self, id):
        if id < 1 or id > 6:
            print("id must be 1 - 6")
            return None
        try:
            # Solicita lectura en el registro 0x30 + id y lee una palabra de 16 bits
            self.bus.write_byte_data(self.addr, id + 0x30, 0x0)
            time.sleep(0.003)
            pos = self.bus.read_word_data(self.addr, id + 0x30)
        except:
            print('Arm_serial_servo_read I2C error')
            return None
        if pos == 0:
            return None
        # Invierte el orden de bytes (Endianness) de 16 bits
        pos = (pos >> 8 & 0xff) | (pos << 8 & 0xff00)
        # Convierte los pulsos leídos de vuelta a grados sexagesimales
        if id == 5:
            pos = int((270 - 0) * (pos - 380) / (3700 - 380) + 0)
            if pos > 270 or pos < 0:
                return None
        else:
            pos = int((180 - 0) * (pos - 900) / (3100 - 900) + 0)
            if pos > 180 or pos < 0:
                return None
        # Restaura la orientación real para los servos invertidos (2, 3 y 4)
        if id == 2 or id == 3 or id == 4:
            pos = 180 - pos
        return pos

    # Lee el ángulo de cualquier servo serial en el bus (id: 1-250) mediante el registro 0x37
    # Retorna: ángulo en grados (0-180°) o None si falla la comunicación
    def Arm_serial_servo_read_any(self, id):
        if id < 1 or id > 250:
            print("id must be 1 - 250")
            return None
        try:
            self.bus.write_byte_data(self.addr, 0x37, id)
            time.sleep(0.003)
            pos = self.bus.read_word_data(self.addr, 0x37)
        except:
            print('Arm_serial_servo_read_any I2C error')
            return None
        pos = (pos >> 8 & 0xff) | (pos << 8 & 0xff00)
        pos = int((180 - 0) * (pos - 900) / (3100 - 900) + 0)
        return pos

    # Verifica el estado de conexión (ping) de un servo (id: 1-250) en el registro 0x38
    # Retorna: 0xda si responde correctamente, 0x00 u otro valor si hay fallo, o None tras 5 reintentos
    def Arm_ping_servo(self, id):
        data = int(id)
        if data > 0 and data <= 250:
            reg = 0x38
            self.bus.write_byte_data(self.addr, reg, data)
            time.sleep(.003)
            value = self.bus.read_byte_data(self.addr, reg)
            times = 0
            while value == 0 and times < 5:
                self.bus.write_byte_data(self.addr, reg, data)
                time.sleep(.003)
                value = self.bus.read_byte_data(self.addr, reg)
                times += 1
                if times >= 5:
                    return None
            return value
        else:
            return None

    # Activa o libera el torque de los servomotores seriales mediante el registro 0x1A
    # Parámetros: onoff (1: activa torque / bloquea eje, 0: libera torque / permite mover con la mano)
    def Arm_serial_set_torque(self, onoff):
        try:
            if onoff == 1:
                self.bus.write_byte_data(self.addr, 0x1A, 0x01)
            else:
                self.bus.write_byte_data(self.addr, 0x1A, 0x00)
        except:
            print('Arm_serial_set_torque I2C error')

    # Asigna un nuevo número identificador (ID) al servo serial conectado mediante el registro 0x18
    def Arm_serial_set_id(self, id):
        try:
            self.bus.write_byte_data(self.addr, 0x18, id & 0xff)
        except:
            print('Arm_serial_set_id I2C error')

    # --------------------------------------------------------------------------
    # 4. CONTROL DE SERVOMOTORES PWM
    # --------------------------------------------------------------------------

    # Controla servomotores PWM convencionales (id: 1-6; id=0 mueve todos en registro 0x57)
    # Parámetros: id (int), angle (0-180°)
    def Arm_PWM_servo_write(self, id, angle):
        try:
            if id == 0:
                self.bus.write_byte_data(self.addr, 0x57, angle & 0xff)
            else:
                self.bus.write_byte_data(self.addr, 0x50 + id, angle & 0xff)
        except:
            print('Arm_PWM_servo_write I2C error')

    # --------------------------------------------------------------------------
    # 5. GESTIÓN DE GRUPOS DE ACCIONES Y MODO APRENDIZAJE
    # --------------------------------------------------------------------------

    # Borra todos los grupos de acciones almacenados en la memoria de la placa (registro 0x23)
    def Arm_Clear_Action(self):
        try:
            self.bus.write_byte_data(self.addr, 0x23, 0x01)
        except:
            print('Arm_Clear_Action I2C error')

    # Graba la postura actual como un paso dentro de la secuencia en modo aprendizaje (registro 0x24)
    def Arm_Action_Study(self):
        try:
            self.bus.write_byte_data(self.addr, 0x24, 0x01)
        except:
            print('Arm_Action_Study I2C error')

    # Controla la ejecución de los grupos de acciones guardados mediante el registro 0x20
    # Parámetros: mode (0: detener, 1: ejecutar una vez, 2: ejecutar en ciclo continuo)
    def Arm_Action_Mode(self, mode):
        try:
            self.bus.write_byte_data(self.addr, 0x20, mode & 0xff)
        except:
            print('Arm_Clear_Action I2C error')

    # Consulta la cantidad total de grupos de acciones guardados en memoria (registro 0x22)
    def Arm_Read_Action_Num(self):
        try:
            self.bus.write_byte_data(self.addr, 0x22, 0x01)
            time.sleep(.001)
            num = self.bus.read_byte_data(self.addr, 0x22)
            return num
        except:
            print('Arm_Read_Action_Num I2C error')

    # --------------------------------------------------------------------------
    # 6. PERIFÉRICOS INTEGRADOS Y CONTROL DEL SISTEMA
    # --------------------------------------------------------------------------

    # Consulta la versión de hardware/firmware de la tarjeta controladora (registro 0x01)
    def Arm_get_hardversion(self):
        try:
            self.bus.write_byte_data(self.addr, 0x01, 0x01)
            time.sleep(.001)
            value = self.bus.read_byte_data(self.addr, 0x01)
        except:
            print('Arm_get_hardversion I2C error')
            return None
        version = str(0) + '.' + str(value)
        return version

    # Selecciona el perfil de color del producto (1-6) encendiendo el LED correspondiente (registro 0x04)
    def Arm_Product_Select(self, index):
        try:
            self.bus.write_byte_data(self.addr, 0x04, index & 0xff)
        except:
            print('Arm_Product_Select I2C error')

    # Establece un color personalizado en el LED RGB mediante valores R, G, B (0-255) en registro 0x02
    def Arm_RGB_set(self, red, green, blue):
        try:
            self.bus.write_i2c_block_data(self.addr, 0x02, [red & 0xff, green & 0xff, blue & 0xff])
        except:
            print('Arm_RGB_set I2C error')

    # Configura el modo de operación del botón físico K1 en la placa (registro 0x03)
    # Parámetros: mode (0: modo por defecto, 1: modo aprendizaje)
    def Arm_Button_Mode(self, mode):
        try:
            self.bus.write_byte_data(self.addr, 0x03, mode & 0xff)
        except:
            print('Arm_Button_Mode I2C error')

    # Reinicia por software la tarjeta controladora mediante el registro 0x05
    def Arm_reset(self):
        try:
            self.bus.write_byte_data(self.addr, 0x05, 0x01)
        except:
            print('Arm_reset I2C error')

    # Enciende el zumbador (buzzer) mediante el registro 0x06
    # Parámetros: delay (0xff: sonido continuo; 1-50: apagado automático tras delay * 100 ms, máx. 5 s)
    def Arm_Buzzer_On(self, delay=0xff):
        if delay != 0:
            self.bus.write_byte_data(self.addr, 0x06, delay&0xff)

    # Apaga el zumbador (buzzer) enviando 0x00 al registro 0x06
    def Arm_Buzzer_Off(self):
        self.bus.write_byte_data(self.addr, 0x06, 0x00)


