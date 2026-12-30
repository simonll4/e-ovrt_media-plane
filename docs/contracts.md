# Contratos de datos

Qué entrega el plano de medios y qué datos pasan de una etapa a otra. Si querés leer las detecciones desde otro programa, alcanza con la
primera parte.

- [El evento](#el-evento): lo que recibe el resto de la plataforma, campo por campo
- [Cómo sumar un dato al evento](#cómo-sumar-un-dato-al-evento)
- [Métricas, resumen y procedencia](#métricas-resumen-y-procedencia): los otros archivos de una corrida
- [Por dentro](#por-dentro): los objetos que pasan de una etapa a otra

Los pedidos y las respuestas del servicio (`POST /api/runs` y el WebSocket `/api/runs/{id}/stream`), que son los que usa la consola web,
están en [usage.md](usage.md).

## El evento

`DetectionEvent`, versión `media.detection.v1`, es lo que recibe el resto de la plataforma: uno por imagen o por cuadro,
el mismo en `detections.jsonl` y en el bus. Este es real: un video propio, en el cuadro en que se confirmó una alerta de
falta de casco (prueba [ALR-01](https://github.com/simonll4/e-ovrt-vdp-experimental-setup/blob/main/results/gen2/ALR-01/README.md)).
El casco que detecta está sobre un escritorio, no en la cabeza de la persona:

```json
{
  "schema_version": "media.detection.v1",
  "event_type": "detection_event",
  "run_id": "run_20261030_025718_dbe_grounding_dino_927391",
  "unit_id": "frame_000229",
  "source": {"source_id": "a_p1_c02", "source_type": "video_frame", "frame_index": 229,
             "timestamp_ms": 7633.33, "width": 1920, "height": 1080},
  "model": {"name": "grounding_dino", "model_id": "IDEA-Research/grounding-dino-tiny", "device": "cuda"},
  "prompts": {"prompt_set_id": "cr01_cr02_v2_short"},
  "detections": [
    {"detection_id": "det_000001", "label": "person", "prompt_id": "person", "source_prompt": "person",
     "confidence": 0.88, "bbox_xyxy": [1239.8, 149.8, 1503.2, 861.9],
     "bbox_norm_xyxy": [0.6457, 0.1387, 0.7829, 0.7981], "area_px": 187612.4, "model_name": "grounding_dino"},
    {"detection_id": "det_000002", "label": "vest", "prompt_id": "vest", "source_prompt": "vest",
     "confidence": 0.8755, "bbox_xyxy": [1286.5, 235.3, 1459.3, 487.0],
     "bbox_norm_xyxy": [0.67, 0.2179, 0.76, 0.4509], "area_px": 43490.1, "model_name": "grounding_dino"},
    {"detection_id": "det_000003", "label": "helmet", "prompt_id": "helmet", "source_prompt": "helmet",
     "confidence": 0.456, "bbox_xyxy": [1519.0, 432.5, 1648.1, 521.3],
     "bbox_norm_xyxy": [0.7911, 0.4005, 0.8584, 0.4827], "area_px": 11463.6, "model_name": "grounding_dino"}
  ],
  "timing": {"normalize_ms": 3.91, "inference_ms": 131.27, "postprocess_ms": 0.14, "write_ms": 0.0, "total_ms": 131.43}
}
```

El evento dice qué se vio, nunca si hay una infracción. `detection_id` numera las cajas de ese cuadro: no dice quién es quién
de un cuadro al siguiente.

La línea está completa: no se recortó ningún campo. Qué es cada uno:

| Campo | ¿Está siempre? | Qué es |
|---|---|---|
| `schema_version` · `event_type` | Sí | El formato y su versión |
| `run_id` · `unit_id` | Sí | La corrida y el cuadro. Con los dos se busca lo mismo en `metrics.jsonl` y en las alertas |
| `source.source_id` | Sí | El nombre de la cámara o del video. Con una carpeta, el de cada imagen |
| `source.source_type` | Sí | `video_frame`, un cuadro de un video o de una cámara, o `image`, una imagen suelta |
| `source.frame_index` | No, con imágenes sueltas | El número de cuadro |
| `source.timestamp_ms` | No, con imágenes sueltas | Cuándo fue, en milisegundos. Con un video, la posición; con una cámara, la hora, contada desde 1970 |
| `source.width` · `source.height` | Sí | El tamaño original del cuadro, en píxeles |
| `model.name` · `model.model_id` · `model.device` | Sí, salvo `model_id`, si el modelo no tiene | Qué modelo detectó, y en qué dispositivo |
| `prompts.prompt_set_id` | Sí | El conjunto de palabras que se pidió |
| `detections` | Sí. Vacía si no se vio nada | Una entrada por objeto |
| `timing.*` | Sí | Milisegundos de cada etapa de ese cuadro. `total_ms` es inferencia más postproceso, y `write_ms` hoy sale siempre en cero |

Y en cada objeto de `detections`:

| Campo | ¿Está siempre? | Qué es |
|---|---|---|
| `detection_id` | Sí | El número de la caja dentro de ese cuadro |
| `label` | Sí | Qué es: el `canonical` de la clase que se pidió o, si no se define, su `id`. Por ejemplo, `helmet` |
| `prompt_id` · `source_prompt` | Sí | La frase que la encontró: su identificador y su texto |
| `confidence` | Sí | El puntaje del modelo, de 0 a 1. No es una probabilidad |
| `bbox_xyxy` | Sí | La caja, en píxeles del cuadro original: izquierda, arriba, derecha, abajo |
| `bbox_norm_xyxy` | Sí | La misma caja, de 0 a 1 |
| `area_px` · `model_name` | Sí | La superficie de la caja y el modelo que la dio |
| `track_id` | No: este servicio no la escribe | Quién es, de un cuadro a otro, dentro del video. La agrega el plano de control. No dice quién es la persona |
| `strategy` · `condition_id` | Solo si el conjunto de palabras los declara | Para frases que describen la infracción misma: cómo se la busca y qué regla la usa |

Un campo sin valor no se escribe: no aparece como `null`.

### Cómo sumar un dato al evento

Un dato de cada objeto, por ejemplo los puntos del cuerpo, se agrega en tres pasos, dentro de `src/eovrt_media/`:

1. **Declararlo.** Un campo opcional, con `None` por defecto, en `RawDetection` (lo que devuelve el modelo) y en `Detection` (lo
   que se guarda). Los dos están en `contracts/detection.py`.
2. **Calcularlo.** Lo completa el adaptador del modelo, en `models/`, tanto en `forward` como en `predict`.
3. **Copiarlo.** `DetectionNormalizer`, en `postprocessing/detection_normalizer.py`, arma cada `Detection` campo por campo: hay
   que sumar el nuevo. Si son coordenadas, ahí también se llevan al tamaño original, como se hace con la caja.

Si falta el tercer paso, el campo queda vacío y no se escribe, sin ningún aviso.

Un dato del cuadro entero va en `DetectionEvent`, en `contracts/events.py`, y se completa donde se arma el evento, en
`runtime/pipeline.py`. Si lo entrega la fuente, tiene que llegar hasta ahí: se declara en `VisualUnit` y en `NormalizedUnit`, y se
copia de uno a otro en `normalize_spatial` (`preprocessing/normalizer.py`); para dos equipos, también en
`transport/serialization.py`.

La versión sigue siendo `media.detection.v1`, y quien lee un evento con un campo que no conoce lo ignora: no hay que actualizar
todos los servicios a la vez. Así, como campo opcional, entró la identidad de cada persona: `track_id` está en el contrato, este
servicio lo deja vacío y lo completa el plano de control cuando la corrida lo pide. Velocidad, dirección, puntos del cuerpo o
máscaras entrarían de la misma manera; hoy no están implementadas.

Con esos pasos, el dato queda en `detections.jsonl` y en el bus. Para que una regla lo use y la alerta lo lleve, hay que declararlo también
en el [plano de control](https://github.com/Pandulc/e-ovrt_control-plane/blob/main/docs/contracts.md#cómo-usar-un-dato-nuevo-del-evento), y en la [distribución](https://github.com/simonll4/e-ovrt-vdp-alert-distribution/blob/main/docs/04-contratos-y-artefactos.md#cómo-sumar-un-dato-al-aviso) si tiene que salir en el aviso.

## Métricas, resumen y procedencia

| Contrato / archivo | Versión | Contenido relevante |
|---|---|---|
| `MetricSample` / `metrics.jsonl` | `media.metric.v2` | Latencia total, de inferencia y de normalización; G2A (de la lectura del cuadro al resultado del modelo) y, con la OAK-D, tiempo de la cámara al equipo; FPS, detecciones y memoria GPU. |
| `RunSummary` / `summary.json` | `media.summary.v2` | Conteos, avg/p50/p95/p99, FPS, descartes, backpressure, bloque `g2a` y `run_descriptor`. |
| `RunDescriptor` | embebido | Escenario, topología, transporte, rate control, fuente, modelo, prompts, dispositivo y, si no corre en Docker, versión del código. |
| `run_provenance.json` | JSON | Dataset, vista, split, vocabulario y fingerprint SHA-256 de la fuente. |

El fingerprint se calcula sobre el listado ordenado de archivos directos de la fuente, usando
nombre y tamaño. Es coherente con `ImageFolderSource`, que no recorre subdirectorios. Con un video o una cámara no hay
fingerprint ni conjunto; con una carpeta pedida por `path`, hay fingerprint pero no conjunto. De dónde salió el material está
siempre en `source`, dentro de `effective_config.yaml`.

`code_version` sale de git. En Docker el código no trae su repositorio, así que queda vacía: conviene anotar aparte con qué imagen
se corrió (`docker image inspect --format '{{.Id}}' eovrt/media-plane:latest`).

### Los campos que conviene conocer

| Archivo | Campo | Qué es |
|---|---|---|
| `summary.json` | `status`, `stop_cause`, `error` | Cómo terminó y por qué ([los estados](usage.md#seguirla-detenerla-y-borrarla)) |
| | `units_processed`, `units_failed`, `units_dropped` | Cuadros con resultado, errores al leer o procesar, y cuadros descartados porque no se llegó a procesarlos. Los que saltea `stride` no cuentan como descartados. Una imagen que no se pudo abrir no se cuenta: solo queda en el registro del servicio |
| | `fps_effective` | Cuadros procesados sobre la duración **entera** de la corrida, con la preparación y el cierre. En vivo da menos que la cadencia real |
| | `avg_`, `p50_`, `p95_` y `p99_latency_ms` | Desde que el cuadro sale de la cola hasta que queda escrito. No incluye prepararlo ni la espera |
| | `g2a` | Desde que se lee el cuadro hasta el resultado del modelo, con la preparación y la espera en la cola. No incluye el filtrado posterior, la escritura ni el bus ([por qué](architecture.md#las-etapas)) |
| | `g2a.p95_within_budget` | Si el p95 del G2A queda en 250 ms o menos (`budget_max_ms`). Es una referencia interna, sin la captura: no dice si se cumplió la estimación del informe, que va de la captura al resultado |
| | `backpressure_wait_ms` | Cuánto esperó la lectura, en total, porque la cola estaba llena |
| | `scenario` | Por HTTP dice siempre `DBE`. Para saber si fue en vivo, mirar `source_clock`: `wallclock` es una cámara |
| | `run_descriptor`, `max_queue_size` | La cola que se usa con archivos (8). Con una cámara, la cola es `buffer_size` (2), que está en `effective_config.yaml` |
| `metrics.jsonl` | `capture_wallclock_ms` | La hora en que se leyó el cuadro |
| | `latency_total_ms` | Inferencia y postproceso. La que suma la preparación y la espera es `g2a_ms` |
| | `fps_effective` | 1.000 dividido por `latency_total_ms` de ese cuadro: el ritmo que daría ese tiempo, no el que hubo |
| | `source_path` | El nombre de la fuente, el mismo `source_id` del evento |
| `errors.jsonl` | `stage`, `unit_id`, `message` | En qué etapa falló, en qué cuadro y por qué |
| `dropped_units.jsonl` | `reason` | `rate_gate`, salteado por `stride`; `queue_full` o `staleness_timeout`, por sobrecarga; `channel_closed`, al cerrar |

**Cuántos cuadros por segundo procesa en vivo:** la cantidad de líneas de `metrics.jsonl` menos una, dividida por los segundos
entre el primer y el último `capture_wallclock_ms`. Así están calculados los FPS efectivos de los resultados finales.

Tres campos existen en el formato y hoy salen siempre en cero: `timing.write_ms` del evento, `dropped_units` de `metrics.jsonl` y
`max_staleness_observed_ms` de `summary.json`.

## Por dentro

Los objetos se implementan con Pydantic v2, salvo `RawDetection` y `ResizeTransform`, que son dataclasses.

```
VisualUnit → NormalizedUnit → RawDetection[] → Detection[] → DetectionEvent
```

`VisualUnit` describe la fuente. `NormalizedUnit` es la unidad que cruza el canal entre
productor y consumidor. Las cajas crudas están en el espacio del modelo y se reproyectan
al tamaño original antes de persistirse como `Detection`.

### `VisualUnit`

| Campo | Tipo | Descripción |
|---|---|---|
| `run_id` | `str \| None` | Corrida propietaria, si ya fue asignada. |
| `unit_id` | `str` | Identificador único de imagen o frame. |
| `source_id` | `str \| None` | Nombre de la fuente. Si no se declara, es el final de la ruta o de la URL: con una cámara IP [puede llevar la clave](usage.md#la-fuente). |
| `source_type` | `str` | `image` o `video_frame`. |
| `frame_index` | `int \| None` | Número de cuadro en el video. Con una cámara, su orden, desde 0, entre los que entregó desde que arrancó la corrida. |
| `timestamp_ms` | `float \| None` | Timestamp de la unidad. |
| `source_clock` | `str` | Qué reloj marca `timestamp_ms`: `wallclock` (cámara), `media` (archivo de video) o `none` (imágenes). |
| `capture_monotonic_ns`, `capture_wallclock_ms` | `int`, `float` | Instante en que el proceso leyó la unidad. De ahí sale el G2A. |
| `capture_to_host_ms` | `float \| None` | Tiempo entre la captura en la cámara y la llegada al equipo. Solo lo informa la OAK-D. |
| `width`, `height` | `int` | Dimensiones originales. |
| `path` / `source_path` | `str \| None` | Ruta de la fuente; se mantienen sincronizadas. |
| `pixel_data` | `numpy.ndarray \| None` | El cuadro ya decodificado, con un video o una cámara. |

### `NormalizedUnit` y transformación espacial

| Campo | Tipo | Descripción |
|---|---|---|
| Metadata | campos de `VisualUnit` | Identidad y referencia temporal conservadas. |
| `orig_width`, `orig_height` | `int` | Tamaño antes del resize. |
| `payload` | `numpy.ndarray` | Píxeles RGB normalizados espacialmente. |
| `payload_format` | `uint8_rgb \| fp32 \| fp16` | Los tres formatos están implementados; FP16 se normaliza a `[0, 1]` y conserva `float16` en el wire raw. |
| `target_size` | `tuple[int, int]` | Alto y ancho del payload. |
| `transform` | `ResizeTransform` | Escalas y padding para volver del espacio modelo al original. |

`ResizeTransform.project_to_original()` aplica la inversa de resize/letterbox a una caja
`[x1, y1, x2, y2]`. `END` es el centinela de cierre del canal.

### Canal de transporte

```python
class TransportAdapter:
    def offer(self, unit: NormalizedUnit) -> None: ...
    def request(self, **kwargs) -> NormalizedUnit | type[END]: ...
    def close(self) -> None: ...
```

Los backends `memory` y `network` implementan esta interfaz. En red, los datos usan
ZeroMQ REQ/REP y la liveness usa un canal PUSH/PULL dedicado. El wire raw soporta
`uint8_rgb`, `fp32` y `fp16`; JPEG sólo codifica payloads `uint8_rgb`.

### De la caja del modelo a la detección

`RawDetection` contiene la respuesta del adaptador, que ya ligó cada caja a su clase (`label`) y a la
palabra que la pidió (`prompt_id`). `DetectionNormalizer` conserva esos dos campos: filtra por
confianza y por área, reproyecta con `ResizeTransform` y calcula `bbox_norm_xyxy`.

### Convenciones de las cajas

- `bbox_xyxy`: píxeles originales, `[x1, y1, x2, y2]`.
- `bbox_norm_xyxy`: mismas coordenadas normalizadas a `[0, 1]`.
- `confidence`: valor entre 0 y 1.
