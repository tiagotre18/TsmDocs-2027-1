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

## Desarrollo

### Descripción General

La biblioteca `Arm_Lib.py` está estructurada alrededor de una única clase principal denominada `Arm_Device`, la cual encapsula toda la comunicación I²C con la tarjeta controladora del manipulador mediante 23 métodos organizados en seis bloques funcionales:

1. **Inicialización (`__init__`):** Configura la dirección esclava del dispositivo (`0x15`) y abre la interfaz del bus I²C número `1` mediante `smbus.SMBus(1)`.
2. **Escritura y sincronización de servos seriales (`Arm_serial_servo_write`, `Arm_serial_servo_write_any`, `Arm_serial_servo_write6` y `Arm_serial_servo_write6_array`):** Convierten ángulos en grados (`0° a 180°` o `0° a 270°` en el servo 5) a pulsos de posición mediante interpolación lineal, invierten el sentido en las articulaciones `2, 3` y `4` (`180 - angle`), empaquetan los valores de posición y tiempo en bytes altos y bajos (`>> 8` y `& 0xFF`) y los transmiten por bloques I²C.
3. **Calibración, lectura y diagnóstico (`Arm_serial_servo_write_offset_switch`, `Arm_serial_servo_write_offset_state`, `Arm_serial_servo_read`, `Arm_serial_servo_read_any`, `Arm_ping_servo`, `Arm_serial_set_torque` y `Arm_serial_set_id`):** Permiten calibrar o restaurar el punto neutro, leer la posición actual reconstruyendo palabras de 16 bits, verificar el estado de conexión de cada motor (`0xda`), activar o liberar el torque y reasignar identificadores (ID).
4. **Control de servos PWM (`Arm_PWM_servo_write`):** Envía directamente ángulos de `0° a 180°` a canales PWM individuales (`1 a 6`) o de forma global (`id = 0`).
5. **Gestión de grupos de acciones (`Arm_Clear_Action`, `Arm_Action_Study`, `Arm_Action_Mode` y `Arm_Read_Action_Num`):** Administran la grabación de posturas en modo aprendizaje, la consulta de secuencias guardadas, su ejecución (única o cíclica) y el borrado de memoria en la tarjeta.
6. **Periféricos y control del sistema (`Arm_get_hardversion`, `Arm_Product_Select`, `Arm_RGB_set`, `Arm_Button_Mode`, `Arm_reset`, `Arm_Buzzer_On` y `Arm_Buzzer_Off`):** Gestionan el LED RGB, el botón físico `K1`, el zumbador acústico, la lectura de versión de hardware y el reinicio de la placa.

### Código Fuente

```python

#!/usr/bin/env python3
#coding: utf-8
import smbus  # Librería de Python para hablar por el protocolo I2C en Linux (NVIDIA Jetson)
import time   # Librería para hacer pausas de tiempo (milisegundos/segundos)
# Versión de la biblioteca: V0.0.4   # Versión del controlador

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
```

### Análisis del Código

#### Bloque 1: Inicialización y Configuración del Bus I²C

##### Importación de librerías y definición de la clase
```python
#!/usr/bin/env python3
#coding: utf-8
import smbus   # Librería de Python para hablar por el protocolo I2C en Linux (NVIDIA Jetson)
import time    # Librería para hacer pausas de tiempo (milisegundos/segundos)

# Creamos la clase principal. Toda la librería vive aquí adentro.
class Arm_Device(object):
```
Se importan los módulos `smbus` (encargado de la comunicación serial I²C en Linux/Jetson) y `time` (utilizado para retardos de sincronización en lecturas y escrituras). Posteriormente se define la clase principal `Arm_Device`, que encapsula todos los atributos y métodos de control del manipulador.

##### Método `__init__(self)`
```python
    def __init__(self):
        self.addr = 0x15
        self.bus = smbus.SMBus(1)
```
Es el método constructor que se ejecuta automáticamente al instanciar la clase (`Arm = Arm_Device()`):
* `self.addr = 0x15`: Define la dirección esclava hexadecimal (`0x15`) con la que la tarjeta controladora del robot se identifica dentro del bus I²C.
* `self.bus = smbus.SMBus(1)`: Abre y almacena el objeto de conexión correspondiente al bus I²C número `1`.

