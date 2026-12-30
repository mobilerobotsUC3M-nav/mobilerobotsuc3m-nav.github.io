# Repositorios del grupo

Todo el código del grupo está en la organización de GitHub
[**`mobilerobotsUC3M-nav`**](https://github.com/mobilerobotsUC3M-nav).

| Repositorio | Qué es |
|---|---|
| [`plantilla-tfg`](https://github.com/mobilerobotsUC3M-nav/plantilla-tfg) | Plantilla de la que se crea el repositorio de cada TFG |
| [`ejemplos-ros1`](https://github.com/mobilerobotsUC3M-nav/ejemplos-ros1) | Paquetes de ejemplo para ROS 1: cámara, esqueletos, objetos 3D, navegación, rosbags |
| [`mobilerobotsuc3m-nav.github.io`](https://github.com/mobilerobotsUC3M-nav/mobilerobotsuc3m-nav.github.io) | Esta web |
| `tfg-AAAA-apellido-tema` | Un repositorio por cada TFG |

## `plantilla-tfg`: tu repositorio de TFG

Tu tutor/a crea tu repositorio a partir de esta plantilla, así que ya lo tendrás con esta
estructura:

```text
tfg-2026-apellido-tema/
├── README.md          ← rellénalo: título, instalación, uso, datos, resultados
├── requirements.txt   ← librerías de Python que uses
├── .gitignore         ← ya preparado para ROS 1, ROS 2, Python y datos pesados
├── python/
│   ├── src/           ← código Python reutilizable
│   └── notebooks/     ← pruebas y análisis
├── catkin_ws/
│   └── src/           ← paquetes de ROS 1 (en ROS 2, renombra la carpeta a ros2_ws)
├── data/              ← solo datos pequeños y enlaces a los grandes
└── docs/
    └── figuras/       ← figuras para la memoria
```

Cada carpeta tiene un pequeño `README.md` que explica qué va dentro. Puedes borrarlos cuando
pongas tus archivos.

Lo primero que tienes que hacer al recibir tu repositorio:

- [ ] Clonarlo ([Git: primeros pasos](tutoriales/github/01-primeros-pasos.md#4-clonar-tu-repositorio)).
- [ ] Rellenar el `README.md` principal con el título, tu nombre y el de tu tutor/a.
- [ ] Si trabajas en ROS 2, renombrar `catkin_ws` a `ros2_ws`.
- [ ] Hacer el primer commit y push.

!!! info "Para tutores: crear el repositorio de un alumno"
    En [`plantilla-tfg`](https://github.com/mobilerobotsUC3M-nav/plantilla-tfg), pulsa
    **Use this template → Create a new repository**. Como propietario elige
    `mobilerobotsUC3M-nav`, ponle el nombre `tfg-AAAA-apellido-tema` y créalo. Después, en
    **Settings → Collaborators and teams**, da al alumno permiso **Write**.

## `ejemplos-ros1`: ejemplos listos para usar

Paquetes de ROS 1 para probar y copiar a tu repositorio. Todos los de cámara funcionan con la
RealSense y con la ZED 2i.

| Ejemplo | Qué hace | Tutorial relacionado |
|---|---|---|
| `ej1_camara` | Mide distancias con un clic, pasa píxeles a 3D y guarda imágenes | [Cámara RealSense](tutoriales/ros1/realsense.md) |
| `ej2_esqueleto_mediapipe` | Esqueleto 3D de una persona con MediaPipe | |
| `ej3_esqueletos_yolo` | Esqueletos 3D de varias personas con YOLO, cada una con su identificador | |
| `ej4_objetos_3d` | Objetos con YOLO, con su posición y tamaño en el mapa | [Entender tf](tutoriales/ros1/tf.md) |
| `ej5_ir_a_puntos` | Manda el robot a puntos del mapa con nombre | [Stack de navegación](tutoriales/ros1/navegacion.md) |
| `ej6_seguir_persona` | El robot sigue a una persona | [TurtleBot 2](robots/turtlebot2.md) |
| `ej7_rosbags` | Grabar en los robots y sacar los datos a CSV e imágenes | [Rosbags](tutoriales/ros1/rosbags.md) |

Las instrucciones de instalación (entorno de Python, PyTorch para CPU, modelos) están en el
[README del repositorio](https://github.com/mobilerobotsUC3M-nav/ejemplos-ros1#readme).

!!! tip "Pruébalos en un espacio de trabajo aparte"
    Clona `ejemplos-ros1` en `~/ejemplos_ws/src`, no dentro de tu repositorio de TFG: así no
    queda un repositorio metido dentro de otro. Cuando un ejemplo te sirva, **copia** el paquete
    (y `ejemplos_comun`) a tu `catkin_ws/src`.
