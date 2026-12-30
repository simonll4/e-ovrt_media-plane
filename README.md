# e-ovrt-vdp-media-plane

**El plano de medios: el servicio que mira imágenes o video y detecta personas, cascos y chalecos.**

> Es una parte de **[E-OVRT-VDP](https://github.com/simonll4/e-ovrt-vdp)**, una plataforma experimental que mira video de
> obra y avisa cuando una persona está sin casco o sin chaleco de alta visibilidad.
>
> [Qué es el proyecto](https://github.com/simonll4/e-ovrt-vdp) ·
> [Resultados finales](https://github.com/simonll4/e-ovrt-vdp-experimental-setup/blob/main/results/README.md) ·
> [Levantar la plataforma completa](https://github.com/simonll4/e-ovrt-vdp-experimental-setup/blob/main/infra/platform/README.md) ·
> [El informe](https://github.com/simonll4/e-ovrt-vdp/blob/main/informe/README.md)

Es un servicio HTTP: recibe una carpeta de imágenes, un video, una cámara IP o una OAK-D (cámara), y entrega por cada
cuadro qué vio, dónde y con cuánta confianza, en archivos y, si se le pide, también por un bus de mensajes. El modelo se
carga una vez, al arrancar, y no se entrena para la obra: se le dice en palabras qué buscar, por ejemplo `person`, `helmet`
y `vest`. No decide si hay una infracción, no avisa a nadie y no sigue a una persona de un cuadro al siguiente; de eso se
ocupan los otros repositorios.

Lo que aporta es el servicio, no un modelo: los modelos son publicados por otros y se cambian con un nombre. Con cualquiera de
ellos, el pedido, el formato de salida y las mediciones son los mismos.

## Cómo funciona

```text
imágenes · video · cámara IP · OAK-D
        │  lee cada cuadro y lo lleva al tamaño del modelo
        ▼
  cola: con archivos, la lectura espera; con una cámara, se descarta lo más viejo
        │
        ▼
  modelo cargado al arrancar + palabras del pedido
        │
        ▼
  runs/<run_id>/   ·   WebSocket   ·   bus de mensajes :5557 (opcional)
```

- **Un servicio, un modelo.** Se elige al arrancar, con `EOVRT_MODEL_REF`; el pedido no puede cambiarlo.
- **Una actividad por vez.** Con otra corrida o una vista previa de cámara abierta, el pedido recibe un 409.
- **Las detecciones quedan primero en el archivo.** Cada línea de `detections.jsonl` es un evento `media.detection.v1`; el
  bus publica una copia, y si un mensaje se pierde vale el archivo.

Los modelos que se pueden cargar están en `configs/models/`:

| Familia | Nombre en `EOVRT_MODEL_REF` |
|---|---|
| Grounding DINO, tiny y base, con entrada de 560 o de 800 px | `grounding-dino/gdino-tiny-560`, `…/gdino-base-560`, `…/gdino-tiny`, `…/gdino-base` |
| YOLOE-26, en cuatro tamaños | `yoloe/yoloe-26s`, `…/yoloe-26m`, `…/yoloe-26l`, `…/yoloe-26x` |
| YOLOE-26s ajustado por el proyecto; sus pesos no se descargan con `make download-models` | `yoloe/yoloe-26s-ft-t1`, `…/yoloe-26s-ft-t2` |
| Simulado, para probar sin pesos | `mock` |

`grounding-dino/gdino-tiny-560` es el perfil operativo: el que la plataforma usa por defecto.

## Probarlo

Alcanza con Python 3.11 o 3.12 en Linux o WSL: sin GPU, sin cámara y sin descargar modelos. Se usa un modelo simulado, que
inventa las detecciones y sirve para ver el recorrido completo. PyTorch hace falta igual; el primer `pip` instala su
versión para CPU, mucho más liviana. Si tu equipo tiene otra versión de Python, [`uv`](https://docs.astral.sh/uv/) consigue la que hace falta: en lugar de
`python3 -m venv .venv`, `uv venv --python 3.12 --seed .venv`.

```bash
git clone https://github.com/simonll4/e-ovrt-vdp-media-plane.git e-ovrt_media-plane
cd e-ovrt_media-plane
python3 -m venv .venv && source .venv/bin/activate
pip install torch==2.12.1 torchvision==0.27.1 --index-url https://download.pytorch.org/whl/cpu
pip install -c constraints.txt -e ".[dev]"
EOVRT_MODEL_REF=mock make serve        # queda escuchando en http://localhost:8080
```

En otra terminal, desde la misma carpeta:

```bash
# Una imagen de prueba. También sirve copiar ahí una foto propia, .jpg o .png.
.venv/bin/python -c "from PIL import Image; Image.new('RGB', (640, 480), 'gray').save('data/samples/images/prueba.png')"

curl http://localhost:8080/readyz      # {"status":"ready","model":"mock"}

curl -X POST http://localhost:8080/api/runs -H "Content-Type: application/json" -d '{
  "ingest": {"plugin": "image_folder", "config": {"path": "data/samples/images"}},
  "prompts": {"set_inline": {"id": "demo", "classes": [
    {"id": "person", "phrasings": {"default": ["person"]}},
    {"id": "helmet", "phrasings": {"default": ["helmet"]}},
    {"id": "vest", "phrasings": {"default": ["vest"]}}
  ]}}
}'                                     # {"run_id":"run_..."}
```

Tiene que aparecer la carpeta `runs/<run_id>/`, con un `summary.json` que dice `"status": "succeeded"`, un
`detections.jsonl` con una línea por imagen y, en `previews/`, cada imagen con sus cajas dibujadas. En
`http://localhost:8080/docs` están todas las rutas del servicio, listas para probar desde el navegador.

Para revisar el código y correr las pruebas del recorrido con el modelo simulado:

```bash
make lint
pytest -q tests/test_pipeline_mock.py tests/test_runs_api.py
```

Lo que necesita algo más:

| Si querés… | Hace falta |
|---|---|
| correr todas las pruebas | `pip install -c constraints.txt -e ".[gpu,edge,dev]"` y `make test`; no usan GPU, cámara ni pesos |
| detectar de verdad | Un entorno nuevo, `pip install -c constraints.txt -e ".[gpu,dev]"`, `make download-models` y arrancar con un modelo del catálogo, por ejemplo `EOVRT_MODEL_REF=grounding-dino/gdino-tiny-560 make serve`. Pensado para una GPU NVIDIA; sin ella usa la CPU y tarda mucho más |
| usar una cámara | Una cámara IP con RTSP, o una OAK-D y el extra `edge`: [docs/usage.md](docs/usage.md) |
| medir contra los bancos de imágenes | [e-ovrt_datasets](https://github.com/Pandulc/e-ovrt_datasets) clonado al lado de este repositorio |
| correrlo en Docker, en uno o en dos equipos | [infra/README.md](infra/README.md) |

## Dónde encaja

| Repositorio | Qué hace | Puerto |
|---|---|---|
| [e-ovrt-vdp](https://github.com/simonll4/e-ovrt-vdp) | La portada: qué es el proyecto, cómo funciona y qué resultados dio | — |
| **[e-ovrt-vdp-media-plane](https://github.com/simonll4/e-ovrt-vdp-media-plane)** | **Plano de medios: recibe video o imágenes y detecta personas, cascos y chalecos** ← este repositorio | **`:8080`** |
| [e-ovrt_control-plane](https://github.com/Pandulc/e-ovrt_control-plane) | Plano de control: aplica las reglas y confirma la alerta cuando la falta se sostiene | `:8081` |
| [e-ovrt-vdp-alert-distribution](https://github.com/simonll4/e-ovrt-vdp-alert-distribution) | Distribución: entrega cada alerta confirmada por MQTT | `:8082` |
| [e-ovrt-vdp-experimental-setup](https://github.com/simonll4/e-ovrt-vdp-experimental-setup) | Experimentos, resultados, consola web y despliegue de la plataforma completa | `:8090` |
| [e-ovrt_datasets](https://github.com/Pandulc/e-ovrt_datasets) | Datos: bancos de evaluación, anotaciones de referencia y los scripts que los arman | — |

## Qué hay en cada carpeta

| Carpeta | Qué tiene | Estado |
|---|---|---|
| `src/` | El código del servicio (paquete `eovrt_media`) | vigente |
| `configs/` | Los catálogos: qué modelos y qué conjuntos de imágenes se pueden pedir por su nombre | vigente |
| `models/` | De dónde sale cada modelo y dónde quedan sus pesos, que no se versionan | vigente, salvo `mm-grounding-dino/`: una familia que se probó y no se usa |
| `data/` | Lugar para imágenes y videos de prueba propios; git solo guarda las instrucciones | vigente |
| `tests/` | Las pruebas automáticas | vigente |
| `scripts/` | Preparar el entorno, descargar los modelos y revisar o configurar una cámara | vigente |
| `infra/` | Imagen de Docker y despliegue en uno o en dos equipos | vigente |
| `docs/` | La documentación, con las decisiones y el archivo en listas aparte | vigente |
| `runs/` | Una carpeta por corrida, con sus resultados | se genera al correr |

## Documentación

| Si querés… | Andá a |
|---|---|
| encontrar cualquier documento | [`docs/README.md`](docs/README.md) |
| usar el servicio paso a paso | [Uso](docs/usage.md) |
| entender cómo está hecho por dentro | [Arquitectura](docs/architecture.md) |
| leer las detecciones desde otro programa | [El evento](docs/contracts.md#el-evento) |
| buscar otro objeto | [Las palabras](docs/usage.md#las-palabras) |
| sumar un modelo, de una familia que ya está o de una nueva | [Agregar un modelo](docs/architecture.md#agregar-un-modelo) |
| sumar un dato a cada detección, por ejemplo la velocidad | [Cómo sumar un dato al evento](docs/contracts.md#cómo-sumar-un-dato-al-evento) |
| ver qué se puede cambiar en toda la plataforma | [Qué se puede cambiar, y qué hay que tocar](https://github.com/simonll4/e-ovrt-vdp/blob/main/plataforma/02-arquitectura.md#qué-se-puede-cambiar-y-qué-hay-que-tocar) |

Para leer el código, en este orden:

1. [`service/routers/runs.py`](src/eovrt_media/service/routers/runs.py): por dónde entra un pedido.
2. [`service/run_manager.py`](src/eovrt_media/service/run_manager.py): arma la corrida.
3. [`runtime/pipeline.py`](src/eovrt_media/runtime/pipeline.py): el recorrido completo. `run_producer_loop` lee los cuadros y
   `run_consumer_loop` detecta y guarda.
4. [`models/base.py`](src/eovrt_media/models/base.py) y [`models/grounding_dino_adapter.py`](src/eovrt_media/models/grounding_dino_adapter.py):
   qué se le pide a un modelo, y cómo lo cumple uno.
5. [`postprocessing/detection_normalizer.py`](src/eovrt_media/postprocessing/detection_normalizer.py): de la caja del modelo a la
   detección.
6. [`sinks/run_artifact_writer.py`](src/eovrt_media/sinks/run_artifact_writer.py) y [`service/bus_writer.py`](src/eovrt_media/service/bus_writer.py):
   por dónde sale.

## Licencia

El código y la documentación de este repositorio se distribuyen bajo licencia MIT
(ver [`LICENSE`](LICENSE)).

**Los modelos y sus bibliotecas de inferencia conservan la suya, y no todas son permisivas.**
Grounding DINO se distribuye bajo Apache-2.0, y la biblioteca de inferencia de YOLOE bajo
**AGPL-3.0**: un despliegue derivado que la utilice exige publicar el código bajo la misma
licencia o adquirir una licencia comercial. Los pesos no se versionan en este repositorio; se
descargan de su origen con `make download-models`, y cada uno queda sujeto a los términos de
quien los publica.