---

#### Bloque 2: Control de Movimiento de Servomotores Seriales

##### Método `Arm_serial_servo_write(self, id, angle, time)`
```python
    def Arm_serial_servo_write(self, id, angle, time):
        if id == 0:
            self.Arm_serial_servo_write6(angle, angle, angle, angle, angle, angle, time)
        elif id == 2 or id == 3 or id == 4:
            angle = 180 - angle
            pos = int((3100 - 900) * (angle - 0) / (180 - 0) + 900)
            value_H = (pos >> 8) & 0xFF
            value_L = pos & 0xFF
            time_H = (time >> 8) & 0xFF
            time_L = time & 0xFF
            try:
                self.bus.write_i2c_block_data(self.addr, 0x10 + id, [value_H, value_L, time_H, time_L])
            except:
                print('Arm_serial_servo_write I2C error')
        elif id == 5:
            pos = int((3700 - 380) * (angle - 0) / (270 - 0) + 380)
            value_H = (pos >> 8) & 0xFF
            value_L = pos & 0xFF
            time_H = (time >> 8) & 0xFF
            time_L = time & 0xFF
            try:
                self.bus.write_i2c_block_data(self.addr, 0x10 + id, [value_H, value_L, time_H, time_L])
            except:
                print('Arm_serial_servo_write I2C error')
        else:
            pos = int((3100 - 900) * (angle - 0) / (180 - 0) + 900)
            value_H = (pos >> 8) & 0xFF
            value_L = pos & 0xFF
            time_H = (time >> 8) & 0xFF
            time_L = time & 0xFF
            try:
                self.bus.write_i2c_block_data(self.addr, 0x10 + id, [value_H, value_L, time_H, time_L])
            except:
                print('Arm_serial_servo_write I2C error')
```
Controla el ángulo y la velocidad de un servomotor serial individual (`id` del `1` al `6`), o de todos simultáneamente si `id == 0`:
* **Inversión angular (`id` 2, 3 y 4):** Restando `180 - angle` se corrige el sentido de giro físico de estas tres articulaciones.
* **Mapeo lineal a pulsos (`pos`):** Transforma el ángulo en grados a un valor entero de posición:
  * Para los servos `1, 2, 3, 4` y `6`: mapea el rango `0°–180°` a pulsos entre `900` y `3100`.
  * Para el servo `5`: mapea un rango extendido de `0°–270°` a pulsos entre `380` y `3700`.
* **División en bytes (*Bit-shifting*):** Tanto la posición (`pos`) como el tiempo de ejecución (`time` en milisegundos) son enteros de 16 bits, por lo que se dividen en byte alto (`>> 8 & 0xFF`) y byte bajo (`& 0xFF`).
* **Transmisión I²C:** Envía un bloque de 4 bytes `[value_H, value_L, time_H, time_L]` al registro `0x10 + id` (registros `0x11` a `0x16`).

##### Método `Arm_serial_servo_write_any(self, id, angle, time)`
```python
    def Arm_serial_servo_write_any(self, id, angle, time):
        if id != 0:
            pos = int((3100 - 900) * (angle - 0) / (180 - 0) + 900)
            value_H = (pos >> 8) & 0xFF
            value_L = pos & 0xFF
            time_H = (time >> 8) & 0xFF
            time_L = time & 0xFF
            try:
                self.bus.write_i2c_block_data(self.addr, 0x19, [id & 0xff, value_H, value_L, time_H, time_L])
            except:
                print('Arm_serial_servo_write_any I2C error')
        elif id == 0:
            pos = int((3100 - 900) * (angle - 0) / (180 - 0) + 900)
            value_H = (pos >> 8) & 0xFF
            value_L = pos & 0xFF
            time_H = (time >> 8) & 0xFF
            time_L = time & 0xFF
            try:
                self.bus.write_i2c_block_data(self.addr, 0x17, [value_H, value_L, time_H, time_L])
            except:
                print('Arm_serial_servo_write_any I2C error')
```
Permite enviar comandos de movimiento a cualquier servomotor serial conectado en el bus con identificador entre `1` y `250`, bajo un mapeo fijo de `0°–180°` a `900–3100` pulsos (sin aplicar inversión angular):
* Si `id != 0`: envía 5 bytes `[id, value_H, value_L, time_H, time_L]` al registro `0x19`.
* Si `id == 0`: realiza una transmisión global (*broadcast*) enviando los 4 bytes de posición y tiempo al registro `0x17`.

