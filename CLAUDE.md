# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Setup
python3.12 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"

# Models
make download-models                            # fetches GDINO tiny+base (revisión del Hub fijada), YOLOE-26 s/m/l/x + mobileclip2_b.ts + yolo26n.pt (release v8.4.0 fijado) — los mismos bytes que se midieron, ver models/README.md (MM-GDINO archivado 2026-08-19, catálogos en configs/_archive/)
make download-prefilter-blob                    # blob de la OAK-D (prefiltro EN-2): blobconverter lo recompila idéntico

# Serve — el media-plane ya NO es un CLI: es un servicio HTTP/WS de un run activo.
# El CLI `eovrt-media` fue eliminado (Task 17); el pipeline se dispara vía la API.
EOVRT_MODEL_REF=mock make serve                 # uvicorn eovrt_media.service.app:create_app en :8080
make smoke                                      # curl a /healthz + /readyz

# Disparar una corrida vía la API (ejemplo mínimo, fuente image_folder + prompts inline)
curl -X POST http://localhost:8080/api/runs \
  -H "Content-Type: application/json" \
  -d '{
        "ingest": {"plugin": "image_folder", "config": {"path": "/path/to/images"}},
        "prompts": {
          "set_inline": {"id": "demo", "classes": [{"id": "person", "phrasings": {"default": ["person"]}}]},
          "active_ids": ["person"]
        }
      }'
# GET  /api/runs/{run_id}            — estado/resumen (incluye bench_split/evaluated)
# WS   /api/runs/{run_id}/stream     — eventos en vivo (detecciones/métricas)
# POST /api/runs/{run_id}/stop       — detener la corrida activa
# POST /api/runs/{run_id}/evaluate   — evaluar un run BENCH terminado (AP@0.5/CR-01/mAP50)
# GET  /api/runs/{run_id}/evaluate   — releer eval_perception.json persistido (404 si no evaluado)
# GET  /api/runs/{run_id}/dropped    — ledger por-frame de descartes (paginado; run sin descartes → 200 vacío)

# Two-node topology (EBE distributed) — se sigue invocando en proceso, no vía CLI:
# runtime/two_node.py:run_node_a() / run_node_b(); ver tests/test_two_node.py.

# Utilidades standalone (ex-subcomandos CLI), invocables como módulos:
# evaluate restringe el person_gt/bench-coco a las imágenes que el run realmente
# procesó por default (restrict_gt_to_detections=True, mismo default que el
# endpoint del servicio) — evita evaluar contra el denominador de otro split/fuente.
python -m eovrt_media.tools.evaluate --run runs/<run_id> [--bench-coco ...] [--person-gt ...]
# bench de referencia: ../e-ovrt_datasets/datasets/processed/coco/bench/curated/bench_v3.json
# (6.477 imgs estratificadas; ver docs/operacion/64 y 66 del repo docs, y
# e-ovrt_datasets/datasets/registry/bench_v3.md)
python -m eovrt_media.tools.inspect_runs inspect runs/<run_id>
python -m eovrt_media.tools.inspect_runs compare runs/          # tabla comparativa
# La campaña de debug two-node-local (tools/debug_run.py + debugging/session.py +
# runtime/two_node_local.py) se ELIMINÓ el 2026-07-18: había quedado muerta tras la
# eliminación del CLI. Su reemplazo es el split dockerizado de infra/twonode/ (Fase 2).
# Las utilidades de diagnóstico de runs siguen: debugging/{analyzer,reporter}.py.

# Test
make test                                       # pytest -q
pytest tests/test_pipeline_mock.py              # single module
pytest -xvs                                     # verbose, stop on first failure

# Lint
make lint                                       # ruff check src tests

