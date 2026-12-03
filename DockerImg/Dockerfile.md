# Documentación del Dockerfile para el Entorno ROS 2 Jazzy

| Código | Description |
| ------:| ----------- |
| **Asignatura** | Temas Selectos de Mecatrónica: Formación de Desarrolladores de Robótica e Inteligencia Artificial |
| **TSM-2027-1** | Proyecto de Documentación Técnica |
| **TsmDocs-2027-1** | Sistema Robótico DOFBOT - Módulo de Configuración del Entorno |

## Contenido

- Objetivo
- Introducción
- Desarrollo
- Análisis de Resultados
- Conclusiones
- Autor
- Referencias

---

# Objetivo

Documentar la configuración del entorno de desarrollo basado en Docker para ROS 2 Jazzy, describiendo los elementos que permiten preparar una plataforma estandarizada para la ejecución, desarrollo y despliegue de aplicaciones robóticas asociadas al proyecto DOFBOT.

---

# Introducción

El presente documento describe el Dockerfile utilizado para construir el entorno de trabajo del proyecto. Este archivo permite generar una imagen de Docker configurada con ROS 2 Jazzy, bibliotecas de comunicación mediante I²C y dependencias necesarias para la interacción con el robot DOFBOT.

La utilización de contenedores facilita la portabilidad, reproducibilidad y estandarización del entorno de desarrollo, asegurando que todos los integrantes del proyecto trabajen bajo la misma configuración de software. Asimismo, este mecanismo reduce problemas de compatibilidad entre sistemas operativos y simplifica el despliegue de aplicaciones robóticas basadas en ROS 2.

---

# Desarrollo

## Descripción General

El Dockerfile tiene como finalidad construir una imagen de Docker preparada para ejecutar aplicaciones de ROS 2 Jazzy sobre plataformas Linux compatibles, particularmente sistemas basados en NVIDIA Jetson. Durante su construcción se incorporan bibliotecas de Python, herramientas de comunicación I²C y el middleware Cyclone DDS, elementos indispensables para la comunicación entre nodos ROS y dispositivos de hardware.

---

## Código Fuente

```dockerfile
#-------- Etapa1 : Construccion (Builder)

# Toma como base una imagen ya existente para crear la nueva imagen
FROM dustynv/ros:jazzy-ros-base-r36.4.0-cu128-24.04

# Solucion a la migracion de llaves de ROS2
RUN curl -fsSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg

# Instalar las librerias necesarias a nivel del sistema operativo
RUN apt-get update && \
    apt-get install python3-pip python3-dev python3-smbus python3-smbus2 python3-pil i2c-tools -y && \
    apt install ros-jazzy-rmw-cyclonedds-cpp -y && \
    rm -rf /var/lib/apt/list/*

#---------- Stage 2: Runtime ------------

# Cambiamos la ejecucion al usuario ubuntu
USER ubuntu

# Directorio de trabajo del contenedor
WORKDIR /home/ubuntu

# Variables de entorno para ROS 2
ENV ROS_DOMAIN_ID=10
ENV RMW_IMPLEMENTATION=rmw_cyclonedds_cpp

# Comando por defecto al iniciar el contenedor
CMD ["bash"]
```

---

## Análisis del Código

### Selección de Imagen Base

```dockerfile
FROM dustynv/ros:jazzy-ros-base-r36.4.0-cu128-24.04
```

Esta instrucción define la imagen base sobre la cual se construirá el contenedor. La imagen incorpora ROS 2 Jazzy y está optimizada para plataformas NVIDIA Jetson. El uso de una imagen preconfigurada reduce significativamente el tiempo de instalación y configuración de dependencias.

---

### Actualización de Llave de Seguridad de ROS 2

```dockerfile
RUN curl -fsSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key -o /usr/share/keyrings/ros-archive-keyring.gpg
```

Este comando descarga la llave oficial del repositorio de ROS y la almacena dentro del sistema. Su propósito es garantizar que los paquetes descargados desde los repositorios oficiales puedan ser verificados correctamente durante futuras instalaciones.

---

### Actualización de Repositorios del Sistema

```dockerfile
apt-get update
```

Actualiza la lista de paquetes disponibles en Ubuntu para asegurar que las versiones más recientes puedan ser instaladas correctamente.

---

### Instalación de Dependencias de Python

```dockerfile
apt-get install python3-pip python3-dev
```

Instala:

- `python3-pip`: gestor de paquetes de Python.
- `python3-dev`: archivos necesarios para compilar extensiones y librerías de Python.

Estas herramientas son fundamentales para el desarrollo de aplicaciones robóticas escritas en Python.

---

### Instalación de Bibliotecas de Comunicación I²C

```dockerfile
python3-smbus
python3-smbus2
i2c-tools
```

Estas bibliotecas permiten la comunicación con dispositivos conectados mediante el protocolo I²C.

Sus principales funciones dentro del proyecto son:

- Comunicación con tarjetas controladoras.
- Lectura y escritura de registros.
- Interacción con actuadores y sensores.
- Diagnóstico de dispositivos conectados al bus.

---

### Instalación del Middleware DDS

```dockerfile
apt install ros-jazzy-rmw-cyclonedds-cpp -y
```

Instala Cyclone DDS como middleware de comunicación para ROS 2.