##### Métodos `Arm_serial_servo_write6_array(self, joints, time)` y `Arm_serial_servo_write6(self, s1, s2, s3, s4, s5, s6, time)`
```python
    def Arm_serial_servo_write6_array(self, joints, time):
        s1, s2, s3, s4, s5, s6 = joints[0], joints[1], joints[2], joints[3], joints[4], joints[5]
        if s1 > 180 or s2 > 180 or s3 > 180 or s4 > 180 or s5 > 270 or s6 > 180:
            print("The parameter input range is not within 0-180!")
            return
        try:
            # ... (conversión de s1 a s6 en 12 bytes y time en 2 bytes) ...
            data = [value1_H, value1_L, value2_H, value2_L, value3_H, value3_L,
                    value4_H, value4_L, value5_H, value5_L, value6_H, value6_L]
            timeArr = [time_H, time_L]
            s_id = 0x1d
            self.bus.write_i2c_block_data(self.addr, 0x1e, timeArr)
            self.bus.write_i2c_block_data(self.addr, s_id, data)
        except:
            print('Arm_serial_servo_write6 I2C error')
```
Ambos métodos ejecutan exactamente la misma lógica para mover las **6 articulaciones de forma sincronizada** en un mismo intervalo de tiempo (`time`), diferenciándose únicamente en la forma de recibir los ángulos (`Arm_serial_servo_write6_array` recibe una lista `joints` de 6 elementos, mientras que `Arm_serial_servo_write6` recibe 6 argumentos separados `s1` a `s6`):
* **Validación de límites:** Verifica que `s1, s2, s3, s4` y `s6` no superen `180°` y que `s5` no supere `270°`; de lo contrario, aborta la operación.
* **Procesamiento y empaquetado:** Invierte los ángulos de `s2, s3, s4`, convierte los 6 ángulos a sus respectivos pulsos de 16 bits y los agrupa en una lista `data` de **12 bytes** (2 bytes por servo).
* **Escritura en dos pasos:** Primero escribe los 2 bytes del tiempo (`timeArr`) en el registro `0x1e` y enseguida envía los 12 bytes de posición (`data`) al registro `0x1d` para disparar el movimiento coordinado.

---

#### Bloque 3: Calibración, Lectura, Diagnóstico y Configuración de Servomotores

##### Método `Arm_serial_servo_write_offset_switch(self, id)`
```python
    def Arm_serial_servo_write_offset_switch(self, id):
        try:
            if id > 0 and id < 7:
                self.bus.write_byte_data(self.addr, 0x1c, id)
            elif id == 0:
                self.bus.write_byte_data(self.addr, 0x1c, 0x00)
                time.sleep(.5)
        except:
            print('Arm_serial_servo_write_offset_switch I2C error')
```
Permite calibrar electrónicamente la posición neutra (*offset* o punto medio) de los servomotores seriales escribiendo en el registro `0x1c`:
* Si `id` está entre `1` y `6`: fija la posición física actual de ese servomotor como su nuevo punto neutro.
* Si `id == 0`: envía `0x00` al registro `0x1c` y aplica una pausa de `0.5 s` (`time.sleep(.5)`) para restaurar los ajustes de fábrica de todos los servomotores.

##### Método `Arm_serial_servo_write_offset_state(self)`
```python
    def Arm_serial_servo_write_offset_state(self):
        try:
            self.bus.write_byte_data(self.addr, 0x1b, 0x01)
            time.sleep(.001)
            state = self.bus.read_byte_data(self.addr, 0x1b)
            return state
        except:
            print('Arm_serial_servo_write_offset_state I2C error')
        return None
```
Consulta el resultado de la última calibración de punto neutro mediante el registro `0x1b`. Escribe `0x01` como solicitud, espera `1 ms` y lee un byte de estado:
* `0`: No se encontró el ID del servomotor correspondiente.
* `1`: Calibración completada con éxito.
* `2`: Fallo por encontrarse el ángulo fuera del rango permitido.
* `None`: Error de comunicación en el bus I²C.