# Docker (deploy standalone de este servicio; la plataforma completa vive en
# e-ovrt_experimental-setup/infra/platform/):
cd infra && EOVRT_MODEL_REF=mock docker compose up -d   # imagen: infra/docker/Dockerfile
```

## Architecture

Python pipeline for open-vocabulary object detection (OVD). All behavior is config-driven via YAML; no hardcoded paths or thresholds.

**Config catalogs (dos raíces)**: los **manifiestos de corrida** y los **prompt sets** viven en el repo hermano `e-ovrt_experimental-setup` (`experiments/` y `prompts/`). El media-plane conserva los **catálogos de capacidades** `configs/models/` y `configs/datasets/`. Un manifiesto compone por referencia: `model.ref`/`source.ref` → catálogo del plano (autodescubierto repo-relative; override `EOVRT_MEDIA_CATALOG_ROOT`); `prompts.ref` → `experimental-setup/prompts/<name>.yaml` (raíz del experimento, descubierta subiendo hasta el dir con `prompts/`). Inline fields override catalog values; resolución en `config/loader.py` (`find_plane_catalog_root` + `find_experiment_root`). Los tests usan `tests/fixtures/{runs,prompts}/`. Schemas/PromptPlan/adaptadores y el binding por construcción siguen en el media-plane. Ver `docs/_archive/superpowers/specs/2026-06-27-experimental-setup-config-design.md`.

**Execution path (single-host)**: `POST /api/runs` (`service/routers/runs.py`) → `RunManager` → `runtime/pipeline.py:execute_run()` → producer thread (read → rate-gate → normalize) + consumer thread (inference → postprocess → write), coupled via `MemoryTransportAdapter`. The model is loaded once at service startup (`EOVRT_MODEL_REF`), not per run. The `eovrt-media` CLI no longer exists.

**Execution path (two-node)**: invoked in-process (no CLI) — `runtime/two_node.py:run_node_a()` (ingesta + ZeroMQ REP server) and `run_node_b()` (ZeroMQ REQ client + inference + artifacts); the run config must set `topology.mode: two_node` (loader derives `transport.backend: network`). Transport: `NetworkTransportAdapter` (ZeroMQ REQ/REP, msgpack serialization, heartbeat PUSH/PULL dedicado). Docker packaging of the two-node split lives in `infra/twonode/` (Fase 2, see its README).

**Pre-flight de la corrida (`prepare_run`)**: `execute_run` llama `adapter.prepare_run(plan)`
**antes** de arrancar el thread productor (el binding lazy de prompts —p.ej. `set_classes` de
YOLOE, ~1,1 s— y el autotune CUDA de la primera inferencia del proceso, ~3 s— pagaban su
costo con la fuente ya produciendo, dropeando hasta 50 frames por `queue_full`). La base
(`models/base.py`) implementa el default (inferencia dummy con el plan real, tamaño
`input_spec.target_size`); un adapter solo necesita overridearlo si su binding no pasa por
`predict()`. Ver `docs/operacion/61` del repo `docs` (adenda) para la medición en hardware.

**Key abstractions**:
- `BaseDetectorAdapter` (`models/base.py`) — plugin interface for inference; register new adapters in `models/__init__.py:create_adapter()`; `image_size` (int, opcional en `ModelSection`) ajusta la resolución de letterbox del adapter GDINO (`input_spec` y `predict` consistentes — ver catálogos `configs/models/grounding-dino/gdino-{tiny,base}-560.yaml`, el campeón de selección S1/S2 es `gdino-tiny-560`, doc 64 del repo `docs`). ✎ 2026-10-30: `load()` llama a `restore_decoder_bbox_head` — con `transformers==5.12.1` el checkpoint de `grounding-dino-base` deja la cabeza de cajas del decoder sin cargar (sin aviso); el adaptador la restaura desde el `model.safetensors`. `tiny` no está afectado. Ver `models/README.md`. ✎ 2026-12-06: son seis tensores copiados del archivo publicado (no es entrenamiento); la biblioteca corrigió el defecto en la 5.21.0 (huggingface/transformers#49827, ocho días antes de que se detectara acá; un tercero lo reportó después, #50774) y con esa versión o una posterior la función no copia nada. La versión fijada sigue siendo la 5.12.1.
  ✎ 2026-11-22 — **Límite conocido: la NMS de GDINO no se puede apagar por config.** El adaptador aplica NMS por clase canónica (`_nms_per_canonical`, desde `201615a`, 2026-06-30) con el IoU de `ModelSection.iou_threshold` (`config/schemas.py`, default 0.50, campo compartido con YOLOE, donde es inerte: YOLOE-26 es `end2end` y Ultralytics solo filtra por confianza). ✎ 2026-11-22: **los catálogos YOLOE ya no declaran `iou_threshold`** (perfiles limpios: cada catálogo declara solo lo que actúa); el default 0.50 le sigue llegando a Ultralytics y los perfiles resueltos son idénticos. Ojo: `GET /api/model` informa los cuatro umbrales del esquema para cualquier modelo (en YOLOE también caja/texto; en GDINO también confianza), actúen o no. La consola ya filtra por adaptador (`webconsole/frontend/src/umbrales.ts` en experimental-setup). **PENDIENTE:** que `service/routers/model.py` informe solo los del adaptador; se hace cuando se reconstruya la imagen (repo `docs`, `operacion/146` §1). El adaptador acepta `iou_threshold=None` y en ese caso no suprime, pero el esquema declara `float` y **rechaza `null`** con un error de validación: desde YAML o API solo se cambia el valor, no se apaga. No afectó resultados: ningún catálogo ni corrida pidió apagarla (los catálogos GDINO no declaran el IoU → 0.50 siempre) y un `null` aborta la corrida en vez de cambiarla en silencio. Nunca se midió GDINO sin NMS. Habilitarlo = cambiar el campo a `float | None`; no se hizo para no tocar el servicio después de la campaña de evidencia. Detalle: módulo M2 del manual de teoría, en el repo `docs` (`defensa/teoria/A-fundamentos-de-vision.md`).
  ✎ 2026-11-24 — **`_bind_span` descarta la caja con texto vacío** (antes la ligaba a la 1.ª frase del plan: `"" in t` siempre es verdadero; en `edir_v1` eso es `cr01_neg`). Defecto latente: con caja 0,30 > texto 0,25 solo puede pasar si el máximo cae en `[CLS]`, y en las 322 corridas de GDINO de la campaña hubo 0 (1.660.990 cajas; 322/322 reproducen la evidencia de la Victus). El «~10 %» del doc 141 era un artefacto: con transformers 5.12.1 una imagen sin cajas devuelve `text_labels == ['']`. No cambia ninguna salida y **no obliga a reconstruir la imagen**. Sigue como límite: un texto que junta frases de varias clases va a la primera del plan (0,25 % de las cajas). Detalle: `docs/operacion/datos/barrido-texto-vacio-2026-11/LEEME.md`.
  ✎ 2026-12-08 — **YOLOE (`models/yoloe_adapter.py`): el texto se precalcula, pero no se pliega, y las máscaras se calculan y se descartan.**
  - `set_classes` codifica una vez por vocabulario. La cabeza no queda reparametrizada (`head.is_fused` False; `model.is_fused()` mira Conv+BN y engaña): plegarlo ahorraría 1 a 3 %.
  - Los pesos son de segmentación porque Ultralytics publica YOLOE-26 solo así. La rama de máscaras es el 38 % de las operaciones por cuadro y las cajas salen idénticas sin ella.
  - Decidido (12-08): no se cambia, se declara. No decir «el texto está plegado» ni «decidimos no plegar».
  - YOLOE-26 tiene paper oficial (Jocher et al., 2026, arXiv:2606.03748).
  - Detalle: `models/README.md` y `docs/operacion/datos/plegado-yoloe-2026-12/LEEME.md` §9–§10 del repo `docs`.
- `BaseSource` (`sources/base.py`) — yields `VisualUnit` objects; implementations: `ImageFolderSource`, `VideoFileSource`, `RtspSource` (live RTSP with wall-clock timestamps and reconnect), `OakDSource` (OAK-D Pro PoE via DepthAI, live RGB por IP fija — ver `docs/contexto/oak-d-integration.md`; opcional: prefilter EN-2 on-device y knobs de latencia, spec 2026-07-15, default off)
- `RunContext` (`runtime/run_context.py`) — stateful execution context (run_id, unit counts, timing); owns the output directory
- `RunArtifactWriter` (`sinks/run_artifact_writer.py`) — persists to `runs/<run_id>/`: `detections.jsonl`, `metrics.jsonl`, `errors.jsonl`, `summary.json`, `previews/`

**Ledger de descartes** (spec 2026-07-17-dropped-frames-ledger): `dropped_units.jsonl` registra por-frame cada descarte con identidad completa y `reason` (`rate_gate` intencional vs `queue_full`/`staleness_timeout`/`channel_closed` por sobrecarga), vía callback `on_drop` inyectado al transporte y al productor (`DroppedUnitsSink`, thread-safe, lazy: cero descartes = sin archivo; write tras close es no-op — nunca trunca). `units_dropped` del summary conserva su semántica (solo sobrecarga). **Solo single-host**: en two-node no se escribe (los drops ocurren en Nodo A, sin `run_dir`) y `GET /dropped` devuelve vacío = "no instrumentado", no "cero descartes".

**Bus media→control (ADR-003)**: apagado por default. Con `bus.enabled: true` en la run config —o una sección `"bus"` en el body de `POST /api/runs`— el `BusPublishingArtifactWriter` (`service/bus_writer.py`) decora el `RunArtifactWriter` y publica cada `DetectionEvent` **ya persistido** por un socket ZeroMQ XPUB (`transport/bus.py`), dentro de un envelope msgpack `bus.envelope.v1`, en el topic `media.detection.v1.<run_id>`; al cerrar el run emite `run.lifecycle.v1.<run_id>` con `{event: run_finished, status}`. El `payload` es **byte-idéntico a la línea de `detections.jsonl`** (invariante del test de paridad del control-plane). El bus nunca bloquea ni rompe la corrida: HWM finito, `NOBLOCK`, y **el JSONL es la fuente de verdad**. Un PUB/XPUB dropea en silencio al llenarse el HWM, así que el `seq` monótono del envelope (que se incrementa aunque el envío se descarte) es la única señal de pérdida — la detecta el consumidor. Ver `docs/operacion/37` del repo `docs`.

**Data contracts** (`contracts/`) — Pydantic models flow through the pipeline: `VisualUnit` → `RawDetection` → `Detection` → `DetectionEvent`/`MetricSample` for persistence.

**Error handling**: each pipeline stage catches independently; failures are logged to `errors.jsonl` and execution continues to the next unit.

**Metrics**: sub-stage latency tracked at microsecond granularity via `metrics/timers.py`; aggregated (p95, p99, FPS) in `metrics/collector.py`.

**Instrumentación de `t_capture→alert`** (spec 40 §5.2.4): `metrics.jsonl` trae, por `unit_id` —que es la clave de join con las alertas del control-plane—, `capture_monotonic_ns`, `capture_wallclock_ms` y `g2a_ms` (la compuesta captura → resultado algorítmico, que **cierra al terminar la inferencia**, antes del postproceso). El instante de captura se estampa con un `default_factory` en `VisualUnit`: se evalúa al construirlo, o sea al leer la unidad, y **`normalize_spatial` lo copia explícitamente** — si alguien borra ese copiado, el `NormalizedUnit` lo re-estampa en silencio y el G2A colapsa a cero (hay un test con un `sleep` que lo caza). `summary.json` declara `source_clock` (`wallclock` RTSP / `media` archivo de video / `none` imágenes: decide la aplicabilidad de la métrica aguas abajo) y el bloque `g2a` con percentiles, `warmup_units` excluidas y el presupuesto 50–250 ms. **En two-node `g2a_ms` es `null` por fila** y el bloque sale `not_interpretable / cross_node_monotonic_clock`: los relojes monotónicos de dos hosts no se restan. Ver `docs/operacion/39` del repo `docs`.

## Testing

`MockDetector` (`models/mock_detector.py`) enables full end-to-end pipeline tests without loading real model weights — use it for integration tests. Tests live in `tests/`; fixtures in `tests/conftest.py`.

## Out of scope

This pipeline does not implement: risk rules, alert generation, multi-object tracking (MOT), zones/geofences, control plane logic, UI, or message queues.
