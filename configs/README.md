# Configs

Acá viven los **catálogos** del plano de medios: qué modelos y qué fuentes existen.
Qué se ejecuta y con qué palabras se busca no vive acá: los **archivos de corrida** y
los **conjuntos de palabras** (*prompt sets*) están en el repositorio hermano
[`e-ovrt-vdp-experimental-setup`](https://github.com/simonll4/e-ovrt-vdp-experimental-setup).

El servicio usa estos catálogos en dos momentos: el modelo se elige al arrancar, con
`EOVRT_MODEL_REF`, y una fuente del catálogo se nombra en el pedido, con
`ingest.config.dataset`.

```
configs/
├── models/      # catálogo de modelos: un YAML por variante de pesos
│   ├── mock.yaml
│   ├── yoloe/{yoloe-26s,yoloe-26m,yoloe-26l,yoloe-26x,yoloe-26s-ft-t1,yoloe-26s-ft-t2}.yaml
│   └── grounding-dino/{gdino-tiny,gdino-base,gdino-tiny-560,gdino-base-560}.yaml
│                # gdino-tiny-560 es el perfil operativo de la plataforma: un rol, no «el mejor modelo»
├── datasets/    # catálogo de fuentes: imágenes o video
└── _archive/    # catálogos archivados (mm-grounding-dino, chv, video_sample — ver su README)
```

## El archivo de una corrida

Este formato en YAML lo leen las herramientas que corren sin el servicio: el despliegue
en [dos equipos](../infra/twonode/README.md) y la prueba de una cámara IP
(`scripts/probe_rtsp.py`). **No es el cuerpo de `POST /api/runs`**: ese está en la
[guía de uso](../docs/usage.md#disparar-una-corrida).

```yaml
run:
  scenario: DBE                # corrida sobre archivos; EBE = corrida en vivo
  name: dbe_mock

source:
  ref: demo_v2                 # → configs/datasets/demo_v2.yaml

model:
  ref: yoloe/yoloe-26s         # → configs/models/yoloe/yoloe-26s.yaml
  device: cuda                 # override puntual sobre el catálogo
  confidence_threshold: 0.15

prompts:
  ref: cr01_cr02_v2_short      # → prompts/cr01_cr02_v2_short.yaml, si este archivo está dentro de e-ovrt_experimental-setup
  # o inline, sin repo hermano (mismo esquema que un prompt set versionado):
  # set_inline:
  #   id: demo
  #   classes:
  #     - {id: person, phrasings: {default: [person]}}
  #     - {id: helmet, phrasings: {default: [helmet]}}
  #     - {id: vest,   phrasings: {default: [vest]}}
  active_ids: [person, helmet, vest]

postprocess:                   # secciones opcionales: defaults razonables
  min_confidence: 0.15
```

Reglas de resolución:

- `model.ref` y `source.ref` se buscan en esta carpeta (`configs/`). Si el archivo de corrida está
  dentro de otra carpeta llamada `configs`, se buscan en esa; se corrige con
  `EOVRT_MEDIA_CATALOG_ROOT=configs`.
- `prompts.ref` se busca en la carpeta `prompts/` más cercana, subiendo desde donde está el archivo
  de corrida, y después en `prompts/` dentro del catálogo, que este repositorio no trae y los
  contenedores montan. Por eso, para usar los conjuntos de `e-ovrt_experimental-setup`, el archivo
  tiene que estar guardado dentro de ese repositorio. En cualquier otro lugar, escribir las palabras
  con `prompts.set_inline` o dar la ruta con `prompts.file`.
- Un campo declarado en el archivo **pisa** el del catálogo.
- Secciones omitidas (`rate_control`, `transport`, `topology`, `postprocess`, `outputs`, `logging`) toman
  los defaults definidos en `src/eovrt_media/config/schemas.py`.
- `sampling` no es válido: usar `rate_control.stride` y `run.max_units`.
- También se puede escribir todo inline, sin refs. La configuración resuelta queda en
  `effective_config.yaml`, en la carpeta de cada corrida.

## Configuración de despliegue

```yaml
run:
  scenario: DBE
  max_units: null

rate_control:
  policy: deterministic     # deterministic | bounded_freshness
  stride: 1                 # solo deterministic
  max_queue_size: 8         # solo deterministic

transport:
  backend: memory           # memory y network (ZeroMQ) implementados
  payload_format: uint8_rgb # uint8_rgb, fp32 y fp16 implementados

  # Campos requeridos cuando backend=network (dos nodos):
  # endpoint: "tcp://0.0.0.0:5555"          # bind del productor / connect del consumidor
  # heartbeat_endpoint: "tcp://0.0.0.0:5556" # canal PUSH/PULL de liveness (obligatorio)
  # heartbeat_interval_ms: 1000              # cadencia de pulso del consumidor (ms)
  # heartbeat_timeout_ms: 5000              # umbral de liveness del productor (ms)
  # compression:
  #   codec: jpeg   # jpeg | raw (jpeg solo para payload_format=uint8_rgb)
  #   quality: 90   # calidad JPEG 1-100

topology:
  mode: single_host         # single_host y two_node implementados
```

Los defaults se derivan antes de validar: una fuente `pulleable` (archivos) usa
`deterministic`, una `live` (cámaras) usa `bounded_freshness`; `single_host` usa `memory`
y `two_node` usa `network`.

Las entradas de `datasets/` incluyen `dataset_id`, `view`, `split`, `vocabulary` y
`kind`; esos campos se persisten en `run_provenance.json`.

## Catálogos

**`models/<familia>/<variante>.yaml`** — describe un peso concreto: `family`,
`variant`, `lineage` (`original` | `finetuned`), `adapter`, ruta de pesos y
umbrales por defecto. Los pesos en sí viven en
`models/<familia>/{original,finetuned/<tag>}/` (ver [models/README.md](../models/README.md)).
Convención de nombre para finetunes: `<variante>-ft-<tag>.yaml`.

Qué umbral actúa depende de la familia:

| Umbral | Grounding DINO | YOLOE-26 | Si no se declara |
|---|---|---|---|
| `box_threshold` | confianza mínima de la caja | no actúa | 0,35 (el perfil operativo declara 0,30) |
| `text_threshold` | confianza mínima de cada palabra que se le asigna a la caja | no actúa | 0,25 |
| `iou_threshold` | superposición desde la que dos cajas de la misma clase cuentan como una | no actúa | 0,50 |
| `confidence_threshold` | no actúa | confianza mínima | 0,25 |

Después, para todos los modelos, `postprocess` descarta las cajas con confianza menor a 0,25 o con menos
de 100 píxeles de superficie en el cuadro original. En un pedido por HTTP esos dos valores no se pueden
cambiar: bajar el umbral del modelo a menos de 0,25 no agrega cajas.

`gdino-tiny-560.yaml` conserva sus comentarios de la etapa de desarrollo, porque la demo comprueba que el archivo no
cambió. Dos quedaron viejos: el perfil ya se midió con el vocabulario completo, sobre 6.477 imágenes (mAP50 0,551, prueba
IMG-01), y lo que se ahorra de latencia frente a 800 px es un 24 %, no un 40 %. A igual umbral, 560 y 800 px empatan en
imágenes (0,508 y 0,511, IMG-04): se eligió 560 por la latencia.

**`datasets/<nombre>.yaml`** — una fuente de datos: `type`
(`image_folder` | `video_file` | `rtsp` | `oak_d`), `path` y opcionales.
`rtsp` y `oak_d` son fuentes en vivo (política `bounded_freshness`); `oak_d` requiere
el SDK DepthAI, del extra `edge`, y `url` = IP fija de la cámara, y admite
`resolution`/`fps`/`orientation`
(ver [oak-d-integration.md](../docs/contexto/oak-d-integration.md)).

Los **conjuntos de palabras** versionados (`id` y una lista de `classes` con sus frases)
NO son un catálogo del plano: viven en `e-ovrt_experimental-setup/prompts/<nombre>.yaml`.
En un archivo de corrida se nombran con `prompts.ref`; en el pedido a la API van
completos, en `prompts.set_inline`. Versionar cambios de vocabulario como un set nuevo
(`*_v2`), nunca editar un set ya usado por una corrida registrada.

## Ejecutar una corrida

- **Con el servicio**: `POST /api/runs`, ver la [guía de uso](../docs/usage.md#disparar-una-corrida).
- **Con un archivo de corrida, en dos equipos**:
  `python -m eovrt_media.tools.run_node --role {a|b} --config <archivo>.yaml`, ver
  [infra/twonode/](../infra/twonode/README.md).