##### Método `Arm_serial_servo_read(self, id)`
```python
    def Arm_serial_servo_read(self, id):
        if id < 1 or id > 6:
            print("id must be 1 - 6")
            return None
        try:
            self.bus.write_byte_data(self.addr, id + 0x30, 0x0)
            time.sleep(0.003)
            pos = self.bus.read_word_data(self.addr, id + 0x30)
        except:
            print('Arm_serial_servo_read I2C error')
            return None
        if pos == 0:
            return None
        pos = (pos >> 8 & 0xff) | (pos << 8 & 0xff00)
        if id == 5:
            pos = int((270 - 0) * (pos - 380) / (3700 - 380) + 0)
            if pos > 270 or pos < 0:
                return None
        else:
            pos = int((180 - 0) * (pos - 900) / (3100 - 900) + 0)
            if pos > 180 or pos < 0:
                return None
        if id == 2 or id == 3 or id == 4:
            pos = 180 - pos
        return pos
```
Obtiene la posición angular actual de cualquiera de las 6 articulaciones (`id` del `1` al `6`) realizando el proceso inverso al método de escritura:
1. **Solicitud y lectura de 16 bits:** Escribe `0x0` en el registro `id + 0x30` (registros `0x31` a `0x36`), espera `3 ms` y lee una palabra de 2 bytes con `read_word_data`.
2. **Intercambio de bytes (*Byte-swapping*):** Mediante `(pos >> 8 & 0xff) | (pos << 8 & 0xff00)` invierte el orden *little-endian* recibido de `smbus` para reconstruir el valor entero real de pulsos.
3. **Conversión inversa de pulsos a grados:** Mapea el rango `380–3700` a `0°–270°` si `id == 5`, o el rango `900–3100` a `0°–180°` para los demás motores, descartando valores fuera de rango (`return None`).
4. **Compensación de sentido:** Si el motor es `2, 3` o `4`, aplica `180 - pos` para devolver el ángulo real del modelo cinemático.

##### Método `Arm_serial_servo_read_any(self, id)`
```python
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
```
Lee el ángulo actual (`0°–180°`) de cualquier servomotor serial conectado en el bus con identificador entre `1` y `250`, utilizando el registro `0x37`. Reordena los 16 bits recibidos y realiza la conversión lineal desde el rango estándar `900–3100` sin aplicar inversión angular.

##### Método `Arm_ping_servo(self, id)`
```python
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
```
Ejecuta una prueba de diagnóstico (*ping*) sobre un servomotor específico (`id` del `1` al `250`) a través del registro `0x38` para verificar su estado en el bus:
* Si la respuesta inicial es `0`, reintenta la consulta automáticamente hasta **5 veces** con intervalos de `3 ms`.
* **Valores de retorno:** `0xda` indica comunicación normal y operativa; otro código distinto de cero reporta un error interno del servo; `None` indica que el servo no respondió tras los 5 intentos o que el `id` es inválido.

##### Método `Arm_serial_set_torque(self, onoff)`
```python
    def Arm_serial_set_torque(self, onoff):
        try:
            if onoff == 1:
                self.bus.write_byte_data(self.addr, 0x1A, 0x01)
            else:
                self.bus.write_byte_data(self.addr, 0x1A, 0x00)
        except:
            print('Arm_serial_set_torque I2C error')
```
Habilita o deshabilita la retención mecánica (torque) de los servomotores seriales escribiendo en el registro `0x1A`:
* `onoff == 1` (`0x01`): Activa el torque, bloqueando las articulaciones en su posición actual.
* `onoff != 1` (`0x00`): Libera el torque, permitiendo mover manualmente las articulaciones del brazo sin dañar los engranajes (indispensable para el modo aprendizaje).

##### Método `Arm_serial_set_id(self, id)`
```python
    def Arm_serial_set_id(self, id):
        try:
            self.bus.write_byte_data(self.addr, 0x18, id & 0xff)
        except:
            print('Arm_serial_set_id I2C error')
```
Asigna un nuevo número identificador (`id`) al servomotor serial conectado en ese momento, escribiendo el byte `id & 0xff` en el registro `0x18`.

