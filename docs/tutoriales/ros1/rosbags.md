# Rosbags: grabar en el robot y trabajar en casa

<span class="bloque bloque-ros1">ROS 1 · Ubuntu 20.04 + Noetic</span>

Un **rosbag** es un archivo que guarda los mensajes de los topics que elijas, con sus tiempos.
Al reproducirlo, esos topics vuelven a publicarse exactamente como en el momento de grabar,
como si el robot estuviera ahí.

Al terminar este tutorial sabrás grabar bien una sesión en el robot, llevártela a tu
ordenador, reproducirla para desarrollar sin el robot y sacar datos a CSV o a imágenes.

!!! tip "Por qué merece la pena"
    El tiempo con el robot es limitado. Con una buena grabación puedes desarrollar y depurar en
    casa tu detector, tu SLAM o tu planificador, probar cien veces con **los mismos datos** y
    comparar versiones de tu algoritmo de forma justa. Lo normal en un TFG es: grabar en el
    laboratorio, desarrollar con los rosbags y volver al robot solo para la prueba final.

!!! note "Requisitos"
    [ROS Noetic instalado](instalar-noetic.md), [conexión con el robot](red.md) y saber qué es
    [tf](tf.md) (los rosbags casi siempre tienen que llevar las transformadas).

## 1. Grabar

```bash
rosbag record -O mi_grabacion.bag /scan /odom /tf /tf_static
```

- `-O nombre.bag`: nombre del archivo. Sin él, se llama con la fecha y la hora.
- Después, la lista de topics que quieres guardar.
- Para parar: ++ctrl+c++. **Espera** a que termine de cerrar el archivo antes de apagar nada.

!!! danger "No uses `rosbag record -a` (grabar todo)"
    Graba también todas las versiones de cada imagen (comprimida, sin comprimir, theora...),
    las nubes de puntos y los topics internos. En un minuto puedes llenar varios GB y perder
    mensajes porque el disco no da abasto. **Elige los topics.**

### Qué grabar

**Siempre:** `/tf` y `/tf_static`. Sin las transformadas, al reproducir no sabrás dónde estaba
cada sensor ni el robot.

=== "TurtleBot 2: mapeado y navegación"

    ```bash
    rosbag record -O tb2_pasillo.bag \
        /scan /odom /tf /tf_static \
        /mobile_base/sensors/imu_data /mobile_base/sensors/core
    ```

    Si quieres reutilizar la grabación para probar **tu propio SLAM o localización**, graba
    **sin** `gmapping` ni `amcl` en marcha. Si no, el rosbag llevará su transformada
    `map → odom` y chocará con la que publique tu algoritmo al reproducir.

=== "Cámara RealSense"

    ```bash
    rosbag record -O camara_cocina.bag \
        /camera/color/image_raw /camera/color/camera_info \
        /camera/aligned_depth_to_color/image_raw \
        /tf /tf_static
    ```

    Las imágenes sin comprimir ocupan muchísimo (ver la tabla de abajo). Para sesiones largas,
    graba las versiones comprimidas (apartado siguiente).

=== "ADAM"

    Igual, con los topics bajo `/robot/`:

    ```bash
    rosbag record -O adam_laboratorio.bag \
        /robot/front_laser/scan /robot/robotnik_base_control/odom \
        /robot/imu/data /tf /tf_static
    ```

