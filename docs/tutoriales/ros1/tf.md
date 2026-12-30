# Entender tf: sistemas de coordenadas

<span class="bloque bloque-ros1">ROS 1 · Ubuntu 20.04 + Noetic</span>

Un robot tiene muchos **sistemas de coordenadas**: el del mapa, el del propio robot, el del
láser, el de la cámara... Un mismo punto tiene coordenadas distintas en cada uno. **tf** es la
parte de ROS que sabe cómo se relacionan todos ellos en cada instante y convierte coordenadas
de uno a otro.

Al terminar este tutorial sabrás qué sistemas de coordenadas tiene un robot móvil, quién los
publica, cómo ver el árbol de transformadas, cómo añadir un sensor nuevo y cómo usar tf desde
Python.

!!! note "Requisitos"
    [ROS Noetic instalado](instalar-noetic.md). Conviene haber visto la parte de transformadas
    del [stack de navegación](navegacion.md#las-transformadas-tf), aunque aquí se explica desde cero.

## 1. ¿Por qué hace falta?

Imagina que la cámara ve una botella a **2 m delante de ella**. Para mandar al robot a por la
botella necesitas saber dónde está **en el mapa**. Para eso hay que saber:

1. dónde está la cámara respecto al centro del robot (fijo: depende de cómo la montaste),
2. dónde está el robot respecto al punto donde arrancó (cambia: lo da la odometría),
3. dónde está ese punto de arranque en el mapa (cambia: lo corrige la localización).

tf encadena todas esas relaciones y te responde directamente: "la botella está en
(3,4; 1,2) del mapa". Sin tf tendrías que hacer las cuentas a mano, y fallarían en cuanto
alguien moviera la cámara de sitio.

## 2. Vocabulario

| Término | Qué es |
|---|---|
| **Frame** | Un sistema de coordenadas con nombre: `map`, `base_link`, `laser`... |
| **Transformada** | La posición y orientación de un frame respecto a otro (traslación + rotación) |
| **Padre / hijo** | Cada transformada va de un frame padre a un frame hijo: `base_link → laser` |
| **Árbol de tf** | Todos los frames unidos por transformadas. Es un **árbol**: cada frame tiene **un solo padre** |
| **Estática** | Transformada que no cambia nunca (un sensor atornillado al robot). Topic `/tf_static` |
| **Dinámica** | Transformada que cambia con el tiempo (el robot moviéndose). Topic `/tf` |

Cada mensaje de ROS que tiene posición lleva en su cabecera (`header.frame_id`) **en qué frame
están sus datos**. Por ejemplo, un `LaserScan` dice `frame_id: laser`: sus distancias se miden
desde el láser.

## 3. Los ejes: convenio de ROS

ROS sigue un convenio fijo para orientar los ejes:

| Frame | x | y | z |
|---|---|---|---|
| **Robot y casi todos los frames** | hacia **delante** | hacia la **izquierda** | hacia **arriba** |
| **Frames ópticos de cámara** (acaban en `_optical_frame`) | hacia la **derecha** | hacia **abajo** | hacia **delante** |

En RViz, el display **TF** dibuja los ejes con colores: **x rojo, y verde, z azul**
(se recuerda como "RGB = XYZ").

!!! warning "Las cámaras tienen dos frames"
    Una cámara suele tener un frame "normal" (`camera_link`, con x hacia delante) y otro óptico
    (`camera_color_optical_frame`, con z hacia delante). Los datos de imagen y profundidad
    vienen en el **óptico**. Por eso en los ejemplos del grupo un punto 3D de la cámara tiene
    la `z` como distancia hacia delante.

Los ángulos se miden en **radianes** y el giro positivo es en sentido **antihorario** visto
desde arriba (regla de la mano derecha). Un *yaw* de +1,57 rad (90°) es girar a la izquierda.

## 4. El árbol de un robot móvil

Todos los robots móviles de ROS usan la misma estructura:

```mermaid
flowchart TD
    M["map<br/><small>mapa fijo</small>"] -- "amcl<br/>(corrige la deriva)" --> O["odom<br/><small>donde arrancó el robot</small>"]
    O -- "odometría de la base<br/>(se mueve suave, pero acumula error)" --> BF["base_footprint<br/><small>centro del robot, en el suelo</small>"]
    BF -- "estática" --> BL["base_link<br/><small>centro del robot</small>"]
    BL -- "estática" --> L["laser"]
    BL -- "estática" --> C["camera_link"]
    C -- "estática" --> CO["camera_color_optical_frame"]
```

| Transformada | Quién la publica | ¿Cambia? |
|---|---|---|
| `map → odom` | La localización (`amcl`) o el SLAM (`gmapping`) | Sí, a saltos pequeños |
| `odom → base_footprint` | La odometría de la base | Sí, continuamente |
| `base_footprint → base_link` | El modelo del robot (`robot_state_publisher`) | No |
| `base_link → sensores` | El modelo del robot, o tú con una transformada estática | No |

¿Por qué existe `odom` y no se pasa directamente de `map` a `base_link`? Porque la odometría es
**suave pero deriva**, y la localización es **precisa pero da saltos**. Separándolas, el
movimiento local del robot es suave (lo que usa el planificador local) y la posición global es
correcta (lo que usa el planificador global).

### En los robots del grupo

=== "TurtleBot 2"

    | Transformada | Quién |
    |---|---|
    | `map → odom` | `amcl` o `gmapping` |
    | `odom → base_footprint` | La base Kobuki (`minimal.launch`) |
    | `base_footprint → base_link` | `robot_state_publisher` (`minimal.launch`) |
    | `base_link → laser` | **Nosotros**, con la transformada estática del láser URG |
    | `base_link → camera_link` | **Nosotros**, si montas una cámara (ver [apartado 6](#6-anadir-un-sensor-transformadas-estaticas)) |

=== "ADAM"

    Todos los frames llevan el prefijo **`robot_`**: `robot_map`, `robot_odom`,
    `robot_base_link`... El robot publica solo las transformadas de la base y sus sensores al
    arrancar. Compruébalo con `view_frames` (apartado siguiente).

## 5. Ver el árbol de tf

| Herramienta | Para qué |
|---|---|
| `rosrun tf2_tools view_frames.py` | Genera `frames.pdf` con el árbol completo, quién publica cada transformada y a qué frecuencia |
| `rosrun rqt_tf_tree rqt_tf_tree` | Lo mismo, en una ventana que se actualiza (paquete `ros-noetic-rqt-tf-tree`) |
| `rosrun tf tf_echo map base_link` | Muestra en vivo la transformada entre dos frames: **dónde está el robot en el mapa** |
| `rosrun tf tf_monitor` | Frecuencia y retraso de cada transformada |
| RViz → display **TF** | Dibuja los ejes de cada frame en 3D |

`tf_echo` muestra algo así:

```text
At time 1735560000.123
- Translation: [2.304, 1.120, 0.000]
- Rotation: in Quaternion [0.000, 0.000, 0.383, 0.924]
            in RPY (radian) [0.000, -0.000, 0.785]
            in RPY (degree) [0.000, -0.000, 45.000]
```

Es decir: `base_link` está en (2,30; 1,12) del mapa, girado 45° a la izquierda.

!!! tip "Lo primero que hay que mirar cuando algo falla"
    Si la navegación, RViz o tu nodo se quejan de transformadas, genera `frames.pdf` y
    comprueba que la cadena desde `map` hasta tu sensor está **completa y sin cortes**. La
    mayoría de errores de tf son un eslabón que falta.

## 6. Añadir un sensor: transformadas estáticas

Cuando montas un sensor en el robot (un láser, una cámara), tienes que decirle a tf **dónde
está** respecto a `base_link`. Es una transformada estática.

### Medir la posición

Mide desde el origen de `base_link` (el centro del robot) hasta el centro del sensor, **en
metros**, con los ejes de ROS: **x hacia delante, y hacia la izquierda, z hacia arriba**.

Por ejemplo, el láser del TurtleBot 2 está 10 cm por delante del centro y a 45 cm de altura,
sin girar: `x = 0.10, y = 0, z = 0.45`.

### Publicarla

Desde la terminal:

```bash
# x y z yaw pitch roll padre hijo        (ángulos en radianes)
rosrun tf2_ros static_transform_publisher 0.10 0 0.45 0 0 0 base_link laser
```

O, mejor, dentro de tu launch file, para que se lance siempre con lo demás:

```xml
<node pkg="tf2_ros" type="static_transform_publisher" name="tf_laser"
      args="0.10 0 0.45 0 0 0 base_link laser"/>
```

!!! warning "Fíjate en el orden de los ángulos y en cuántos números pones"
    - Con **6 números** los ángulos van como **yaw pitch roll** (primero el giro en z), no
      roll pitch yaw.
    - Con **7 números**, los cuatro últimos son un **cuaternión** `qx qy qz qw`. La página del
      TurtleBot 2 usa esta forma: `0.1 0 0.45 0 0 0 1` es "sin giro".

    Ejemplo: una cámara mirando hacia delante pero inclinada 15° hacia el suelo tiene
    `pitch = +0.26` rad (en ROS, pitch positivo es mirar hacia abajo).

### Comprobar que está bien

1. En RViz, con **Fixed Frame** `odom`, añade el **LaserScan** (o la nube de la cámara) y el
   display **TF**.
2. **Gira el robot sobre sí mismo despacio** (con el mando o el teclado).
3. Si la transformada es correcta, las paredes se quedan quietas. Si "resbalan" o giran
   alrededor de un punto que no es el centro del robot, la posición está mal medida.

## 7. tf desde Python

### Dónde está el robot en el mapa

```python
#!/usr/bin/env python3
import math

import rospy
import tf2_ros
from tf.transformations import euler_from_quaternion

rospy.init_node("donde_estoy")
buffer = tf2_ros.Buffer()
listener = tf2_ros.TransformListener(buffer)   # empieza a escuchar /tf y /tf_static

rate = rospy.Rate(2)
while not rospy.is_shutdown():
    try:
        # lookup_transform(DESTINO, ORIGEN, instante, espera_máxima)
        t = buffer.lookup_transform("map", "base_link", rospy.Time(0), rospy.Duration(1.0))
    except (tf2_ros.LookupException, tf2_ros.ConnectivityException,
            tf2_ros.ExtrapolationException) as e:
        rospy.logwarn("Todavía no hay transformada: %s", e)
        rate.sleep()
        continue

    p = t.transform.translation
    q = t.transform.rotation
    _, _, yaw = euler_from_quaternion([q.x, q.y, q.z, q.w])
    rospy.loginfo("Robot en x=%.2f y=%.2f, mirando a %.0f°", p.x, p.y, math.degrees(yaw))
    rate.sleep()
```

- `rospy.Time(0)` significa "la transformada más reciente que tengas".
- El `TransformListener` necesita **un momento** para recibir datos después de crearlo: por eso
  hay que capturar las excepciones y reintentar.
- Crea el `Buffer` y el `TransformListener` **una sola vez**, al principio, no dentro de un callback.

!!! info "En el ADAM"
    Cambia `"map"` y `"base_link"` por `"robot_map"` y `"robot_base_link"`.

### Pasar un punto de la cámara al mapa

```python
import tf2_geometry_msgs           # necesario: añade a tf2 los tipos de geometry_msgs
from geometry_msgs.msg import PointStamped

punto_camara = PointStamped()
punto_camara.header.frame_id = "camera_color_optical_frame"
punto_camara.header.stamp = rospy.Time(0)
punto_camara.point.x, punto_camara.point.y, punto_camara.point.z = 0.1, 0.0, 2.0

punto_mapa = buffer.transform(punto_camara, "map", rospy.Duration(0.5))
print(punto_mapa.point)
```

El ejemplo `ej4_objetos_3d` del repositorio
[`ejemplos-ros1`](https://github.com/mobilerobotsUC3M-nav/ejemplos-ros1) hace esto mismo con
miles de puntos a la vez (en `ejemplos_comun/transformadas.py`).

!!! danger "No hagas las transformaciones a mano"
    Es tentador calcular la posición en el mapa con la pose de `amcl`, senos, cosenos y un
    desplazamiento fijo de la cámara. Funciona hasta que alguien mueve la cámara, el robot se
    inclina o cambias de robot. tf lo hace bien siempre, con una línea.

## 8. Cuaterniones en dos minutos

tf guarda las rotaciones como **cuaterniones** `(x, y, z, w)`, no como ángulos. No hace falta
entenderlos a fondo: para un robot que se mueve en el plano solo importa el **yaw** (giro
alrededor de z), y la conversión es directa.

```python
from tf.transformations import quaternion_from_euler, euler_from_quaternion

q = quaternion_from_euler(0, 0, math.radians(90))   # roll, pitch, yaw -> (x, y, z, w)
roll, pitch, yaw = euler_from_quaternion(q)
```

| Orientación en el plano | Cuaternión (x, y, z, w) |
|---|---|
| 0° (mirando a +x) | (0, 0, 0, 1) |
| 90° (mirando a +y) | (0, 0, 0.707, 0.707) |
| 180° | (0, 0, 1, 0) |
| −90° | (0, 0, −0.707, 0.707) |

Un cuaternión `(0, 0, 0, 0)` **no es válido** y hace fallar a muchos nodos: la orientación
"sin giro" es `w = 1`.

## Problemas frecuentes

??? failure "`"map" passed to lookupTransform argument target_frame does not exist`"
    Ese frame no lo publica nadie (todavía). Comprueba el nombre exacto con `view_frames` (en el
    ADAM llevan el prefijo `robot_`) y que el nodo que lo publica está en marcha (`amcl` para
    `map`).

??? failure "`Lookup would require extrapolation into the future` / `into the past`"
    Pides la transformada para un instante del que tf no tiene datos.

    - Si los datos vienen de **otro ordenador**, sus relojes no coinciden: sincronízalos
      ([ROS en varios ordenadores](red.md#7-relojes-sincronizados)).
    - Si estás reproduciendo un **rosbag**, falta `use_sim_time` (ver [Rosbags](rosbags.md)).
    - En tu código, prueba con `rospy.Time(0)` (la más reciente) en vez del instante del mensaje.

??? failure "El láser o la cámara aparecen desplazados o girados en RViz"
    La transformada estática del sensor está mal medida o tiene los ángulos en otro orden.
    Repasa el [apartado 6](#6-anadir-un-sensor-transformadas-estaticas) y haz la prueba de girar
    el robot sobre sí mismo.

??? failure "La posición del robot salta o tf da avisos de transformadas repetidas"
    Dos nodos publican la misma transformada, o un frame tiene **dos padres**. Típico: un sensor
    (como la ZED) que publica su propia odometría `odom → base_link` a la vez que la base del
    robot. En `frames.pdf` verás dos publicadores para el mismo frame. Desactiva uno.

??? failure "El robot aparece en RViz pero no se mueve aunque el robot real sí"
    Falta `odom → base_footprint` (la base no está lanzada) o el **Fixed Frame** de RViz es
    `base_link`: si el sistema de referencia es el propio robot, el robot nunca se mueve.
    Usa `odom` o `map`.

## Para seguir aprendiendo

- [Tutoriales oficiales de tf2](http://wiki.ros.org/tf2/Tutorials)
- [REP 105: frames de robots móviles](https://www.ros.org/reps/rep-0105.html), el documento que
  define `map`, `odom` y `base_link`.
- [REP 103: unidades y ejes](https://www.ros.org/reps/rep-0103.html)
