# Arquitectura del plano de medios

## Qué es

El plano de medios es el componente de E-OVRT-VDP que **mira**: toma imágenes, videos o una cámara y devuelve, cuadro por
cuadro, qué objetos encontró un modelo, dónde están y con qué confianza. No decide si hay una infracción ni emite alertas.
Eso lo hace el [plano de control](https://github.com/Pandulc/e-ovrt_control-plane), que lee lo que este servicio entrega.

## Cómo se ejecuta

Es un **servicio HTTP y WebSocket** (FastAPI). Carga un modelo al arrancar (el que nombra `EOVRT_MODEL_REF`), mantiene una
corrida activa por vez y la lanza con `POST /api/runs`. Las herramientas que no necesitan el servicio levantado se corren
como módulos (`python -m eovrt_media.tools.<nombre>`).

Se puede usar de cuatro maneras, que combinan qué se mira y dónde corre:

| | Un equipo | Dos equipos |
|---|---|---|
| **Archivos (DBE)** | carpeta de imágenes o video, con el modelo en la misma máquina | un equipo lee y prepara los cuadros; el otro, con GPU, detecta |
| **En vivo (EBE)** | cámara IP (RTSP) u OAK-D | lo mismo, con la cámara conectada al primer equipo |

En un equipo, las dos mitades del proceso se comunican por memoria; en dos, por la red, con ZeroMQ. El reparto en dos
equipos con Docker está en [`infra/twonode/`](../infra/twonode/README.md). Qué está implementado, con qué límites, en
[implementation-status.md](implementation-status.md).

El cliente habitual es la consola web, que vive en
[`e-ovrt-vdp-experimental-setup`](https://github.com/simonll4/e-ovrt-vdp-experimental-setup/tree/main/webconsole): lanza corridas
con `POST /api/runs` y las sigue por el WebSocket `/api/runs/{id}/stream`. Los pedidos y las respuestas están en
[usage.md](usage.md); el diseño original del servicio, en
[2026-07-01-media-plane-service-design.md](_archive/superpowers/specs/2026-07-01-media-plane-service-design.md).

## Qué entra y qué sale

### Entrada

- **Fuente**: carpeta de imágenes, video, cámara IP (RTSP) u OAK-D Pro PoE. Va en el pedido, como
  `ingest: {plugin, config}`.
- **Palabras que se buscan** (*prompts*): por ejemplo, «person», «helmet» y «vest». Van escritas dentro del pedido
  (`prompts.set_inline`). En un archivo de corrida, que usan los dos equipos, también se las puede nombrar por referencia
  (`prompts.ref`).
- **Parámetros de la corrida**: cada cuántos cuadros se procesa uno (`run.stride`), cuántos como máximo (`run.max_units`) y
  qué se guarda. **El modelo no va en el pedido**: es el que se cargó al arrancar.

### Salida

Una carpeta `runs/<run_id>/` con:

- **`detections.jsonl`**: una línea por cuadro procesado, con todas sus detecciones. Es la fuente de verdad de la corrida.
- **`metrics.jsonl`**: los tiempos de cada cuadro.
- **`summary.json`**: el resumen de la corrida (tiempos, conteos, errores y cuadros descartados).
- **`previews/`**: los cuadros con las cajas dibujadas.
- **`effective_config.yaml`**: la configuración completa que se usó, con los valores por defecto ya resueltos.
- **`run_provenance.json`** y **`run_manifest.json`**: la huella de la carpeta de imágenes, si la fuente es una carpeta; la lista
  de archivos que dejó la corrida y, si no corre en Docker, con qué versión del código.

Si la corrida lo pide, cada evento se publica además en un bus de mensajes, que es como lo recibe el plano de control en
vivo.

## Las etapas

```
Pedido (POST /api/runs) o archivo de corrida
    ↓
Fuente (ImageFolderSource | VideoFileSource | RtspSource | OakDSource)
    ↓
VisualUnit: un cuadro y su identidad
    ↓
Productor: RateGate → normalize_spatial → NormalizedUnit → TransportAdapter.offer()
                                                   │
                  memory (un equipo) | network (dos equipos, ZeroMQ)
                                                   │
Consumidor: TransportAdapter.request() → adaptador del modelo → RawDetection
    ↓
DetectionNormalizer: filtra y lleva las cajas al tamaño original → Detection
    ↓
Archivos de la corrida y, si se pidió, el bus
```

El productor lee y prepara; el consumidor detecta y guarda. Van en hilos distintos (o en equipos distintos) para que una
cámara no tenga que esperar al modelo. Los objetos que pasan de una etapa a otra están en [contracts.md](contracts.md).

**Los cuadros por segundo no dicen cuánto tarda cada uno**, porque entre los dos hilos hay una cola:

- Con archivos entran ocho cuadros y, si se llena, la lectura espera. No se pierde ninguno, pero cada uno puede esperar mucho
  más de lo que tarda el modelo.
- Con una cámara entran dos y, si llega otro, se descarta el más viejo. El atraso no crece, y la sobrecarga se ve en
  `units_dropped`.

El G2A arranca al leer el cuadro, así que cuenta esa espera; la cadencia se mide aparte ([más abajo](#las-piezas-del-código)).
Termina cuando `forward()` devuelve las detecciones, con los umbrales y la supresión de duplicados del modelo adentro. El
`DetectionNormalizer`, la escritura y el bus quedan afuera: el G2A mide lo que cuesta detectar en un cuadro, y las reglas corren en
otro servicio y deciden sobre varios segundos. En la bibliografía, *Glass-to-Algorithm* es otra cosa: del lente a que la imagen queda
lista para el algoritmo ([Bachhuber et al., 2018](https://doi.org/10.1109/TMM.2017.2726189)).

Para que no se forme cola, la cámara tiene que entregar menos cuadros por segundo de los que el modelo puede procesar.

## Con qué se ejecuta

| Paso | Con qué | Dónde |
|---|---|---|
| Traer el cuadro de una OAK-D | DepthAI, con su protocolo, XLink, sobre TCP. Llega sin comprimir: no hay nada que decodificar | CPU |
| Traer el cuadro de una cámara IP o de un video | OpenCV con FFmpeg, decodificación por software. La cámara IP, por RTSP, con RTP dentro de la misma conexión TCP | CPU |
| Preparar la imagen | OpenCV, NumPy y PyTorch | CPU |
| Detectar | PyTorch con CUDA, en media precisión y de a un cuadro: `transformers` para Grounding DINO, `ultralytics` para YOLOE | GPU |

**Los pesos son los publicados y no se tocan.** `make download-models` los baja con la versión fijada, y sus huellas se pueden
[comprobar](../models/README.md#descarga). Lo que elige el proyecto está en `configs/models/` y en la configuración de cada corrida: las
palabras que se buscan, el tamaño de la imagen, los umbrales, cómo se quitan las cajas repetidas y la precisión. Hay un arreglo en la carga de
Grounding DINO base, porque la biblioteca fijada deja afuera una parte del archivo
([cuál](../models/README.md#origen-de-cada-checkpoint)).

**No se exportan ni se compilan.** No se usó ONNX, ONNX Runtime, TensorRT, `torch.compile`, NVDEC ni DeepStream: ningún resultado publicado
incluye esas mejoras, y cuánto darían no se midió. Las versiones están en [`constraints.txt`](../constraints.txt).

**Por qué PyTorch y no un motor compilado, como TensorRT.** Se consideró en julio, antes de los resultados finales, y quedó afuera:

- Es otra implementación del mismo modelo: puede detectar distinto, y antes de usarla hay que volver a medir.
- Exportar Grounding DINO lleva más trabajo, porque el texto y la imagen se cruzan adentro del modelo. Hay rutas publicadas; acá no se
  probaron.
- YOLOE se exporta fácil, pero el archivo queda con las palabras fijas. Con PyTorch se cambian de una corrida a otra sin preparar nada.

El costo está a la vista: con la cámara a 15 cuadros por segundo, Grounding DINO tiny procesa 5,7 y YOLOE-26s, los 15
([la prueba](https://github.com/simonll4/e-ovrt-vdp-experimental-setup/blob/main/results/gen2/RT-05/README.md)). Para acelerar la
plataforma, el modelo es el primer lugar donde mirar, y un motor nuevo entra como [otro adaptador](#agregar-un-modelo).

**Por qué OpenCV con FFmpeg y no NVDEC,** el decodificador de la placa. OpenCV hace falta igual, para preparar la imagen, y con la misma llamada
lee un archivo y una cámara IP. Trae FFmpeg adentro, que descomprime un cuadro de 1080p en 2 a 4 ms (en una PC de 16 núcleos lógicos), mientras que
Grounding DINO tarda unos 150. No se comparó con otras bibliotecas, y NVDEC no se probó: con la OAK-D no hay nada que descomprimir, y el OpenCV que
se instala con `pip` no lo trae. Con la cámara IP en vivo, leer así agrega una demora fija ([cuánto es y cómo evitarla](usage.md#la-fuente)).

La OAK-D también sabe comprimir, y para detectar no se usa: a 960×540 y 5 cuadros por segundo son 31 Mbit/s, que el cable
lleva de sobra, y con esa cámara no se midió cuánto perdería el detector
([más detalle](contexto/oak-d-integration.md#por-qué-los-cuadros-van-sin-comprimir)). La cámara IP no da a elegir: entrega H.264.

## Las piezas del código

Un pedido entra por `service/routers/runs.py`; `RunManager` arma la configuración y lanza `execute_run`, en
`runtime/pipeline.py`. Ahí cada cuadro recorre siempre el mismo camino, venga de una carpeta, de un video o de una cámara:

```text
ImageFolderSource · VideoFileSource · RtspSource · OakDSource   leen un cuadro: VisualUnit, con la hora de lectura
  → RateGate                 deja pasar uno de cada N, si se pidió stride
  → normalize_spatial        lo lleva al tamaño del modelo: NormalizedUnit
  → MemoryTransportAdapter   la cola entre el hilo que lee y el que detecta
  → adaptador del modelo     forward() detecta: una lista de RawDetection
  → DetectionNormalizer      filtra y vuelve al tamaño original: Detection
  → DetectionEvent · MetricSample
  → RunArtifactWriter        los escribe; después salen por el WebSocket y, si se pidió, por el bus
  → RunSummary               cierra la corrida
```

La primera mitad es `run_producer_loop` y la segunda, `run_consumer_loop`. En dos equipos, `runtime/two_node.py` pone una mitad en
cada uno y la cola es `NetworkTransportAdapter`. El modelo aparece en una sola pieza, el adaptador: por eso se puede cambiar sin
tocar las demás.

Cada corrida deja con qué responder:

| Si querés medir… | Mirá |
|---|---|
| Cuánto pasa desde que se lee un cuadro hasta que hay resultado (G2A) | `g2a_ms` en `metrics.jsonl` y el bloque `g2a` de `summary.json` |
| Cuánto tarda el cuadro en llegar desde la cámara | `capture_to_host_ms` en `metrics.jsonl`, solo con la OAK-D |
| Qué etapa tarda | `timing` en cada línea de `detections.jsonl` |
| Cuántos cuadros por segundo procesa en vivo | `capture_wallclock_ms` de la primera y la última línea de `metrics.jsonl`; `fps_effective` no sirve para eso ([por qué](contracts.md#los-campos-que-conviene-conocer)) |
| Cuántos cuadros se descartaron por no llegar a procesarlos | `units_dropped` en `summary.json` y, uno por uno, `dropped_units.jsonl`; solo en un equipo |
| Cuánta memoria de GPU usó | `gpu_memory_peak_mb` en `summary.json`: el máximo que PyTorch ocupó con sus datos |
| Qué tan bien detecta | `eval_perception.json`, después de [evaluar la corrida](usage.md#evaluar-contra-un-banco-de-imágenes) |
| Qué falló | `errors.jsonl`, y `error` en `summary.json`. Una imagen que no se pudo abrir, solo en el registro del servicio |
| Con qué valores corrió | `effective_config.yaml` |

| En `src/eovrt_media/` | Qué hace |
|---|---|
| `service/` | La API HTTP, los WebSocket, la vista previa y el borrado de corridas viejas |
| `config/` | El esquema de una corrida, los catálogos y las palabras (`PromptPlan`) |
| `contracts/` | Los objetos que pasan de una pieza a otra |
| `sources/` | Las cuatro fuentes |
| `preprocessing/` · `postprocessing/` | Llevar el cuadro al tamaño del modelo · filtrar las cajas y volver al original |
| `models/` | Un adaptador por familia de modelos |
| `transport/` | La cola en memoria, la red entre dos equipos y el bus |
| `runtime/` | El recorrido completo, en uno o en dos equipos |
| `sinks/` | Los archivos de la corrida |
| `metrics/` | Los tiempos, el G2A y la memoria de GPU |
| `evaluation/` · `tools/` · `debugging/` | Comparar con la referencia · los comandos de terminal · diagnóstico de corridas |

## Por qué se empezó por los archivos

El escenario sobre archivos (DBE, *Dataset-Based Evaluation*) deja afuera el ruido de la red y de las cámaras. Permite
repetir una corrida y obtener lo mismo, comparar modelos sobre el mismo material y probar palabras y umbrales rápido. Está
en [ADR-0002](decisions/ADR-0002-dbe-first.md).

## Por qué hay adaptadores

Cada familia de modelos tiene su propia manera de cargarse y de recibir las palabras. El adaptador esconde esa diferencia:

- todos implementan la misma interfaz (`BaseDetectorAdapter`);
- cada uno declara qué entrada necesita (`ModelInputSpec`) y recibe los cuadros ya preparados;
- cambiar de modelo es cambiar un archivo de configuración, no el código.

Está en [ADR-0003](decisions/ADR-0003-model-adapters.md).

### Agregar un modelo

**Otra variante de una familia que ya está**, o los mismos modelos con pesos ajustados: un archivo nuevo en
`configs/models/<familia>/`, con dónde están los pesos y sus umbrales. No se toca el código.

**Una familia nueva:**

1. Escribir su adaptador en `src/eovrt_media/models/`, a partir de `BaseDetectorAdapter`. Son cuatro partes: `load` carga los
   pesos, `input_spec` dice qué tamaño de imagen necesita, y `forward` y `predict` detectan, una sobre los cuadros de una corrida y
   la otra sobre una imagen suelta. Las dos devuelven lo mismo: por cada objeto, su clase, su confianza y su caja (`RawDetection`).
   - Las cajas de `forward` van en píxeles de la imagen que recibió, con las franjas incluidas: `DetectionNormalizer` las lleva al
     cuadro original.
   - Las palabras llegan en un `PromptPlan`. De la palabra que originó cada caja se copian `canonical` a `label` y `prompt_id` a
     `prompt_id`. `PROMPT_BACKEND` dice qué entrada de `phrasings` lee esa familia; sin definirla, `default`.
   - Los pesos se cargan en `load`, no al construir el adaptador: en dos equipos, el primero lo construye sin PyTorch.
2. Darle un nombre en `create_adapter`, en `src/eovrt_media/models/__init__.py`.
3. Sumar su archivo en `configs/models/`, con ese nombre en `adapter`. Si necesita un parámetro que los otros no tienen, se agrega
   a `ModelSection`, en `src/eovrt_media/config/schemas.py`, y se le pasa al adaptador en `create_adapter`: si no, no le llega.
4. Arrancarlo: `EOVRT_MODEL_REF=<familia>/<nombre del archivo> make serve`.

Lo que sigue no cambia: las reglas, el seguimiento de personas, los avisos y la evaluación reciben el mismo
[evento](contracts.md#el-evento), venga del modelo que venga. `mock_detector.py` es el adaptador más corto y sirve de
ejemplo.

## Qué queda fuera de este repositorio

- **Las condiciones de riesgo, las alertas, la persistencia en el tiempo y la identidad de cada persona entre cuadros**:
  [`e-ovrt_control-plane`](https://github.com/Pandulc/e-ovrt_control-plane).
- **El aviso de cada alerta por MQTT**:
  [`e-ovrt-vdp-alert-distribution`](https://github.com/simonll4/e-ovrt-vdp-alert-distribution).
- **La consola web, los experimentos y los resultados**:
  [`e-ovrt-vdp-experimental-setup`](https://github.com/simonll4/e-ovrt-vdp-experimental-setup).
- **El ajuste fino de modelos**: se hace fuera; acá solo se catalogan los pesos que resultan, en
  `models/<familia>/finetuned/`, con su archivo en `configs/models/`.
- **Las métricas de seguimiento de objetos (MOT) y las reglas sobre zonas de la obra**: la plataforma no las implementa.