--- 
#### Bloque 4: Control de Servomotores PWM

##### Método `Arm_PWM_servo_write(self, id, angle)`
```python
    def Arm_PWM_servo_write(self, id, angle):
        try:
            if id == 0:
                self.bus.write_byte_data(self.addr, 0x57, angle & 0xff)
            else:
                self.bus.write_byte_data(self.addr, 0x50 + id, angle & 0xff)
        except:
            print('Arm_PWM_servo_write I2C error')
```
Controla servomotores convencionales gobernados por modulación de ancho de pulso (PWM) conectados a los puertos auxiliares de la tarjeta controladora, enviando directamente el valor angular en grados (`0°–180°`) mediante un único byte (`angle & 0xff`):
* **Control global (`id == 0`):** Escribe el ángulo en el registro `0x57` para mover todos los canales PWM de forma simultánea.
* **Control individual (`id` del `1` al `6`):** Escribe el ángulo en el registro `0x50 + id` (registros `0x51` a `0x56`) correspondiente al puerto seleccionado, delegando la generación del pulso PWM al microcontrolador de la placa.

---

#### Bloque 5: Gestión de Grupos de Acciones y Modo Aprendizaje

##### Método `Arm_Clear_Action(self)`
```python
    def Arm_Clear_Action(self):
        try:
            self.bus.write_byte_data(self.addr, 0x23, 0x01)
        except:
            print('Arm_Clear_Action I2C error')
```
Elimina todos los grupos de acciones (secuencias de movimientos previamente grabadas) almacenados en la memoria interna de la tarjeta controladora, enviando el comando `0x01` al registro `0x23`.

##### Método `Arm_Action_Study(self)`
```python
    def Arm_Action_Study(self):
        try:
            self.bus.write_byte_data(self.addr, 0x24, 0x01)
        except:
            print('Arm_Action_Study I2C error')
```
Registra la postura física actual de las articulaciones como un nuevo paso dentro de una secuencia de movimiento cuando el sistema se encuentra en modo aprendizaje, escribiendo `0x01` en el registro `0x24`.

##### Método `Arm_Action_Mode(self, mode)`
```python
    def Arm_Action_Mode(self, mode):
        try:
            self.bus.write_byte_data(self.addr, 0x20, mode & 0xff)
        except:
            print('Arm_Clear_Action I2C error')
```
Controla el estado de reproducción de los grupos de acciones almacenados en la tarjeta mediante el registro `0x20`:
* `mode = 0`: Detiene la ejecución en curso.
* `mode = 1`: Ejecuta la secuencia grabada una sola vez.
* `mode = 2`: Ejecuta la secuencia grabada en ciclo continuo (*bucle*).

*(Nota técnica: En el bloque `except` de este método, el código original imprime el mensaje `'Arm_Clear_Action I2C error'` en caso de falla en el bus).*

##### Método `Arm_Read_Action_Num(self)`
```python
    def Arm_Read_Action_Num(self):
        try:
            self.bus.write_byte_data(self.addr, 0x22, 0x01)
            time.sleep(.001)
            num = self.bus.read_byte_data(self.addr, 0x22)
            return num
        except:
            print('Arm_Read_Action_Num I2C error')
```
Consulta la cantidad total de grupos de acciones que se encuentran guardados en la memoria de la placa. Envía `0x01` al registro `0x22`, aplica una pausa de `1 ms` (`time.sleep(.001)`) para permitir que el microcontrolador prepare el dato y lee el byte de respuesta (`num`) desde el mismo registro.

---

#### Bloque 6: Periféricos Integrados y Control del Sistema

##### Método `Arm_get_hardversion(self)`
```python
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
```
Consulta la versión de hardware/firmware de la tarjeta controladora mediante el registro `0x01`. Envía `0x01` como solicitud, espera `1 ms`, lee el byte numérico (`value`) y lo formatea como cadena de texto anteponiendo `"0."` (por ejemplo, `"0.4"`). En caso de error en la comunicación I²C, devuelve `None`.