El repositorio [`ejemplos-ros1`](https://github.com/mobilerobotsUC3M-nav/ejemplos-ros1) tiene en
`ej7_rosbags` launch files con estas listas preparadas.

### Cuánto ocupa

Valores aproximados por minuto de grabación:

| Datos | Por minuto |
|---|---|
| Láser 2D + odometría + tf | ~5–10 MB |
| Imagen en color 640×480 a 30 FPS, sin comprimir | ~1,6 GB |
| Profundidad 640×480 a 30 FPS, sin comprimir | ~1,1 GB |
| Imagen en color comprimida (JPEG) | ~50–150 MB |
| Nube de puntos de la cámara | varios GB: **evítala**, se puede recalcular de color + profundidad |

Antes de grabar, mira el espacio libre del disco con `df -h ~`.

### Grabar menos: comprimir y trocear

| Opción | Para qué |
|---|---|
| `--lz4` | Comprime el archivo sin perder datos. Gasta algo de CPU, reduce bastante el láser y la profundidad |
| `--split --size=2048` | Corta en archivos de 2 GB (`nombre_0.bag`, `nombre_1.bag`...). Si algo falla, no pierdes todo |
| `--duration=5m` | Para solo a los 5 minutos |
| `/camera/color/image_raw/compressed` | Graba la imagen en JPEG en lugar de sin comprimir (mucho más pequeña) |
| `/camera/aligned_depth_to_color/image_raw/compressedDepth` | Profundidad comprimida sin pérdidas (PNG) |

Los topics `.../compressed` solo existen si el ordenador de la cámara tiene instalados los
*plugins* de compresión (`sudo apt install ros-noetic-image-transport-plugins`).

## 2. Grabar en el robot, no en tu portátil

Graba **en el ordenador donde se generan los datos** (el KIRA, o el ordenador del ADAM). Si
grabas en tu portátil, todos los datos tienen que viajar por la wifi y se perderán mensajes.

```bash
ssh USUARIO@IP_DEL_KIRA
tmux new -s grabar                      # para que no se corte si se cae la wifi
mkdir -p ~/bags && cd ~/bags
rosbag record -O 2026-12-30_tb2_pasillo.bag --lz4 /scan /odom /tf /tf_static
```

Sal de `tmux` dejándolo grabando con ++ctrl+b++ y luego ++d++. Para volver y pararlo:
`tmux attach -t grabar` y ++ctrl+c++. (Más sobre SSH y tmux en
[ROS en varios ordenadores](red.md#6-entrar-en-el-robot-por-ssh).)

### Llevártelo a tu ordenador

Desde **tu portátil**, con `rsync` (si se corta, vuelve a lanzarlo y continúa donde lo dejó):

```bash
rsync -avP USUARIO@IP_DEL_KIRA:~/bags/2026-12-30_tb2_pasillo.bag ~/bags/
```

Cuando lo tengas copiado y comprobado, **bórralo del robot**: su disco es compartido.

## 3. Ver qué hay dentro

```bash
rosbag info 2026-12-30_tb2_pasillo.bag
```

```text
duration:    3:12s (192s)
size:        41.2 MB
messages:    12514
topics:      /odom        5760 msgs    : nav_msgs/Odometry
             /scan        1920 msgs    : sensor_msgs/LaserScan
             /tf          4830 msgs    : tf2_msgs/TFMessage
             /tf_static      4 msgs    : tf2_msgs/TFMessage
```

Comprueba que están **todos los topics** que necesitas y que el número de mensajes tiene
sentido (un láser a 10 Hz durante 192 s son unos 1920 mensajes). Para verlo de forma gráfica,
con la línea de tiempo de cada topic: `rqt_bag archivo.bag`.

## 4. Reproducir

Con el rosbag, tu ordenador "se convierte" en el robot. **No lances los drivers del robot** (base,
láser, cámara): sus datos ya vienen en el archivo.

```bash
# Terminal 1
roscore

# Terminal 2: decir a ROS que use el reloj del rosbag (ANTES de lanzar tus nodos)
rosparam set use_sim_time true

# Terminal 3: tus nodos, RViz, etc.
rviz

# Terminal 4: reproducir
rosbag play --clock 2026-12-30_tb2_pasillo.bag
```

!!! warning "`use_sim_time` y `--clock` van siempre juntos"
    Al reproducir, los mensajes llevan la hora **del día de la grabación**. Con
    `use_sim_time true` y `--clock`, todos los nodos usan esa hora y las transformadas
    encajan. Sin ellos, tf y la navegación darán errores de `extrapolation` porque los datos
    parecen de hace días.

    `use_sim_time` hay que ponerlo **antes** de lanzar tus nodos. Cuando vuelvas a trabajar con
    el robot real, ponlo a `false` o reinicia el `roscore`.

| Opción de `rosbag play` | Para qué |
|---|---|
| `-r 0.5` | Reproducir a mitad de velocidad (útil si tu algoritmo es lento) |
| `-s 30` | Empezar en el segundo 30 |
| `-u 20` | Reproducir solo 20 segundos |
| `-l` | Repetir en bucle |
| `--pause` | Empezar en pausa; la barra espaciadora pausa y continúa |
| `--topics /scan /tf /tf_static` | Reproducir solo esos topics |
| `/scan:=/scan_grabado` | Reproducir un topic con otro nombre |

Si grabaste las imágenes comprimidas, tu nodo puede pedir la versión sin comprimir lanzando un
"descompresor":

```bash
rosrun image_transport republish compressed in:=/camera/color/image_raw \
                                 raw out:=/camera/color/image_raw
```

### Ejemplo completo: hacer un mapa en casa

Graba en el robot `/scan /odom /tf /tf_static` mientras lo mueves con el mando (sin `gmapping`).
En casa:

```bash
roscore                                               # terminal 1
rosparam set use_sim_time true                        # terminal 2
rosrun gmapping slam_gmapping scan:=scan              # terminal 2
rviz                                                  # terminal 3 (Fixed Frame: map)
rosbag play --clock 2026-12-30_tb2_pasillo.bag        # terminal 4
rosrun map_server map_saver -f mapa_pasillo           # terminal 5, al terminar
```

Puedes repetirlo cambiando los parámetros de `gmapping` hasta que el mapa salga bien, sin volver
al laboratorio.

## 5. Recortar y filtrar

```bash
# Quedarse solo con algunos topics
rosbag filter entrada.bag salida.bag "topic in ['/scan', '/odom', '/tf', '/tf_static']"

# Quitar las transformadas map->odom (para volver a localizar con tu algoritmo)
rosbag filter entrada.bag salida.bag \
    "topic != '/tf' or m.transforms[0].header.frame_id != 'map'"
```

## 6. Sacar los datos: CSV e imágenes

Para analizar resultados en Python (gráficas, errores, tiempos), lo cómodo es sacar los datos
del rosbag a archivos normales. La librería `rosbag` de Python lee los mensajes directamente,
sin reproducir nada ni lanzar `roscore`:

```python
import csv
import rosbag

with rosbag.Bag("2026-12-30_tb2_pasillo.bag") as bag, open("odom.csv", "w") as f:
    escritor = csv.writer(f)
    escritor.writerow(["t", "x", "y", "vx", "wz"])
    for topic, msg, t in bag.read_messages(topics=["/odom"]):
        p = msg.pose.pose.position
        v = msg.twist.twist
        escritor.writerow([msg.header.stamp.to_sec(), p.x, p.y, v.linear.x, v.angular.z])
```

Después el CSV se abre con pandas, Excel o lo que quieras.

En `ej7_rosbags` del repositorio de ejemplos hay dos scripts listos para usar:

- `bag_a_csv.py`: saca a CSV la posición de cualquier topic de odometría o pose.
- `bag_a_imagenes.py`: saca las imágenes de color y profundidad en PNG (el mismo formato que el
  ejemplo 1), emparejadas por tiempo.

## 7. Organizar las grabaciones

- **Nombre con fecha, robot, lugar y qué es:** `2026-12-30_tb2_pasillo_mapeado.bag`. Dentro de
  dos meses no recordarás qué era `prueba3.bag`.
- **Apunta en un archivo de texto** junto a los rosbags qué hiciste en cada uno, qué estaba
  lanzado y si salió algo raro.
- **No los subas a Git.** Guárdalos en la nube de la universidad y pon el enlace en el README de
  tu repositorio (ver [buenas prácticas](../github/03-buenas-practicas.md)).

## Problemas frecuentes

??? failure "Al reproducir, RViz o mis nodos no reciben nada"
    - ¿Hay un `roscore` en marcha?
    - ¿Pusiste `use_sim_time true` **antes** de lanzar tus nodos y usas `--clock`? Con
      `use_sim_time` y sin `--clock`, el tiempo no avanza y muchos nodos se quedan esperando.
    - ¿El topic se llama igual? Compara `rosbag info` con lo que espera tu nodo.

??? failure "Errores de `extrapolation into the past/future` al reproducir"
    Falta `use_sim_time` o `--clock`. Para el caso de reproducir varias veces seguidas, reinicia
    también los nodos que usan tf: guardan transformadas de la reproducción anterior.

??? failure "`rosbag record` avisa de que se pierden mensajes (`buffer exceeded`)"
    Estás grabando más de lo que el disco o la red pueden escribir. Graba en el propio robot,
    quita topics, usa imágenes comprimidas o aumenta el búfer con `--buffsize=2048` (MB).

??? failure "`rosbag info` dice que el archivo no está indexado (`unindexed bag`)"
    La grabación se cortó de golpe (se apagó el robot, se mató el proceso). Normalmente se
    recupera:
    ```bash
    rosbag reindex archivo.bag.active
    mv archivo.bag.active archivo.bag
    ```

??? failure "Al reproducir con mi SLAM o `amcl`, el robot salta entre dos posiciones"
    El rosbag ya trae una transformada `map → odom` de cuando se grabó. Fíltrala con
    `rosbag filter` (apartado 5) o vuelve a grabar sin `gmapping`/`amcl` en marcha.

## Para seguir aprendiendo

- [Documentación de `rosbag` (línea de comandos)](http://wiki.ros.org/rosbag/Commandline)
- [API de Python de `rosbag`](http://wiki.ros.org/rosbag/Code%20API)
