# Despliegue en dos equipos (Nodo A de captura + Nodo B con GPU)

Despliegue con Docker para corridas en vivo repartidas en dos equipos: **Nodo A** (junto
a la cámara, sin GPU: ingesta + control de ritmo + normalización + servidor ZeroMQ) y
**Nodo B** (con GPU: inferencia + postproceso + archivos de resultados). Una corrida por
`up`: los dos contenedores terminan cuando se agota la fuente. No son servicios que
quedan escuchando; eso es [`infra/docker-compose.yml`](../README.md). El Nodo B es el
dueño del `run_id` y de `runs/`.

La comparación con la corrida en un solo proceso, con los dos nodos simulados en una misma
máquina, está en su [registro](../../docs/evaluaciones/2026-06-24-bench-gate-two-node.md):
sin comprimir los cuadros, el mAP fue idéntico; con JPEG de calidad 90 se perdieron
algunos chalecos que estaban al límite del umbral. No hay una prueba registrada con dos
equipos físicos ni con una cámara.

## Qué hace falta

- `e-ovrt_experimental-setup` y `e-ovrt_datasets` clonados al lado de este repositorio: de
  ahí salen las palabras y las imágenes.
- Las imágenes del ejemplo, `construction_site_safety`, descargadas; hace falta una clave de
  Roboflow ([cómo se consiguen](https://github.com/Pandulc/e-ovrt_datasets/blob/main/datasets/scripts/download/README.md)). Para usar
  otras, copiarlas a una carpeta de `e-ovrt_datasets/datasets/raw/` y cambiar `source.path` en
  `two_node_a.yaml` y `two_node_b.yaml`; dentro del contenedor esa carpeta se llama `/datasets`.
- En el equipo del Nodo B, el archivo `mobileclip2_b.ts` en la raíz de este repositorio,
  **antes del primer `up`**: `make download-models` y después
  `cp models/yoloe/original/mobileclip2_b.ts .`. Solo lo usa YOLOE, pero se monta siempre: si
  falta, Docker crea una carpeta vacía con ese nombre. Con `mock` y con Grounding DINO no
  molesta; YOLOE no carga hasta que se la borra y se copia el archivo.

La imagen del Nodo A no usa `constraints.txt`: al construirla de nuevo puede traer versiones
más nuevas de sus dependencias. El modelo corre en el Nodo B, que sí las tiene fijadas.

## Single-host (smoke / demo)

```bash
cd infra/twonode
docker compose build            # eovrt/media-plane-edge + eovrt/media-plane
docker compose up               # corre el run de configs/two_node_{a,b}.yaml
# Nodo B escribe runs/<run_id>/ en el runs/ del repo (montado).
docker compose down
```

Default: `model.ref: mock` + `max_units: 20` (sin GPU; comentar el bloque
`deploy.resources` de node-b si el host no tiene nvidia-container-toolkit).
Para un run real: cambiar `model.ref` a `yoloe/yoloe-26s` en AMBAS configs
(el ref debe coincidir — Nodo A lo usa para el input_spec de normalización).
Quitar también `max_units: 20` del archivo del Nodo A, o la corrida termina a los 20 cuadros.

## Dos hosts (edge + GPU por LAN)

1. Host edge: `docker compose -f docker-compose.node-a.yml up`
2. Host GPU: editar `configs/two_node_b.yaml` → `endpoint: tcp://<ip-edge>:5555`
   y `heartbeat_endpoint: tcp://<ip-edge>:5556`, después
   `docker compose -f docker-compose.node-b.yml up`

## Fallas (comportamiento esperado)

- **Muere el Nodo A a mitad de corrida** → el Nodo B corta con error explícito
  dentro de `transport.request_timeout_ms` (default 10s) y exit != 0. Sin
  reconexión automática: relanzar el run.
- **Muere el Nodo B** → el Nodo A corta por heartbeat timeout
  (`transport.heartbeat_timeout_ms`, default 5s).
- **La fuente falla en el Nodo A** (la cámara no responde o se corta) → depende de cuánto
  tarde el Nodo A en agotar los reintentos. Si es menos que `transport.request_timeout_ms`,
  el Nodo B escribe `"status": "succeeded"`, con `units_processed: 0` o con los cuadros que
  llegaron. Si es más, corta con `failed` y dice que el Nodo A no respondió, aunque siga vivo.
  En los dos casos el motivo real no queda en `errors.jsonl`; con una cámara IP aparece como
  aviso en la salida del Nodo A. Después de cada corrida hay que mirar `units_processed` en
  `summary.json`.

## Fuentes

`image_folder` (dataset montado en `/datasets`), `video_file`, `rtsp` y `oak_d`
(cámara **OAK-D Pro PoE**: `url` = IP fija del dispositivo, nunca autodescubrimiento;
es una fuente en vivo, como `rtsp`). La imagen del Nodo A ya trae `depthai`, del extra
`edge`; ver [oak-d-integration.md](../../docs/contexto/oak-d-integration.md).

## Seguridad (riesgo aceptado)

Los puertos ZeroMQ (5555 datos, 5556 heartbeat) **no tienen autenticación ni
cifrado**: cualquiera con acceso de red puede inyectar frames o consumir el
stream. Aceptado para la LAN de laboratorio del proyecto académico. No publicar
esos puertos fuera de la LAN; revisar esta decisión si el despliegue cambia.

## Registro de la verificación (2026-07-06)

Lo que sigue es lo que se probó ese día, con el modelo simulado (`mock`). No hace falta
para usar el despliegue.

**Imágenes construidas** (`docker compose build`):
- `eovrt/media-plane-edge:latest` — 245MB content size / 970MB disk usage (sin torch, cumple el límite de "no >10GB").
- `eovrt/media-plane:latest` — 4.65GB content size / 13.2GB disk usage (con CUDA/torch; sin límite exigido por el criterio).

**Run mock end-to-end** (`docker compose up --abort-on-container-exit`, `max_units: 20`, dataset `construction_site_safety/valid/images`):
corrido dos veces. Ambas veces Nodo A sirvió las 20 units y salió exit 0; Nodo B
escribió `runs/<run_id>/` con `summary.json` completo (`units_processed: 20`,
`units_failed: 0`, `total_detections: 102`) y `detections.jsonl` con 20 líneas.
En esas dos corridas `summary.json` todavía no traía el campo `status`; hoy lo trae
(ver más abajo).

*Caveat observado*: el exit code de Nodo B fue no determinístico entre corridas
(0 en una, 137/SIGKILL en la otra) aunque el resultado escrito a disco fue
idéntico y correcto en ambos casos. Causa: `--abort-on-container-exit` dispara
en cuanto Nodo A termina (su rol es solo servir frames, termina antes que Nodo B
cierre transporte/artefactos) y envía SIGTERM/SIGKILL a Nodo B sin esperar su
apagado natural — una carrera de docker compose, no un bug del pipeline (los
artefactos siempre se completan antes de que el proceso muera). No bloqueante
para el criterio de la fase; si se quiere un exit code determinístico habría que
desacoplar Nodo A de `abort-on-container-exit` (p.ej. `depends_on` con
`restart: "no"` y esperar solo a Nodo B); no se hizo.

**Caso de falla — matar Nodo A a mitad de corrida** (`max_units: 200` temporal,
114 imágenes disponibles en el dataset montado; `docker compose kill -s SIGKILL node-a`
inmediatamente después de `up -d`, sin esperar):
Nodo B detectó la caída y cortó en ~13s (dentro de `request_timeout_ms=10000` +
margen) con exit code 1 y el mensaje `Nodo A no respondió en 10000 ms — ¿murió el
nodo edge? La corrida se aborta (sin reintento automático).` — **criterio de
aceptación del hardening cumplido**. `max_units` restaurado a 20 en ambos configs
al terminar.

**Run real con GPU (Step 4, opcional)**: no ejecutado — no hay GPU/pesos
disponibles en este entorno.

### La misma prueba, vista desde la consola web (2026-07-06)

Después de tres cambios en el servicio (finalización garantizada de `run_node_b`, `status: running`+`live` en el disk-scan
del servicio, ownership two-node en `reconcile_orphan_runs`), se reconstruyeron
ambas imágenes (`docker compose build`, invalida la capa de `pip install` porque
el Dockerfile copia `src/` antes del `RUN pip install` — ~11min, igual que el
primer build) y se repitieron los tres escenarios contra un servicio media-plane
real (`make serve`, mock) + el BFF de la consola (`eovrt_webconsole`) apuntándole:

- **Run mock end-to-end**: ahora `summary.json` tiene `status: "succeeded"`,
  `error: null` explícitos (antes ausentes). La consola (`GET /api/runs` del BFF)
  lo muestra `succeeded`, `live: false`, `topology: "two_node"`.
- **Caso de falla** (kill `node-a` a mitad de corrida): la consola mostró la
  transición en vivo — `running` (t=2-4s) → `failed` (t=6s) — con
  `summary.error` = `"Nodo A no respondió en 10000 ms — ¿murió el nodo edge? La
  corrida se aborta (sin reintento automático)."`, sin intervención manual.
- **Reconciliación durante un run en vuelo**: se capturó un run two-node recién
  arrancado (directorio con `effective_config.yaml`, sin `summary.json` aún) y se
  pausó el contenedor `node-b` (`docker compose pause`) para congelarlo en ese
  estado sin ambigüedad de timing. Se reinició el servicio media-plane (dispara
  `reconcile_orphan_runs()` en el arranque) — el run siguió sin `summary.json`
  después del restart (prueba directa de que NO fue estampado `interrupted`) y la
  consola lo mostró `running` correctamente. Se despausó `node-b`: el run terminó
  solo, `status: "succeeded"`, `units_processed: 114`.

Los tres escenarios del diseño (en `e-ovrt_experimental-setup`,
`docs/_archive/superpowers/specs/2026-07-06-webconsole-twonode-visibility-design.md`)
quedaron validados de punta a punta (docker →
servicio → BFF de la consola). `max_units` restaurado a 20 en ambos configs;
sin contenedores ni procesos de prueba corriendo al terminar.