Su función principal es administrar el intercambio de mensajes entre nodos distribuidos, ofreciendo:

- Baja latencia.
- Comunicación eficiente.
- Descubrimiento automático de nodos.
- Compatibilidad con sistemas distribuidos.

---

### Limpieza de Archivos Temporales

```dockerfile
rm -rf /var/lib/apt/list/*
```

Elimina archivos temporales generados durante la instalación para reducir el tamaño final de la imagen Docker.

---

### Cambio de Usuario

```dockerfile
USER ubuntu
```

Establece al usuario `ubuntu` como usuario principal dentro del contenedor.

Esta práctica mejora la seguridad al evitar que las aplicaciones se ejecuten con privilegios de administrador.

---

### Directorio de Trabajo

```dockerfile
WORKDIR /home/ubuntu
```

Define el directorio desde el cual se ejecutarán los comandos dentro del contenedor.

Esto facilita la organización de archivos y proyectos desarrollados por el usuario.

---

### Configuración del Dominio ROS

```dockerfile
ENV ROS_DOMAIN_ID=10
```

Establece el identificador del dominio ROS.

Esta configuración permite:

- Separar redes de robots.
- Evitar interferencias con otros sistemas ROS presentes en la misma red.
- Controlar el alcance de la comunicación entre nodos.

---

### Selección del Middleware

```dockerfile
ENV RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
```

Indica a ROS 2 que utilice Cyclone DDS como capa de comunicación predeterminada.

---

### Comando de Inicio

```dockerfile
CMD ["bash"]
```

Especifica que al iniciar el contenedor se abra una terminal Bash, permitiendo al usuario interactuar con el sistema y ejecutar aplicaciones ROS manualmente.

---

# Análisis de Resultados

El Dockerfile analizado no corresponde a una aplicación ejecutable del robot, sino a un mecanismo de construcción del entorno de trabajo requerido por el proyecto. Por esta razón, su evaluación se realiza mediante el análisis de la configuración que incorpora y no a través de la ejecución de movimientos físicos del manipulador robótico.

La construcción exitosa de la imagen generaría un entorno completamente preparado para desarrollar y ejecutar aplicaciones basadas en ROS 2 Jazzy. Dicho entorno incluiría soporte para Python, herramientas de comunicación mediante I²C, configuración de Cyclone DDS y acceso a las librerías necesarias para interactuar con los elementos físicos del sistema.

Para validar completamente el entorno configurado se requerirían las siguientes condiciones:

- Sistema operativo Linux compatible.
- Docker instalado y configurado.
- Acceso a Internet durante la construcción de la imagen.
- Plataforma NVIDIA Jetson o equivalente.
- Robot DOFBOT y tarjeta controladora disponibles.
- Dependencias ROS 2 compatibles con la versión Jazzy.

Bajo estas condiciones, el resultado esperado sería la generación de un contenedor funcional capaz de ejecutar nodos ROS 2, establecer comunicación distribuida mediante DDS e interactuar con dispositivos externos conectados al sistema robótico.

---

# Conclusiones

### De La Parra Treviño Aldo Santiago

El análisis del Dockerfile permitió comprender cómo se construye un entorno de trabajo estandarizado para aplicaciones robóticas basadas en ROS 2. Asimismo, se identificó la importancia de definir correctamente las dependencias, variables de entorno y herramientas de comunicación necesarias para garantizar la correcta ejecución del software dentro de una plataforma controlada.

### López González Pamela Citlali Atletl

La documentación realizada permitió reconocer el papel de Docker como una herramienta que facilita la portabilidad y reproducibilidad de proyectos robóticos. La utilización de contenedores reduce problemas de compatibilidad entre equipos de trabajo y simplifica los procesos de configuración e instalación del entorno de desarrollo.

### Montiel García Germán

A través del estudio del archivo Dockerfile se comprendió la función de componentes fundamentales como Cyclone DDS, las bibliotecas de comunicación I²C y las dependencias de Python. Estos elementos conforman la base necesaria para establecer la interacción entre el software de control y los dispositivos físicos del sistema robótico.

### Deloya Marín Erick

La revisión de la configuración implementada permitió identificar las buenas prácticas empleadas en la construcción de imágenes Docker para sistemas embebidos y aplicaciones robóticas. Además, se observó cómo una adecuada planificación del entorno contribuye a mejorar la organización, mantenimiento y escalabilidad del proyecto durante su desarrollo.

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

Merkel, D. (2014). *Docker: Lightweight Linux Containers for Consistent Development and Deployment*. Linux Journal, 2014(239), 2.

Quigley, M., Gerkey, B., & Smart, W. D. (2015). *Programming Robots with ROS: A Practical Introduction to the Robot Operating System*. O'Reilly Media.

Macenski, S., Foote, T., Gerkey, B., Lalancette, C., & Woodall, W. (2022). *Robot Operating System 2: Design, Architecture, and Uses in the Wild*. Science Robotics, 7(66), eabm6074.

Burns, B., & Beda, J. (2022). *Kubernetes: Up and Running* (3rd ed.). O'Reilly Media.

Open Robotics. (2024). *ROS 2 Documentation: Jazzy Jalisco Documentation*. Open Robotics Foundation. https://docs.ros.org