##### Método `Arm_Product_Select(self, index)`
```python
    def Arm_Product_Select(self, index):
        try:
            self.bus.write_byte_data(self.addr, 0x04, index & 0xff)
        except:
            print('Arm_Product_Select I2C error')
```
Selecciona un perfil o color predefinido del producto (`index` del `1` al `6`) escribiendo el byte `index & 0xff` en el registro `0x04`, lo que enciende el indicador LED RGB integrado en el color correspondiente al perfil elegido.

##### Método `Arm_RGB_set(self, red, green, blue)`
```python
    def Arm_RGB_set(self, red, green, blue):
        try:
            self.bus.write_i2c_block_data(self.addr, 0x02, [red & 0xff, green & 0xff, blue & 0xff])
        except:
            print('Arm_RGB_set I2C error')
```
Permite configurar un color personalizado en el LED RGB de la tarjeta controladora enviando un bloque de 3 bytes `[red, green, blue]` (cada componente en rango `0–255` asegurado mediante `& 0xff`) al registro `0x02`.

##### Método `Arm_Button_Mode(self, mode)`
```python
    def Arm_Button_Mode(self, mode):
        try:
            self.bus.write_byte_data(self.addr, 0x03, mode & 0xff)
        except:
            print('Arm_Button_Mode I2C error')
```
Configura el comportamiento del botón físico `K1` ubicado en la tarjeta controladora escribiendo en el registro `0x03`:
* `mode = 0`: Modo de operación por defecto.
* `mode = 1`: Modo de aprendizaje (habilita el botón físico para grabar posturas del brazo).

##### Método `Arm_reset(self)`
```python
    def Arm_reset(self):
        try:
            self.bus.write_byte_data(self.addr, 0x05, 0x01)
        except:
            print('Arm_reset I2C error')
```
Ejecuta un reinicio por software de la tarjeta controladora enviando el valor `0x01` al registro `0x05`.

##### Métodos `Arm_Buzzer_On(self, delay=0xff)` y `Arm_Buzzer_Off(self)`
```python
    def Arm_Buzzer_On(self, delay=0xff):
        if delay != 0:
            self.bus.write_byte_data(self.addr, 0x06, delay&0xff)

    def Arm_Buzzer_Off(self):
        self.bus.write_byte_data(self.addr, 0x06, 0x00)
```
Controlan la activación y desactivación del zumbador acústico (*buzzer*) integrado en la placa mediante el registro `0x06`:
* `Arm_Buzzer_On(delay)`: Si `delay` es distinto de `0`, envía el valor al registro `0x06`. Por defecto (`delay = 0xff`), mantiene el sonido activo de forma continua; si recibe un entero entre `1` y `50`, el zumbador se apaga automáticamente tras `delay * 100` milisegundos (hasta un máximo de `5` segundos).
* `Arm_Buzzer_Off()`: Envía `0x00` al registro `0x06` para silenciar el zumbador inmediatamente.

---

## Resultados

Como resultado de la inspección y documentación integral del archivo `Arm_Lib.py` (versión `V0.0.4`), se determinó la estructura completa de la interfaz de programación (`Arm_Device`) y el mapa de memoria I²C utilizado para controlar el manipulador robótico DOFBOT desde la plataforma NVIDIA Jetson:

1. **Interfaz de Control Orientada a Objetos:** Se identificó una clase única (`Arm_Device`) compuesta por **23 métodos** (`__init__` y 22 métodos operativos) que abstraen el protocolo serial I²C en el bus `1` hacia la dirección esclava `0x15`.
2. **Cobertura Funcional Completa:** La biblioteca cubre seis áreas operativas del robot: inicialización de bus, actuación individual y sincronizada de 6 servomotores seriales, calibración de punto neutro y lectura de retroalimentación, control de hasta 6 canales PWM, grabación/ejecución de grupos de acciones y manejo de periféricos integrados (LED RGB, botón `K1` y zumbador).
3. **Mapa de Registros I²C Obtenido:** Se extrajo la distribución exacta de los registros hexadecimales empleados por el firmware de la tarjeta controladora:

| Rango de Registros | Subsistema | Tipo de Operación | Métodos Asociados |
| :--- | :--- | :--- | :--- |
| `0x01` – `0x06` | Sistema y Periféricos | Lectura / Escritura | `Arm_get_hardversion`, `Arm_RGB_set`, `Arm_Button_Mode`, `Arm_Product_Select`, `Arm_reset`, `Arm_Buzzer_On`, `Arm_Buzzer_Off` |
| `0x11` – `0x16` | Servos Seriales (1 al 6) | Escritura de bloque (4 bytes) | `Arm_serial_servo_write` |
| `0x17` – `0x1C` | Configuración y Broadcast | Escritura de byte / bloque | `Arm_serial_servo_write_any`, `Arm_serial_set_id`, `Arm_serial_set_torque`, `Arm_serial_servo_write_offset_state`, `Arm_serial_servo_write_offset_switch` |
| `0x1D` – `0x1E` | Movimiento Sincronizado | Escritura de bloque (12 + 2 bytes) | `Arm_serial_servo_write6`, `Arm_serial_servo_write6_array` |
| `0x20` – `0x24` | Grupos de Acciones | Lectura / Escritura | `Arm_Action_Mode`, `Arm_Read_Action_Num`, `Arm_Clear_Action`, `Arm_Action_Study` |
| `0x31` – `0x38` | Retroalimentación y Ping | Lectura de palabra / byte | `Arm_serial_servo_read`, `Arm_serial_servo_read_any`, `Arm_ping_servo` |
| `0x51` – `0x57` | Servos PWM | Escritura de byte (1 byte) | `Arm_PWM_servo_write` |

---

## Análisis de Resultados

Al analizar los mecanismos internos mediante los cuales `Arm_Lib.py` implementa las funciones anteriores, destacan tres aspectos críticos de diseño para el control robótico:

### 1. Modelado Matemático y Compensación Cinemática
La biblioteca resuelve las diferencias mecánicas entre articulaciones mediante transformaciones lineales previas a la transmisión por I²C:
* **Articulaciones estándar (`ID` 1, 2, 3, 4 y 6):** Operan en un rango de $0^\circ \le \theta \le 180^\circ$, mapeado linealmente al intervalo de pulsos $[900, 3100]$:
  $$\text{pos} = \text{int}\left(\frac{3100 - 900}{180} \cdot \theta + 900\right)$$
* **Articulación de muñeca (`ID` 5):** Cuenta con un rango extendido de $0^\circ \le \theta \le 270^\circ$, mapeado al intervalo $[380, 3700]$:
  $$\text{pos} = \text{int}\left(\frac{3700 - 380}{270} \cdot \theta + 380\right)$$
