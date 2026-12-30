# Tutoriales

Los tutoriales están organizados en tres bloques. **Git y GitHub** es común a todos. Los otros
dos son **independientes**: cada uno usa su propia versión de Ubuntu y de ROS, y no se mezclan.

| Bloque | Ubuntu | ROS | Cuándo usarlo |
|---|---|---|---|
| [**Git y GitHub**](github/01-primeros-pasos.md) | Cualquiera | — | Siempre. Es lo primero que hay que hacer |
| [**ROS 1**](ros1/index.md) | 20.04 | Noetic | Para trabajar con los **robots del grupo** (TurtleBot 2 y ADAM) o con código ROS 1 existente |
| [**ROS 2**](ros2/index.md) | 24.04 | Jazzy | Para trabajos nuevos en ROS 2. Pregunta a tu tutor/a si tu TFG va por aquí |

!!! warning "No mezcles los dos bloques"
    ROS 1 Noetic **solo funciona en Ubuntu 20.04** y ROS 2 Jazzy **solo en Ubuntu 24.04**. No
    intentes instalar uno en el Ubuntu del otro. Si necesitas los dos, lo habitual es tener
    cada uno en un ordenador (o en una partición) distinto.

## Git y GitHub

| # | Tutorial | Tiempo aprox. |
|---|---|---|
| 1 | [Primeros pasos](github/01-primeros-pasos.md) | 1 h |
| 2 | [Ramas y pull requests](github/02-ramas.md) | 45 min |
| 3 | [Buenas prácticas](github/03-buenas-practicas.md) | 15 min |

## Bloque ROS 1: Ubuntu 20.04 + Noetic

| # | Tutorial | Tiempo aprox. |
|---|---|---|
| 1 | [Instalar Ubuntu 20.04 junto a Windows](ros1/ubuntu20.md) | 1–2 h |
| 2 | [Instalar ROS Noetic](ros1/instalar-noetic.md) | 1 h |
| 3 | [ROS en varios ordenadores](ros1/red.md) | 45 min |
| 4 | [Entender tf: sistemas de coordenadas](ros1/tf.md) | 1 h |
| 5 | [Stack de navegación](ros1/navegacion.md) | 2–3 h |
| 6 | [Cámara RealSense](ros1/realsense.md) | 1–2 h |
| 7 | [Rosbags: grabar en el robot y trabajar en casa](ros1/rosbags.md) | 1 h |

## Bloque ROS 2: Ubuntu 24.04 + Jazzy

| # | Tutorial | Tiempo aprox. |
|---|---|---|
| 1 | [Instalar Ubuntu 24.04 junto a Windows](ros2/ubuntu24.md) | 1–2 h |
| 2 | [Instalar ROS 2 Jazzy](ros2/instalar-jazzy.md) | 45 min |
| 3 | [Introducción a ROS 2](ros2/introduccion.md) | 2 h |
| 4 | [ROS 2 en varios ordenadores](ros2/red.md) | 45 min |
| 5 | [Navegación con Nav2](ros2/navegacion.md) | 2–3 h |
| 6 | [Cámara RealSense](ros2/realsense.md) | 1–2 h |
