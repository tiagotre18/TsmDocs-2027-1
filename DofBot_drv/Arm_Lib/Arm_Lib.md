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

## Introducción

En el desarrollo de sistemas robóticos articulados, la integración entre el procesamiento de alto nivel y el accionamiento físico de los actuadores requiere una capa de abstracción de hardware (*driver*) eficiente, determinista y robusta. Dentro de la arquitectura de software del manipulador robótico **DOFBOT** (un brazo robótico de 6 grados de libertad), la biblioteca `Arm_Lib.py` desempeña el papel fundamental de controlador principal de bajo nivel.

A nivel de comunicación, el código implementa el protocolo serial **I²C** utilizando la biblioteca estándar `smbus` de Python desde una placa **NVIDIA Jetson**. En el constructor de la clase (`__init__`), se inicializa la conexión sobre el bus `1` (`smbus.SMBus(1)`) apuntando a la dirección de dispositivo `0x15` (`self.addr = 0x15`). Toda la interacción con el hardware se realiza mediante operaciones de lectura y escritura de bytes y bloques de datos (`write_byte_data`, `write_i2c_block_data`, `read_byte_data` y `read_word_data`), encapsulando el manejo de registros hexadecimales y operaciones a nivel de bits (*bit-shifting* y máscaras `0xFF`) para que los programas externos puedan operar mediante llamadas a métodos simples.

Respecto al control de movimiento, el código gestiona dos tipos de actuadores:
1. **Servomotores de bus serial (ID 1 al 6):** El archivo incluye métodos para controlar servos de forma individual (`Arm_serial_servo_write`) o simultánea (`Arm_serial_servo_write6` y `Arm_serial_servo_write6_array`). Internamente, el código recibe ángulos en grados y los convierte mediante interpolación lineal a valores numéricos de posición antes de enviarlos por I²C: para los servos con ID `1, 2, 3, 4` y `6` mapea un rango de `0° a 180°` a valores entre `900 y 3100`, mientras que para el servo con ID `5` mapea un rango de `0° a 270°` a valores entre `380 y 3700`. Además, para los servos `2, 3` y `4`, el código invierte el ángulo ingresado mediante la operación `180 - angle`.
2. **Servomotores PWM:** Mediante los métodos `Arm_pwm_servo_write` y `Arm_pwm_servo_write_all`, el módulo permite enviar ángulos directos (`0° a 180°`) a canales PWM específicos (`1 a 6`) sin realizar la conversión a pulsos de los servos seriales.

Adicionalmente, la biblioteca proporciona herramientas esenciales para la operación integral y el diagnóstico del manipulador, entre las que destacan:
* **Retroalimentación y monitoreo:** Lectura en tiempo real de los ángulos actuales de cada servomotor y verificación de estado de conexión (*ping*) en el bus.
* **Calibración y mantenimiento:** Ajuste electrónico del punto neutro (*offset*), activación o liberación del torque articular para manipulación manual y reasignación de identificadores (ID).
* **Control auxiliar y grabación:** Manejo de servomotores convencionales por modulación de ancho de pulso (PWM), grabación y reproducción autónoma de secuencias de movimiento (*Action Groups*) mediante el modo de aprendizaje físico, así como el control de indicadores luminosos RGB y alertas acústicas mediante el zumbador (*buzzer*) integrado.