* **Inversión de sentido físico:** En los servomotores `2, 3` y `4`, el código aplica una reflexión angular ($\theta' = 180^\circ - \theta$) tanto al enviar comandos como al leer posiciones, compensando su orientación de montaje físico en el manipulador.

### 2. Empaquetado de Datos y Orden de Bytes (*Endianness*)
* **Escritura (*Big-Endian*):** Los enteros de 16 bits correspondientes a posición (`pos`) y tiempo (`time`) se fragmentan mediante desplazamiento de bits (`>> 8`) y máscaras (`& 0xFF`), enviando primero el byte más significativo (`_H`) y después el menos significativo (`_L`).
* **Lectura (*Little-Endian* a *Big-Endian*):** Dado que `smbus.read_word_data()` lee palabras de 16 bits en formato *little-endian*, los métodos de lectura aplican la operación `(pos >> 8 & 0xff) | (pos << 8 & 0xff00)` para permutar ambos bytes y reconstruir correctamente el valor numérico del pulso.

### 3. Sincronización Temporizada y Tolerancia a Fallos
* **Retardos de estabilización:** Todas las rutinas de lectura incluyen pausas deterministas (`time.sleep` de `1 ms` a `3 ms`) entre la escritura del registro de consulta y la lectura de respuesta, respetando el ciclo de procesamiento del microcontrolador esclavo.
* **Manejo de excepciones y reintentos:** Los métodos encapsulan las transacciones `smbus` dentro de bloques `try-except` para evitar caídas críticas del sistema ante errores transitorios en el bus I²C, complementándose con un bucle de hasta 5 reintentos en `Arm_ping_servo` y validación de rangos angulares en `Arm_serial_servo_write6`.

---
## Conclusiones

### De La Parra Treviño Aldo Santiago

El análisis de la biblioteca `Arm_Lib.py` permitió comprender cómo este archivo funciona como el puente principal entre los programas en Python de la NVIDIA Jetson y los componentes físicos del brazo robótico. Gracias a la clase `Arm_Device`, es posible enviar órdenes de movimiento y leer información de los motores mediante funciones sencillas, sin tener que programar manualmente la comunicación por el bus I²C.

### López González Pamela Citlali Atletl

La revisión de las funciones de movimiento demostró cómo el código traduce los ángulos en grados que entiende el usuario a las señales numéricas que necesitan los servomotores para moverse. Asimismo, se identificó la importancia de ajustar automáticamente los rangos de giro y corregir el sentido de los motores que están montados de forma invertida para lograr movimientos precisos y coordinados.
### Montiel García Germán

El estudio de las funciones complementarias del código evidenció que controlar un brazo robótico requiere más que solo mover sus articulaciones. Herramientas como la calibración del punto neutro, la liberación de fuerza en los motores para mover el brazo con la mano, la verificación de conexión y la grabación de secuencias son clave para el mantenimiento y la enseñanza práctica del robot.

### Deloya Marín Erick

La documentación realizada permitió entender la estructura completa del controlador y cómo sus distintas funciones trabajan en conjunto de manera ordenada y segura ante fallos de comunicación. Contar con esta guía clara facilita el uso correcto de `Arm_Lib.py` como base para desarrollar proyectos más avanzados de control y automatización con el robot DOFBOT.

### Conclusión General

El análisis de la biblioteca `Arm_Lib.py` confirma que este módulo funciona como el enlace principal entre los programas en Python de la NVIDIA Jetson y la tarjeta controladora del brazo robótico DOFBOT. Al agrupar la comunicación I²C dentro de la clase `Arm_Device`, la librería evita que el programador tenga que manejar directamente registros de memoria o conversiones de datos, permitiéndole controlar el robot mediante funciones sencillas.

Asimismo, el código resuelve las diferencias físicas de las articulaciones al convertir automáticamente los ángulos en grados hacia las señales numéricas que requieren los motores (`0°–180°` para los servos estándar y `0°–270°` para la muñeca), además de invertir el sentido de giro en los motores que están montados en dirección opuesta. De igual forma, sus herramientas para revisar la conexión, calibrar el punto neutro, liberar la fuerza de los motores y grabar secuencias de movimiento ofrecen un entorno práctico tanto para programar tareas automáticas como para operar y dar mantenimiento al robot.

Finalmente, la organización clara de sus funciones y la protección contra errores de comunicación (`try-except`) aseguran que `Arm_Lib.py` sea una base confiable y fácil de usar para desarrollar futuros proyectos de automatización, movimiento y control con el manipulador DOFBOT.


## Autor

| Iniciales | Integrante |
|-----------:|-----------|
| **DSPT** | De La Parra Treviño Aldo Santiago |
| **LGPCA** | López González Pamela Citlali Atletl |
| **MGG** | Montiel García Germán |
| **DME** | Deloya Marín Erick |

---

## Referencias


[1] Yahboom Technology, *DOFBOT AI Vision Robotic Arm with ROS Python Programming: Hardware Control Library (`Arm_Lib.py` v0.0.4)*, Shenzhen, China: Yahboom, 2020. [En línea]. Disponible en: http://yahboom.net

[2] NXP Semiconductors, *UM10204: I²C-bus specification and user manual*, Rev. 7.0, Eindhoven, Países Bajos: NXP, Oct. 2021. [En línea]. Disponible en: https://nxp.com

[3] Python Software Foundation, *Python 3 Standard Library: `time` — Time access and conversions*, Beaverton, OR, EE. UU., 2024. [En línea]. Disponible en: https://python.org

[4] Linux Kernel Organization, *Linux I²C and SMBus Subsystem Documentation (`smbus` Python bindings)*, San Francisco, CA, EE. UU., 2024. [En línea]. Disponible en: https://kernel.org

[5] Google, *Gemini (modelo de lenguaje de inteligencia artificial)*, Mountain View, CA, EE. UU., 2026. [En línea]. Disponible en: https://google.com — Utilizado como herramienta de apoyo técnico para el análisis estructural del código fuente `Arm_Lib.py` y la redacción y estructuración de la documentación en formato Markdown.
