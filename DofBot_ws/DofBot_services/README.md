# Documentación de Pruebas Funcionales del Controlador DOFBOT

| Código | Description |
| ------:| ----------- |
| **Asignatura** | Temas Selectos de Mecatrónica: Formación de Desarrolladores de Robótica e Inteligencia Artificial |
| **TSM-2027-1** | Proyecto de Documentación Técnica |
| **TsmDocs-2027-1** | Sistema Robótico DOFBOT - Módulo de Validación y Pruebas |

## Contenido

- Objetivo
- Introducción
- Desarrollo
  - Test 1: Lectura de Servomotores
  - Test 2: Validación de Buzzer
  - Test 3: Manipulación de Bloques
- Análisis de Resultados
- Conclusiones
- Autor
- Referencias

---

# Objetivo

Documentar las pruebas funcionales implementadas para validar distintos componentes del robot DOFBOT, verificando la interacción entre los programas de prueba y la biblioteca principal de control `Arm_Lib.py`, encargada de la comunicación con la tarjeta controladora y los actuadores del sistema.

---

# Introducción

Las pruebas funcionales constituyen un mecanismo de validación que permite comprobar el correcto funcionamiento de los diferentes elementos del manipulador robótico DOFBOT. Estas pruebas utilizan la biblioteca `Arm_Lib.py`, la cual proporciona las funciones necesarias para establecer comunicación mediante el protocolo I²C con los servomotores y periféricos integrados en la plataforma.

Los programas analizados permiten verificar la lectura de posiciones articulares, el accionamiento del buzzer y la ejecución de secuencias de manipulación mediante la pinza robótica. Su principal finalidad es validar que los comandos implementados en la biblioteca de control produzcan el comportamiento esperado cuando son ejecutados sobre el hardware físico.

---

# Desarrollo

# Test 1: test_read_servo.py

## Descripción

Este programa tiene como finalidad leer continuamente la posición angular de los seis servomotores que conforman el manipulador DOFBOT. Para ello utiliza la función `Arm_serial_servo_read()` implementada en la biblioteca `Arm_Lib.py`.

La prueba permite verificar la correcta comunicación entre el software y los servomotores, así como la capacidad de la tarjeta controladora para transmitir información de retroalimentación al sistema.

---

## Código Fuente

```python
#!/usr/bin/env python3
#coding=utf-8

import time
from Arm_Lib import Arm_Device

Arm = Arm_Device()
time.sleep(.1)

# Read the angles of all steering gears and print them out circularly
def main():
    while True:
        for i in range(6):
            aa = Arm.Arm_serial_servo_read(i+1)
            print(aa)
            time.sleep(.01)

        time.sleep(.5)
        print(" END OF LINE! ")

try:
    main()
except KeyboardInterrupt:
    print(" Program closed! ")
    pass
```

---

## Análisis del Código

### Importación de módulos

```python
import time
from Arm_Lib import Arm_Device
```

Se importa la librería de temporización de Python y la clase `Arm_Device`, definida dentro del archivo `Arm_Lib.py`, responsable de la comunicación con el hardware del robot.

---

### Creación del objeto manipulador

```python
Arm = Arm_Device()
```

Se crea una instancia de la clase principal del controlador. Esta acción inicializa el canal de comunicación I²C utilizado por el robot.

---

### Espera inicial

```python
time.sleep(.1)
```

Introduce un pequeño retardo para asegurar que la comunicación haya sido establecida correctamente antes de comenzar la lectura de datos.

---

### Función principal

```python
def main():
```

Define la función encargada de ejecutar continuamente el proceso de lectura.

---

### Ciclo infinito de monitoreo

```python
while True:
```

Mantiene la ejecución continua del programa mientras este permanezca activo.

---

### Lectura secuencial de servomotores

```python
for i in range(6):
```

Recorre los seis servomotores que conforman el robot.

---

### Lectura de posición

```python
aa = Arm.Arm_serial_servo_read(i+1)
```

Invoca la función `Arm_serial_servo_read()` implementada en `Arm_Lib.py`.

Esta función realiza:

- Comunicación mediante I²C.
- Solicitud de posición actual.
- Conversión del dato recibido a grados.

---

