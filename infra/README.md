# Infra — servicio media-plane (deploy standalone)

Imagen y compose para desplegar **solo este servicio** (una instancia). La plataforma
completa (consola + fleet de modelos) vive en `e-ovrt_experimental-setup/infra/platform/`.

## Build + run

```bash
cd infra
docker compose build                                  # imagen eovrt/media-plane:latest
EOVRT_MODEL_REF=mock docker compose up -d             # o grounding-dino/gdino-tiny, yoloe/yoloe-26s, ...
curl -s http://localhost:8080/readyz                  # {"status":"ready","model":"..."}
```

**Antes de levantarlo, dos cosas:**

- **Borra corridas viejas.** Usa la carpeta `runs/` de este repositorio y elimina las de más de 30 días y, si las que quedan pasan
  de 20 GB, las más viejas. Lo hace al arrancar y después una vez por hora; no pregunta ni las guarda en otro lado. Para
  conservarlas, copiarlas antes o subir los topes:
  `EOVRT_RUNS_MAX_AGE_DAYS=3650 EOVRT_RUNS_MAX_TOTAL_GB=1000 EOVRT_MODEL_REF=… docker compose up -d`.
- **El modelo y esos topes se eligen en el comando**, como en el ejemplo, o en un archivo `.env` dentro de `infra/`. Los que estén en
  el `.env` de la raíz no tienen efecto acá: sin otra indicación levanta `mock`, que inventa las detecciones. `/readyz` dice cuál
  quedó cargado.

Requisitos: pesos descargados en `../models/` (`make download-models`), repo
`e-ovrt_datasets` como hermano (para datasets/GT del BENCH), y para modelos GPU el
runtime NVIDIA (`nvidia-container-toolkit`). En host sin GPU, comentar el bloque
`deploy.resources` (solo `mock` tiene sentido ahí; `device: auto` cae a cpu solo).

**Codificador de texto de YOLOE** (`mobileclip2_b.ts`): `make download-models` lo deja
en `models/yoloe/original/`, y el compose lo monta desde ahí (`/app/mobileclip2_b.ts:ro`)
para que el contenedor no lo vuelva a bajar. Si el archivo no está, Docker crea una
carpeta vacía con ese nombre y YOLOE falla al cargar: bajarlo antes, o comentar ese
volumen (con Grounding DINO y con `mock` no se usa).

## Smoke

```bash
curl -s -X POST http://localhost:8080/api/runs -H 'Content-Type: application/json' -d '{
  "ingest": {"plugin": "image_folder", "config": {"dataset": "demo_v2"}},
  "prompts": {"set_inline": {"id": "smoke", "classes": [{"id": "person", "phrasings": {"default": ["person"]}}]},
               "active_ids": null},
  "run": {"max_units": 3}
}'
# esperar succeeded:
curl -s http://localhost:8080/api/runs/<run_id>
```

Cambiar de modelo = `docker compose down` + `up` con otro `EOVRT_MODEL_REF`: el modelo
se carga una vez, al arrancar, y no se cambia con el servicio en marcha.
