# Cómo usar el plano de medios

De la instalación a la lectura de los resultados, paso a paso. El recorrido mínimo, sin GPU y con el modelo simulado, está en
el [README](../README.md#probarlo); acá está todo lo demás. Los comandos se corren desde la raíz del repositorio, porque
varias rutas son relativas a esa carpeta.

[Instalar](#instalar) · [Descargar los modelos](#descargar-los-modelos) · [Imágenes y videos](#imágenes-y-videos) ·
[Levantar el servicio](#levantar-el-servicio) · [Disparar una corrida](#disparar-una-corrida) ·
[Seguirla, detenerla y borrarla](#seguirla-detenerla-y-borrarla) · [Leer los resultados](#leer-los-resultados) ·
[Vista previa de una cámara](#vista-previa-de-una-cámara) · [Publicar en el bus](#publicar-en-el-bus) ·
[Evaluar contra un banco de imágenes](#evaluar-contra-un-banco-de-imágenes) ·
[Repartirlo en dos equipos](#repartirlo-en-dos-equipos) · [Ajustes de rendimiento](#ajustes-de-rendimiento) ·
[Otras herramientas](#otras-herramientas) · [Pruebas](#pruebas) · [Si algo no anda](#si-algo-no-anda)

## Instalar

Hace falta Python 3.11 o 3.12; si tu equipo tiene otra, `uv venv --python 3.12 --seed .venv` ([`uv`](https://docs.astral.sh/uv/)) crea el entorno con la que hace falta. Las dependencias están en grupos, que se piden entre corchetes:

| Grupo | Qué agrega | Cuándo hace falta |
|---|---|---|
| `gpu` | PyTorch, Transformers, Ultralytics y las herramientas de descarga | Para usar un modelo real. PyTorch hace falta siempre, también con el modelo simulado |
| `edge` | DepthAI, la biblioteca de la OAK-D | Para usar esa cámara |
| `dev` | pytest, ruff y otras herramientas de desarrollo | Para correr las pruebas y revisar el código |

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -c constraints.txt -e ".[gpu,edge,dev]"
```

- `constraints.txt` fija las versiones con las que se construye la imagen de Docker del servicio. Sin `-c constraints.txt`, `pip` instala
  las más nuevas, y las detecciones pueden cambiar.
- Para probar sin GPU, la instalación liviana del [README](../README.md#probarlo) usa el PyTorch para CPU.
- `make install` y `./scripts/bootstrap.sh` instalan solo el grupo `dev`, sin versiones fijas. Después falta PyTorch.
- En Linux sin escritorio, OpenCV necesita además los paquetes `libgl1` y `libglib2.0-0`.

## Descargar los modelos

```bash
make download-models
```

Necesita el grupo `gpu` y unos 4 GB de disco. Baja siempre las mismas versiones:

- Grounding DINO tiny y base, desde Hugging Face, a `models/grounding-dino/original/`.
- YOLOE-26 en sus cuatro tamaños y dos archivos auxiliares, desde Ultralytics, a `models/yoloe/original/`.

YOLOE pide dos cosas más:

```bash
# El paquete CLIP de Ultralytics. Si falta, la biblioteca intenta instalarlo sola la primera vez.
pip install -c constraints.txt "https://github.com/ultralytics/CLIP/archive/7ffa84b3bfa40c42ecc1c77147a855e69cb2dd40.zip"

# El codificador de las palabras, en la carpeta desde la que se arranca el servicio, para no descargarlo de nuevo.
cp models/yoloe/original/mobileclip2_b.ts .
```

Los pesos de los dos YOLOE-26s ajustados por el proyecto no se descargan con este comando. El origen, la versión y la licencia
de cada modelo están en [models/README.md](../models/README.md).

## Imágenes y videos

- Las imágenes propias van en `data/samples/images/` y los videos en `data/samples/videos/`.
- Los conjuntos grandes van en `data/raw/` o `data/datasets/`.
- También se puede usar cualquier otra ruta del equipo.

Git no versiona ninguno de esos archivos. Los conjuntos que se piden por su nombre están en `configs/datasets/` y apuntan a
[e-ovrt_datasets](https://github.com/Pandulc/e-ovrt_datasets), que tiene que estar clonado al lado de este repositorio y con
las imágenes descargadas.

## Levantar el servicio

```bash
EOVRT_MODEL_REF=grounding-dino/gdino-tiny-560 make serve     # queda escuchando en el puerto 8080
make smoke                                                   # en otra terminal; termina en OK
```

El modelo se elige al arrancar, con un nombre de `configs/models/`, y se carga una sola vez. Para cambiarlo hay que
reiniciar el servicio. `mock` es el modelo simulado, que no necesita pesos.

| Ruta | Qué responde |
|---|---|
| `GET /healthz` | Que el proceso está vivo |
| `GET /readyz` | 200 si el modelo está cargado; 503, con el motivo, si la carga falló |
| `GET /api/model` | Qué modelo está cargado, en qué dispositivo y con qué umbrales. Cuáles actúan en cada familia está en [configs/README.md](../configs/README.md) |
| `GET /docs` | Todas las rutas, para probarlas desde el navegador |

**El servicio no pide usuario ni clave y escucha en todas las interfaces del equipo.** Conviene usarlo solo en una red de
confianza.

Se configura con variables de entorno. El servicio no lee el archivo `.env` por su cuenta: lo usa Docker Compose, salvo para el
modelo y los topes de borrado ([cómo se eligen con Docker](../infra/README.md#build--run)).

| Variable | Para qué | Si no se define |
|---|---|---|
| `EOVRT_MODEL_REF` | Qué modelo cargar | No arranca. `make serve` pone `mock` |
| `EOVRT_MODEL_DEVICE` | Forzar `cuda` o `cpu` | Usa la GPU si hay una y, si no, la CPU |
| `EOVRT_RUNS_DIR` | Dónde guardar las corridas | `runs/` |
| `EOVRT_DATASETS_ROOT` | Dónde está `e-ovrt_datasets` | `../e-ovrt_datasets` |
| `EOVRT_MEDIA_CATALOG_ROOT` | Otra carpeta de catálogos, con `models/` y `datasets/` adentro | `configs/` |
| `EOVRT_WATCHDOG_SECONDS` | Cuántos segundos sin avance se toleran antes de cortar una corrida trabada | 120 |
| `EOVRT_RUNS_MAX_AGE_DAYS`, `EOVRT_RUNS_MAX_TOTAL_GB` | Borrar solas las corridas más viejas, por días o por tamaño total | No borra nada. Con el Compose de [infra/](../infra/README.md), 30 días o 20 GB |
| `EOVRT_SHUTDOWN_GRACE_SECONDS` | Cuánto esperar, al apagar, a que cierre la corrida activa | 20 |
| `EOVRT_EVAL_IOU_THRESHOLD` | Superposición mínima (IoU) para dar por buena una caja al evaluar | 0.5 |

## Disparar una corrida

Una corrida recorre una fuente con un conjunto de palabras y guarda lo que encuentra. Se pide con `POST /api/runs`. Este
ejemplo procesa uno de cada cinco cuadros de un video propio, guardado como `data/samples/videos/obra.mp4`:

```bash
curl -X POST http://localhost:8080/api/runs -H "Content-Type: application/json" -d '{
  "ingest": {"plugin": "video_file", "config": {"path": "data/samples/videos/obra.mp4", "source_id": "obra"}},
  "prompts": {"set_inline": {"id": "demo", "classes": [
    {"id": "person", "phrasings": {"default": ["person"]}},
    {"id": "helmet", "phrasings": {"default": ["helmet"]}},
    {"id": "vest", "phrasings": {"default": ["vest"]}}
  ]}},
  "run": {"stride": 5, "save_annotated_video": true}
}'
```

| Parte del pedido | Qué lleva |
|---|---|
| `ingest` | De dónde salen los cuadros: `plugin` y su `config` |
| `prompts` | Qué buscar: `set_inline`, el conjunto de palabras, y `active_ids`, para usar solo algunas |
| `run` | Opcional: `stride`, `max_units`, `save_previews`, `save_annotated_video` y `name` |
| `bus` | Opcional: ver [Publicar en el bus](#publicar-en-el-bus) |
| `experiment_id` | Opcional: una etiqueta propia, que queda en el resumen |

### La fuente

`GET /api/catalog/ingest-plugins` dice qué fuentes están disponibles y `GET /api/catalog/datasets`, qué conjuntos.

| Fuente | `plugin` | En `config` |
|---|---|---|
| Carpeta de imágenes, sin subcarpetas | `image_folder` | `path`, o `dataset` con un nombre de `configs/datasets/`; `extensions` |
| Archivo de video | `video_file` | `path` |
| Cámara IP | `rtsp` | `url`; `reconnect_retries`, `reconnect_delay_ms`, `warmup_frames` |
| OAK-D | `oak_d` | `url`, con la IP de la cámara; `resolution`, `fps`, `orientation`, `warmup_frames` y otros: [cómo se conecta y se configura](contexto/oak-d-integration.md) |

- `source_id` sirve para todas: es el nombre con que la fuente aparece en cada detección.
- `warmup_frames` descarta los primeros cuadros, mientras la cámara acomoda la exposición y el foco.
- **Las dos cámaras mandan el video sobre TCP.** La OAK-D, con su protocolo, XLink. La cámara IP, por RTSP, con RTP dentro de la misma
  conexión: OpenCV lo pide así primero y pasa a UDP solo si la cámara lo rechaza. Con TCP no se pierden paquetes; en H.264, uno perdido
  daña la imagen hasta el próximo cuadro completo. Para usar UDP con la cámara IP, por ejemplo en un enlace donde TCP se
  atrase, se pone `OPENCV_FFMPEG_CAPTURE_OPTIONS="rtsp_transport;udp"` en el entorno del servicio. Los resultados
  publicados son con TCP, y las dos formas no se compararon.
- **Con una cámara IP, la imagen llega con una demora que el G2A no incluye.** El video lo descomprime FFmpeg, dentro de OpenCV, con un hilo por
  núcleo lógico del equipo, y en vivo cada hilo retiene un cuadro. Con 12 núcleos lógicos son unos 11: 0,7 s a 15 por segundo y 1,1 s a 10. Pasa antes de que la
  plataforma le ponga la hora al cuadro. Es fija, no crece. Se evita con `OPENCV_FFMPEG_THREADS=1` en el entorno del servicio: un hilo
  alcanza para 1080p a 15 por segundo. Con archivos no importa, y con la OAK-D no pasa.
  - **Los resultados publicados con cámara IP la tienen** ([RT-06](https://github.com/simonll4/e-ovrt-vdp-experimental-setup/blob/main/results/gen2/RT-06/README.md)
    y [RT-08](https://github.com/simonll4/e-ovrt-vdp-experimental-setup/blob/main/results/gen2/RT-08/README.md)): se hicieron sin esa variable, en un
    equipo de 12 núcleos lógicos. El tiempo hasta la alerta la incluye; el G2A, no.
  - **Cómo se supo.** Se midió después, en otra computadora: el video de esa misma cámara, enviado por RTSP y leído con 1 y con 12 hilos. Las tomas
    muestran lo mismo: al empezar salieron de golpe 16 o 17 cuadros, como en esa repetición con 12 hilos (17 y 15). Con uno habrían sido 27.
- **Con una cámara IP hay que poner siempre `source_id`.** Sin él, el nombre es lo que sigue a la última barra de la URL. Si ahí
  está la clave (`…/user=…_password=…`, `…?password=…`, o `rtsp://usuario:clave@equipo` sin nada después), queda escrita en cada
  línea de `detections.jsonl` y de `metrics.jsonl` y en cada mensaje del bus, y de ahí pasa a los otros servicios.
- **La clave conviene escribirla antes de la arroba**, `rtsp://usuario:clave@equipo/ruta`: es la única forma que el servicio tapa en
  `effective_config.yaml` y en los errores. Si la cámara la lleva en la ruta o después de un `?`, queda escrita en
  `effective_config.yaml` y, si la conexión falla, en `errors.jsonl`, aunque haya `source_id`: esas carpetas no se comparten sin
  revisarlas. En dos equipos, la URL completa viaja sin cifrar de uno al otro.

### Las palabras

Cada clase tiene un `id`, que es el nombre con que salen las detecciones, y sus `phrasings`, las frases que recibe el modelo,
en inglés. Una clase puede tener varias, y cada familia de modelos puede llevar las suyas:

```json
{"id": "helmet", "phrasings": {"default": ["helmet"], "gdino": ["helmet", "hard hat"]}}
```

`default` vale para cualquier modelo; `gdino` y `yoloe` la reemplazan en esa familia. Una frase no se puede repetir en el
conjunto. Los que usó el proyecto están en
[e-ovrt-vdp-experimental-setup](https://github.com/simonll4/e-ovrt-vdp-experimental-setup/tree/main/prompts).

### Cuántos cuadros

- `stride: 5` procesa uno de cada cinco cuadros. Vale solo para carpetas y videos; con una cámara se rechaza.
- `max_units` es el tope de cuadros que se leen, antes de aplicar `stride`. Con `stride: 25` y `max_units: 100` se procesan
  cuatro.
- Con una cámara y sin `max_units`, la corrida sigue hasta que se la detiene o se agotan los intentos de reconexión.

### Qué responde

| Código | Qué pasó |
|---|---|
| 201 | La corrida empezó; devuelve su `run_id` |
| 409 | Ya hay una corrida o una vista previa abierta |
| 422 | El pedido está mal: un campo que no existe, un conjunto que no está en el catálogo o un `model`, que no se puede pedir |
| 503 | El modelo no está cargado |

Un 201 no asegura que termine bien. Si la carpeta no existe, si una frase está repetida o si la cámara no responde, la
corrida queda en `failed`, con el motivo en `summary.json`.

## Seguirla, detenerla y borrarla

```bash
curl -s http://localhost:8080/api/runs                          # todas, la activa primero
curl -s http://localhost:8080/api/runs/<run_id>                 # una, con su resumen si ya terminó
curl -X POST http://localhost:8080/api/runs/<run_id>/stop       # detener la activa
curl -X DELETE http://localhost:8080/api/runs/<run_id>          # borrar una terminada
```

| Estado | Qué significa |
|---|---|
| `running` | Está en curso |
| `succeeded` | Terminó sola: se acabó la fuente o llegó a `max_units`. También si la fuente se cortó después del primer cuadro: ver abajo |
| `stopped` | La detuvo un pedido, o el apagado del servicio |
| `failed` | Un error, ningún cuadro procesado o demasiado tiempo sin avance. En [dos equipos](../infra/twonode/README.md#fallas-comportamiento-esperado), una corrida sin cuadros puede decir `succeeded` |
| `interrupted` | El proceso se cortó antes de cerrarla; se marca al volver a arrancar |

**Un `succeeded` no asegura que se haya leído todo.** Si una cámara se pierde y se agotan los intentos de reconexión, la corrida
cierra con lo que alcanzó a procesar y el motivo queda en `errors.jsonl`, con `stage: source`. Si una cámara IP vuelve a conectar
pero no entrega cuadros, cierra sin dejar ningún error. Un video dañado que termina antes y una imagen que no se puede abrir solo
quedan en el registro del servicio. Para estar seguro, comparar `units_processed` con los cuadros que se esperaban.

Para seguirla en vivo está el WebSocket `ws://localhost:8080/api/runs/<run_id>/stream`. Cada mensaje es un JSON con su `type`:

| `type` | Qué trae |
|---|---|
| `detection` | `unit_id` y `count`: cuántos objetos hubo en ese cuadro. Las cajas no viajan por acá: están en `/api/runs/<run_id>/detections` y en el bus |
| `metric` | `unit_id`, `fps`, `latency_total_ms`, `detections_count` y `gpu_memory_mb`. Si se acumulan varios, llega solo el último |
| `error` | `unit_id`, `stage` y `message` |
| `state` | `status` y, a veces, `error`. Es el aviso de cierre y puede llegar dos veces |

Si la corrida ya terminó, llega solo el `state`. El código de cierre es 4404 si la corrida no existe y 4503 si no hay un modelo
cargado.

## Leer los resultados

Cada corrida deja una carpeta en `runs/<run_id>/`:

| Archivo | Qué tiene |
|---|---|
| `summary.json` | El resumen: estado, cuadros procesados, detecciones por clase, tiempos y configuración principal |
| `detections.jsonl` | Una línea por cuadro procesado, con sus detecciones; también si no hubo ninguna |
| `metrics.jsonl` | Una línea por cuadro, con lo que tardó cada etapa y la memoria de GPU |
| `errors.jsonl` | Los errores que no frenaron la corrida; vacío si no hubo |
| `dropped_units.jsonl` | Los cuadros leídos y no procesados, con el motivo; aparece solo si hubo alguno. No incluye lo que se pierde antes de llegar al servicio, en la cámara o en la red |
| `effective_config.yaml` | La configuración completa con la que corrió |
| `run_provenance.json` | Una huella de la carpeta de imágenes y, si se la pidió por nombre (`dataset`), de qué conjunto es. Con un video o una cámara queda vacío: la fuente está en `effective_config.yaml` |
| `run_manifest.json` | Las fechas, la lista de archivos y la versión del código, si el servicio corre desde un clon de git; en Docker queda vacía |
| `previews/` | Cada cuadro con las cajas dibujadas, a partir de la imagen que recibió el modelo y sin las franjas negras. Si el disco no da abasto puede faltar alguna; las detecciones no se pierden. `save_previews: false` lo apaga: conviene en corridas largas |
| `annotated.mp4` | El video con las cajas, si se pidió `save_annotated_video: true` |
| `eval_perception.json` | La comparación con la referencia, si la corrida se evaluó |

Qué significa cada campo está en [contracts.md](contracts.md). Los mismos archivos se leen por HTTP:

```bash
curl -s "http://localhost:8080/api/runs/<run_id>/detections?page=1&page_size=100"    # por páginas, hasta 1000
curl -s "http://localhost:8080/api/runs/<run_id>/dropped"                            # ídem; vacío si no hubo descartes
curl -s http://localhost:8080/api/runs/<run_id>/artifacts/summary.json               # cualquier archivo de la carpeta
```

Y hay dos comandos para verlos en la terminal:

```bash
python -m eovrt_media.tools.inspect_runs inspect runs/<run_id>                  # el resumen de una
python -m eovrt_media.tools.inspect_runs compare runs/                          # una tabla con todas
python -m eovrt_media.tools.inspect_runs compare runs/<run_a> runs/<run_b>      # o con las que se elijan
```

## Vista previa de una cámara

Sirve para encuadrar antes de correr. Muestra el último cuadro disponible y no guarda nada. Mientras está abierta no se puede
disparar una corrida.

```bash
curl -X POST http://localhost:8080/api/preview -H "Content-Type: application/json" \
  -d '{"mode": "raw", "ingest": {"plugin": "oak_d", "config": {"url": "192.168.1.50"}}}'
curl -s http://localhost:8080/api/preview                  # en qué estado está
curl -X DELETE http://localhost:8080/api/preview           # cerrarla
```

Con `"mode": "detect"` corre también el modelo: hay que agregar `prompts` y se puede fijar
`"params": {"score_threshold": 0.4}`. Las imágenes llegan por el WebSocket `/api/preview/stream`; la
[consola web](https://github.com/simonll4/e-ovrt-vdp-experimental-setup) las muestra en pantalla.

Cada mensaje de ese WebSocket es binario: cuatro bytes con el largo del encabezado (un entero, con el byte más alto primero), el
encabezado en JSON y la imagen en JPEG, de 960 píxeles de ancho como máximo. El encabezado trae `seq`, `ts`, `width`, `height`,
`mode`, `unit_id` y `detections`, con `label`, `score` y `bbox_norm_xyxy` de cada caja. La imagen viene sin cajas: las dibuja quien
la muestra. Al terminar llega un JSON de tipo `state`. El código de cierre es 4404 si no hay una vista previa abierta y 4503 si no
hay un modelo cargado.

Las cajas de la vista previa son orientativas: el modelo no recibe la imagen preparada igual que en una corrida (acá va sin
las franjas negras), así que pueden diferir. Para comprobar un encuadre, conviene una corrida corta.

## Publicar en el bus

El bus lleva las detecciones a otro programa mientras la corrida avanza; así las recibe el
[plano de control](https://github.com/Pandulc/e-ovrt_control-plane). Está apagado salvo que el pedido lo active:

```json
"bus": {"enabled": true, "wait_for_subscriber_ms": 10000}
```

- Publica en el puerto 5557, con ZeroMQ (biblioteca de mensajería). `endpoint` lo cambia y `hwm` fija cuántos mensajes puede
  tener en espera.
- **Quien lee tiene que estar suscripto antes de que empiece la corrida:** lo publicado antes se pierde. Con
  `wait_for_subscriber_ms`, la corrida lo espera ese tiempo y después arranca igual.
- El bus nunca frena la corrida. Si un mensaje se pierde, la detección está en `detections.jsonl`. Tampoco la frena no poder
  abrir el puerto: si está ocupado, la corrida sigue sin publicar y el motivo queda solo en el registro del servicio.

Cada mensaje trae dos partes: el tema y un sobre en msgpack (un formato binario parecido a JSON).

| Tema | Cuándo sale | Qué trae en `payload` |
|---|---|---|
| `media.detection.v1.<run_id>` | una vez por cuadro procesado | la misma línea que se guardó en `detections.jsonl` |
| `run.lifecycle.v1.<run_id>` | una vez, al terminar la corrida, aunque falle | `event` (`run_finished`), `media_run_id` y `status` (`succeeded`, `stopped` o `failed`) |

El sobre tiene `schema_version` (`bus.envelope.v1`), `topic`, `key`, `seq`, `ts_publish_ms` y `payload`. `seq` empieza en 0 y
avanza de a uno, también cuando un envío se descarta: un salto en la numeración es la señal de que se perdió un mensaje.

Un lector completo, en Python, con `pyzmq` y `msgpack`:

```python
import json, msgpack, zmq

sock = zmq.Context().socket(zmq.SUB)
sock.connect("tcp://localhost:5557")
sock.subscribe("media.detection.v1.")   # las detecciones
sock.subscribe("run.lifecycle.v1.")     # el aviso de cierre

while True:
    tema, sobre = sock.recv_multipart()
    sobre = msgpack.unpackb(sobre)
    dato = json.loads(sobre["payload"])   # payload son los bytes de un JSON
    if tema.startswith(b"run.lifecycle"):
        print("terminó:", dato["status"])
        break
    print(sobre["seq"], dato["unit_id"], [d["label"] for d in dato["detections"]])
```

Hay que arrancarlo antes de pedir la corrida, y el pedido tiene que llevar `wait_for_subscriber_ms`. La corrida espera **dos**
suscripciones, una por tema: con una sola, espera el tiempo completo antes de empezar.

## Evaluar contra un banco de imágenes

Compara las detecciones con las cajas anotadas. Da, por clase, la precisión promedio (AP, con superposición mínima de 0,5) y,
para «persona sin casco» (CR-01), en cuántas de las personas anotadas sin casco el modelo marcó una cabeza descubierta.

- Usa las anotaciones y el evaluador de [e-ovrt_datasets](https://github.com/Pandulc/e-ovrt_datasets), clonado al lado.
- Cuentan solo las imágenes que la corrida procesó.
- Las clases del pedido tienen que llamarse como en el banco: `person`, `helmet`, `vest` y `bare_head`.
- El AP se calcula con 11 puntos (el método de Pascal VOC 2007), no con el de COCO: las dos cifras no se comparan.
- `mAP50` es el promedio simple de las clases que ese conjunto tiene anotadas. Por eso el de una sola fuente no se compara con
  el de otra, ni con el 0,551 de los resultados finales, que junta tres fuentes y, en cada clase, pesa cada una por su cantidad de cajas.

```bash
python -m eovrt_media.tools.evaluate --run runs/<run_id> \
  --bench-coco ../e-ovrt_datasets/datasets/processed/coco/bench/curated/bench_v3.json \
  --person-gt  ../e-ovrt_datasets/datasets/processed/coco/bench/curated/person_gt_bench_obra.json
```

`bench_v3` es el banco vigente. Qué archivo de personas corresponde a cada conjunto está en
[su ficha](https://github.com/Pandulc/e-ovrt_datasets/blob/main/datasets/registry/bench_v3.md). Sin esas dos opciones, el
comando usa el primer banco del proyecto.

Las corridas hechas con los conjuntos `bench_v2_test` y `bench_v2_val` también se evalúan por HTTP, siempre contra ese primer
banco:

```bash
curl -X POST http://localhost:8080/api/runs/<run_id>/evaluate     # evalúa y guarda
curl -s http://localhost:8080/api/runs/<run_id>/evaluate          # vuelve a leer lo guardado
```

Las mediciones finales del proyecto no salen de acá sino de sus pruebas registradas:
[resultados finales](https://github.com/simonll4/e-ovrt-vdp-experimental-setup/blob/main/results/README.md).

## Repartirlo en dos equipos

Un equipo chico, cerca de la cámara, lee y prepara los cuadros; otro, con GPU, detecta y guarda. No pasa por el servicio HTTP:
cada parte se lanza con un archivo de configuración.

```bash
python -m eovrt_media.tools.run_node --role a --config <archivo del nodo A>.yaml
python -m eovrt_media.tools.run_node --role b --config <archivo del nodo B>.yaml
```

Cómo hacerlo con Docker está en [infra/twonode/README.md](../infra/twonode/README.md), y el formato del archivo, en
[configs/README.md](../configs/README.md#el-archivo-de-una-corrida). Los archivos de `infra/twonode/configs/` son para los
contenedores: usan rutas y nombres de equipo que solo existen ahí. Para correr sin Docker hay que escribir uno propio, con
`prompts.set_inline`.

## Ajustes de rendimiento

Los tres primeros se declaran en el catálogo del modelo, `configs/models/<familia>/<variante>.yaml`, y rigen para todas las
corridas del servicio:

| Ajuste | Qué hace |
|---|---|
| `runtime.half_precision` | Calcula en media precisión (fp16). Viene activado y solo actúa con GPU. Puede mover apenas las confianzas: para comparar dos corridas, tiene que ser igual en las dos |
| `runtime.warmup` | Hace una inferencia de prueba al cargar, para que el primer cuadro no tarde de más. Viene activado |
| `image_size` | Lado, en píxeles, de la imagen que recibe el modelo. Menos píxeles es más rápido, y las personas lejanas quedan más chicas |
| `transport.compression` | Entre dos equipos: `codec: jpeg` o `raw`, y `quality` de 1 a 100. En un solo equipo no se comprime nada |

## Otras herramientas

| Comando | Para qué |
|---|---|
| `python scripts/check_oak_d.py <ip>` | Comprobar que la OAK-D responde |
| `python scripts/provision_oak_d.py --ip … --gateway …` | Configurar la red de una OAK-D nueva; se corre desde Windows |
| `make download-prefilter-blob` | Bajar el detector de personas que la OAK-D puede correr adentro de la cámara (experimental, apagado por defecto) |
| `python scripts/probe_rtsp.py --config <archivo>.yaml` | Leer unos cuadros de una cámara IP y medir su cadencia, sin mostrar la clave |
| `python -m eovrt_media.tools.preannotate_video <clip>.mp4 --out <clip>.xml` | Proponer las cajas de un video con Grounding DINO base, para corregirlas a mano en CVAT (herramienta de anotación). Necesita los pesos y los grupos `gpu` y `dev`; usa la GPU, salvo con `--device cpu` |

## Pruebas

```bash
make lint      # revisa el código
make test      # todas las pruebas
```

No usan GPU, cámara ni pesos, pero para que pasen todas hacen falta los tres grupos: `gpu`, `edge` y `dev`. Con la
instalación liviana del README corren, entre otras, las del recorrido completo:
`pytest -q tests/test_pipeline_mock.py tests/test_runs_api.py`.

Las que hablan con una OAK-D de verdad se saltean, salvo que se indique su IP:
`EOVRT_OAK_D_HW_URL=<ip> pytest -q tests/test_oak_d_hw_e2e.py`.

## Si algo no anda

| Qué se ve | Por qué | Qué hacer |
|---|---|---|
| `/readyz` responde 503 con `No module named 'torch'` | Falta PyTorch, que hace falta también con `mock` | Instalar el grupo `gpu` o el PyTorch para CPU |
| `make download-models` no encuentra `hf` | Falta el grupo `gpu` | `pip install -c constraints.txt -e ".[gpu]"` |
| La OAK-D figura como no disponible | Falta el grupo `edge` | `pip install -c constraints.txt -e ".[edge]"` |
| Un pedido responde 409 | Hay otra corrida o una vista previa abierta | Detenerla, o cerrar la vista previa |
| La corrida queda en `failed` sin ningún cuadro | La fuente no entregó nada: carpeta vacía, ruta equivocada o cámara que no responde | Mirar `error` en `summary.json` y, con una cámara, probarla con los comandos de arriba |