### Impresión de resultados

```python
print(aa)
```

Muestra en pantalla el ángulo leído para cada servo.

---

### Manejo de interrupción

```python
except KeyboardInterrupt:
```

Permite finalizar el programa de manera segura mediante la combinación de teclas `Ctrl + C`.

---

## Resultado Esperado

Si el hardware se encuentra conectado correctamente, la terminal mostrará continuamente los ángulos actuales de los seis servomotores.

Ejemplo:

```text
90
130
45
90
180
60
END OF LINE!
```

---

# Test 2: test_buzzer.py

## Descripción

Esta prueba valida el funcionamiento del buzzer integrado en la placa controladora del DOFBOT. El programa utiliza las funciones `Arm_Buzzer_On()` y `Arm_Buzzer_Off()` definidas dentro de la biblioteca `Arm_Lib.py`.

---

## Código Fuente

```python
#!/usr/bin/env python3
#coding=utf-8

import time
from Arm_Lib import Arm_Device

Arm = Arm_Device()
time.sleep(.1)

b_time = 1
Arm.Arm_Buzzer_On(b_time)
time.sleep(1)

b_time = 3
Arm.Arm_Buzzer_On(b_time)
time.sleep(1)

Arm.Arm_Buzzer_On()
time.sleep(1)

Arm.Arm_Buzzer_Off()
time.sleep(1)

print(" Program closed! ")
del Arm
```

---

## Análisis del Código

### Inicialización

```python
Arm = Arm_Device()
```

Crea la conexión con la tarjeta controladora utilizando la biblioteca principal del sistema.

---

### Primera activación

```python
b_time = 1
Arm.Arm_Buzzer_On(b_time)
```

Activa el buzzer durante aproximadamente 100 ms.

---

### Segunda activación

```python
b_time = 3
Arm.Arm_Buzzer_On(b_time)
```

Activa el buzzer durante aproximadamente 300 ms.

---

### Activación continua

```python
Arm.Arm_Buzzer_On()
```

Emite una señal continua hasta recibir una instrucción de apagado.

---

### Desactivación

```python
Arm.Arm_Buzzer_Off()
```

Detiene completamente la emisión sonora.

---

### Liberación del objeto

```python
del Arm
```

Libera los recursos asociados a la instancia del controlador.

---

## Resultado Esperado

Si la placa controladora y el buzzer se encuentran conectados correctamente, se observará la siguiente secuencia:

1. Sonido corto.
2. Sonido medio.
3. Sonido continuo.
4. Apagado del buzzer.

---

# Test 3: test_clamp_block.py

## Descripción

Esta prueba implementa una secuencia automática de manipulación de bloques utilizando la pinza y los seis servomotores del robot DOFBOT. Su propósito es verificar la ejecución coordinada de movimientos, la operación de la pinza y la correcta comunicación con la biblioteca `Arm_Lib.py`.

---

## Código Fuente

```python
#!/usr/bin/env python3
#coding=utf-8

import time
from Arm_Lib import Arm_Device

Arm = Arm_Device()
time.sleep(.1)

# Define the function of sandwich block, enable = 1: clamp, = 0: loosen
def arm_clamp_block(enable):
    if enable == 0:
        Arm.Arm_serial_servo_write(6, 60, 400)
    else:
        Arm.Arm_serial_servo_write(6, 135, 400)
    time.sleep(.5)

# Define the function of mobile manipulator and control the motion of No. 1-5 steering gear at the same time, P = [S1, S2, S3, S4, S5]
def arm_move(p, s_time = 500):
    for i in range(5):
        id = i + 1
        if id == 5:
            time.sleep(.1)
            Arm.Arm_serial_servo_write(id, p[i], int(s_time*1.2))
        else:
            Arm.Arm_serial_servo_write(id, p[i], s_time)
        time.sleep(.01)
    time.sleep(s_time/1000)

# The manipulator moves upward
def arm_move_up():
    Arm.Arm_serial_servo_write(2, 90, 1500)
    Arm.Arm_serial_servo_write(3, 90, 1500)
    Arm.Arm_serial_servo_write(4, 90, 1500)
    time.sleep(.1)

# Define variable parameters at different locations
p_mould  = [90, 130, 0, 0, 90]
p_top    = [90, 80, 50, 50, 270]
p_Brown  = [90, 53, 33, 36, 270]
p_Yellow = [65, 22, 64, 56, 270]
p_Red    = [117, 19, 66, 56, 270]
p_Green  = [136, 66, 20, 29, 270]
p_Blue   = [44, 66, 20, 28, 270]

# Move the manipulator to a position ready for grasping
arm_clamp_block(0)
arm_move(p_mould, 1000)
time.sleep(1)

# Grab a block from the gray block and put it on the yellow block.
arm_move(p_top, 1000)
arm_move(p_Brown, 1000)
arm_clamp_block(1)
arm_move(p_top, 1000)
arm_move(p_Yellow, 1000)
arm_clamp_block(0)
arm_move(p_mould, 1000)
time.sleep(1)

# Grab a block from the gray block and put it on the red block.
arm_move(p_top, 1000)
arm_move(p_Brown, 1000)
arm_clamp_block(1)
arm_move(p_top, 1000)
arm_move(p_Red, 1000)
arm_clamp_block(0)
arm_move_up()
arm_move(p_mould, 1100)
time.sleep(1)

# Grab a block from the gray block and put it on the green block.
arm_move(p_top, 1000)
arm_move(p_Brown, 1000)
arm_clamp_block(1)
arm_move(p_top, 1000)
arm_move(p_Green, 1000)
arm_clamp_block(0)
arm_move_up()
arm_move(p_mould, 1100)
time.sleep(1)

# Grab a block from the gray block and put it on the blue block.
arm_move(p_top, 1000)
arm_move(p_Brown, 1000)
arm_clamp_block(1)
arm_move(p_top, 1000)
arm_move(p_Blue, 1000)
arm_clamp_block(0)
arm_move_up()
arm_move(p_mould, 1100)
time.sleep(1)

del Arm
```

---

## Análisis del Código

### Inicialización del controlador

```python
Arm = Arm_Device()
```

Crea la instancia principal encargada de comunicarse con el hardware del robot.

---

### Función de control de pinza

```python
def arm_clamp_block(enable):
```

Controla la apertura y cierre de la pinza.

Si:

```python
enable = 0
```

la pinza se abre.

Si:

```python
enable = 1
```

la pinza se cierra.

Internamente utiliza:

```python
Arm.Arm_serial_servo_write()
```

función implementada dentro de `Arm_Lib.py`.

---

### Función de movimiento

```python
def arm_move(p, s_time=500):
```

Permite mover simultáneamente los servomotores principales utilizando un arreglo de posiciones objetivo.

Cada posición representa una configuración específica de las articulaciones del brazo.

---

### Función de elevación

```python
def arm_move_up():
```

Posiciona el brazo en una postura segura elevando las articulaciones centrales antes de realizar un desplazamiento.

---

### Configuración de posiciones

```python
p_mould
p_top
p_Brown
p_Yellow
p_Red
p_Green
p_Blue
```

Cada arreglo almacena una configuración articular previamente definida.

Estas posiciones representan:

- Zona de espera.
- Posición superior.
- Punto de recogida.
- Destinos de clasificación.

---

### Secuencia de clasificación

El programa ejecuta de manera ordenada los siguientes pasos:

1. Abrir pinza.
2. Desplazarse al bloque origen.
3. Cerrar pinza.
4. Elevar el brazo.
5. Trasladar el bloque.
6. Liberar el objeto.
7. Regresar a posición inicial.

La secuencia es repetida para:

- Bloque amarillo.
- Bloque rojo.
- Bloque verde.
- Bloque azul.

---

### Relación con Arm_Lib.py

El funcionamiento completo del programa depende principalmente de:

```python
Arm_serial_servo_write()
```

Esta función transforma los ángulos solicitados en comandos I²C y los transmite a la tarjeta controladora para accionar físicamente los servomotores.

---

## Resultado Esperado

Si el sistema robótico se encuentra operando correctamente, el robot deberá:

1. Abrir la pinza.
2. Tomar un bloque de la posición central.
3. Transportarlo a la posición objetivo.
4. Liberar el bloque.
5. Repetir el procedimiento para los cuatro destinos.

Como resultado final se obtendrá una clasificación organizada de bloques en distintas posiciones predeterminadas.

---

# Análisis de Resultados

Las tres pruebas documentadas verifican diferentes niveles del sistema de control del manipulador robótico.

El archivo `test_read_servo.py` valida la capacidad del sistema para obtener retroalimentación de posición desde los actuadores. El archivo `test_buzzer.py` comprueba el funcionamiento de un periférico auxiliar utilizado para notificaciones acústicas. Finalmente, el archivo `test_clamp_block.py` implementa una tarea robótica completa que integra control de movimiento, manipulación de objetos y coordinación entre múltiples articulaciones.

La ejecución exitosa de estas pruebas requiere:

- Robot DOFBOT.
- Tarjeta controladora compatible.
- Bus I²C operativo.
- Biblioteca `Arm_Lib.py`.
- Dependencias `smbus`.
- Sistema Linux compatible.

Sin estos elementos, únicamente es posible realizar un análisis estático del código, aunque dicho análisis permite comprender completamente la lógica de operación implementada.

---

# Conclusiones

### De La Parra Treviño Aldo Santiago

El análisis de las pruebas permitió comprender cómo la biblioteca `Arm_Lib.py` funciona como el enlace principal entre el software y el hardware del manipulador robótico. Asimismo, se identificó la manera en que funciones de alto nivel pueden utilizarse para ejecutar acciones específicas sin necesidad de interactuar directamente con los registros de comunicación I²C.

Adicionalmente, contrastar la lectura continua de servomotores (`test_read_servo.py`) con la ejecución secuencial de movimientos (`test_clamp_block.py`) evidencia la importancia de verificar tanto la retroalimentación de los actuadores como los tiempos de espera entre comandos para evitar colisiones o saturación en el bus de comunicación.

### López González Pamela Citlali Atletl

La revisión de los programas de prueba permitió observar la importancia de las etapas de validación durante el desarrollo de sistemas robóticos. Cada prueba se encuentra enfocada en un componente particular del sistema, facilitando la detección de posibles errores antes de integrar funcionalidades más complejas.

Asimismo, documentar el comportamiento esperado del buzzer (`test_buzzer.py`) y de la pinza (`test_clamp_block.py`) muestra cómo las pruebas unitarias o de subsistema ayudan a aislar fallas físicas o de conexión antes de desplegar rutinas automatizadas de clasificación.

### Montiel García Germán

El estudio de la secuencia implementada en la prueba de manipulación de bloques permitió comprender cómo se coordinan múltiples actuadores para ejecutar una tarea automatizada. Además, se identificó la importancia de definir posiciones de referencia para garantizar movimientos repetibles y seguros.

También se observó cómo la combinación de posiciones intermedias (`p_top`), funciones de elevación (`arm_move_up`) y ajustes de tiempo en `arm_move` contribuye a mantener trayectorias más ordenadas y estables durante el traslado de bloques hacia cada destino.

### Deloya Marín Erick

La documentación realizada evidenció la utilidad de las pruebas funcionales como herramienta de verificación del comportamiento del robot. Estas pruebas permiten confirmar que la comunicación, el control de actuadores y los periféricos operan de acuerdo con lo esperado antes de utilizar el sistema en aplicaciones de mayor complejidad.

Por último, contar con scripts de validación claros y bien documentados facilita la reproducibilidad del trabajo en el repositorio y sienta una base ordenada para futuros módulos de control o integración con ROS 2 en el sistema DOFBOT.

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

Craig, J. J. (2018). *Introduction to Robotics: Mechanics and Control* (4th ed.). Pearson.

Siciliano, B., Sciavicco, L., Villani, L., & Oriolo, G. (2010). *Robotics: Modelling, Planning and Control*. Springer.

Quigley, M., Gerkey, B., & Smart, W. D. (2015). *Programming Robots with ROS: A Practical Introduction to the Robot Operating System*. O'Reilly Media.

Monk, S. (2022). *Programming Raspberry Pi: Getting Started with Python*. McGraw-Hill Education.

Barrett, S. F., & Pack, D. J. (2019). *Microcontroller Theory and Applications with the PIC18F* (3rd ed.). Wiley.
