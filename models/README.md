# Models

Este directorio contiene los **pesos** de los modelos. El **catálogo** que los
describe (adapter, rutas, umbrales por defecto) vive en `configs/models/` —
las configs de run referencian entradas del catálogo, nunca rutas de pesos
directamente.

## Descarga

Hace falta un entorno de Python 3.11 o 3.12 con las dependencias de los modelos, que ocupa unos 6 GB. Los pesos son otros 4. Desde la raíz del
repositorio:

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -c constraints.txt -e ".[gpu]"
make download-models          # o, directamente, ./scripts/download_models.sh
```

Para comprobar que son los archivos con que se midió, con el repositorio de experimentos al lado:

```bash
sha256sum -c --ignore-missing --quiet ../e-ovrt_experimental-setup/experiments/evidencia/INT-03/modelos.sha256
```

## Estructura

```
models/
├── grounding-dino/
│   ├── original/
│   │   ├── grounding-dino-tiny/    # IDEA-Research/grounding-dino-tiny
│   │   └── grounding-dino-base/    # IDEA-Research/grounding-dino-base
│   └── finetuned/                  # un subdirectorio por finetune: <tag>/
├── mm-grounding-dino/              # ARCHIVADO 2026-08-19 — ver nota más abajo
│   ├── original/
│   │   ├── mm_grounding_dino_tiny_o365v1_goldg_v3det/
│   │   ├── mm_grounding_dino_base_all/
│   │   └── mm_grounding_dino_large_all/
│   └── finetuned/
└── yoloe/
    ├── original/
    │   ├── yoloe-26s-seg.pt        # YOLOE small segmentation
    │   ├── yoloe-26m-seg.pt        # YOLOE medium segmentation
    │   ├── yoloe-26l-seg.pt        # YOLOE large segmentation
    │   └── yoloe-26x-seg.pt        # YOLOE xlarge segmentation
    └── finetuned/                  # un subdirectorio por finetune: <tag>/
```

## Origen de cada checkpoint

Pesos originales descargados de fuentes oficiales (la misma información vive
en el campo `source` de cada entrada de `configs/models/`):

| Checkpoint | Tamaño | Fuente oficial | Licencia |
| --- | --- | --- | --- |
| `yoloe/original/yoloe-26s-seg.pt` | 30 MB | [Ultralytics assets v8.4.0](https://github.com/ultralytics/assets/releases/download/v8.4.0/yoloe-26s-seg.pt) | AGPL-3.0 |
| `yoloe/original/yoloe-26m-seg.pt` | 68 MB | [Ultralytics assets v8.4.0](https://github.com/ultralytics/assets/releases/download/v8.4.0/yoloe-26m-seg.pt) | AGPL-3.0 |
| `yoloe/original/yoloe-26l-seg.pt` | 76 MB | [Ultralytics assets v8.4.0](https://github.com/ultralytics/assets/releases/download/v8.4.0/yoloe-26l-seg.pt) | AGPL-3.0 |
| `yoloe/original/yoloe-26x-seg.pt` | 164 MB | [Ultralytics assets v8.4.0](https://github.com/ultralytics/assets/releases/download/v8.4.0/yoloe-26x-seg.pt) | AGPL-3.0 |
| `yoloe/original/mobileclip2_b.ts` | 242 MB | [Ultralytics assets v8.4.0](https://github.com/ultralytics/assets/releases/download/v8.4.0/mobileclip2_b.ts) | AGPL-3.0 |
| `yoloe/original/yolo26n.pt` | 5 MB | [Ultralytics assets v8.4.0](https://github.com/ultralytics/assets/releases/download/v8.4.0/yolo26n.pt) | AGPL-3.0 |
| `grounding-dino/original/grounding-dino-tiny/` | 689 MB | [HF: IDEA-Research/grounding-dino-tiny](https://huggingface.co/IDEA-Research/grounding-dino-tiny), revisión `a2bb814dd30d776dcf7e30523b00659f4f141c71` | Apache-2.0 |
| `grounding-dino/original/grounding-dino-base/` | 933 MB | [HF: IDEA-Research/grounding-dino-base](https://huggingface.co/IDEA-Research/grounding-dino-base), revisión `12bdfa3120f3e7ec7b434d90674b3396eccf88eb` | Apache-2.0 |
| `edge/person-detection-retail-0013_6shave.blob` | 2 MB | Open Model Zoo, compilado con `blobconverter` (`make download-prefilter-blob`) | Apache-2.0 |
| `yoloe/finetuned/t1/best.pt`, `t2/best.pt` | 20 / 28 MB | checkpoints propios (jobs 1167640 y 1167982 del clúster): `4-fine-tuning/checkpoints.zip` del paquete de evidencia, `finetuned/full-<job>/weights/best.pt` | — |
| `mm-grounding-dino/original/mm_grounding_dino_tiny_o365v1_goldg_v3det/` (archivado) | 692 MB | [HF: openmmlab-community](https://huggingface.co/openmmlab-community/mm_grounding_dino_tiny_o365v1_goldg_v3det) | Apache-2.0 |
| `mm-grounding-dino/original/mm_grounding_dino_base_all/` (archivado) | 936 MB | [HF: openmmlab-community](https://huggingface.co/openmmlab-community/mm_grounding_dino_base_all) | Apache-2.0 |
| `mm-grounding-dino/original/mm_grounding_dino_large_all/` (archivado) | 1376 MB | [HF: openmmlab-community](https://huggingface.co/openmmlab-community/mm_grounding_dino_large_all) | Apache-2.0 |

**Versiones fijadas.** `download_models.sh` baja cada peso en la versión exacta con
que se midió: la revisión del Hub de cada Grounding DINO y el release `v8.4.0` de
`ultralytics/assets` (YOLOE-26, `mobileclip2_b.ts`, `yolo26n.pt`). Verificado el 2026-10-27: las
dos revisiones del Hub son las que tenía `main`; el digest sha256 que publica GitHub para los seis
assets de YOLOE coincide con los pesos en uso; y `blobconverter` vuelve a compilar el blob de la
OAK-D idéntico byte a byte. Los checkpoints del ajuste fino no se descargan de ningún lado: se
copian del paquete de evidencia (job 1167640 → `t1/`, job 1167982 → `t2/`). Ninguno de los dos se adoptó: no
pasaron todos los criterios fijados antes de evaluarlos. `yolo26n.pt` no es un modelo de la plataforma: lo pide la
biblioteca Ultralytics en su primera corrida.

**Comprobar las huellas.** Las de los pesos en uso (todos menos los archivados de MM-Grounding-DINO) están en `experiments/evidencia/INT-03/modelos.sha256`, en
`e-ovrt_experimental-setup`. Con los dos repositorios uno al lado del otro, desde la raíz de este:

```bash
sha256sum -c ../e-ovrt_experimental-setup/experiments/evidencia/INT-03/modelos.sha256
```

Los que no se hayan descargado figuran como faltantes.

**Cabeza de cajas de `grounding-dino-base`.** El checkpoint del Hub guarda la cabeza compartida del
decoder como `model.decoder.bbox_embed.0.*`; `transformers==5.12.1` (fijado en `constraints.txt`) no mapea ese
nombre y la deja en valores de inicialización sin avisar (`missing_keys` vacío), así que el decoder no refina las
cajas. El adaptador la restaura al cargar (`restore_decoder_bbox_head`, con aviso en el log). `tiny` guarda la
cabeza como `bbox_embed.0.*` y no pasa por ahí. Si `sha256sum -c` de esa lista de huellas dice que el
`model.safetensors` de base no coincide, volver a bajarlo con `make download-models`: un archivo guardado con
`save_pretrained` desde una carga rota conserva la cabeza sin entrenar.

**Qué se restaura, y qué pasó en la biblioteca.** Son seis tensores: los pesos y los sesgos de las
tres capas de la cabeza (`model.decoder.bbox_embed.0.layers.{0,1,2}`). El adaptador los copia del mismo archivo
publicado; no hay entrenamiento. La biblioteca corrigió el defecto en la versión 5.21.0
([huggingface/transformers#49827](https://github.com/huggingface/transformers/pull/49827), integrado el 2026-10-22
y publicado el 2026-10-26), ocho días antes de que se detectara acá con la versión fijada, y un tercero lo reportó
después ([#50774](https://github.com/huggingface/transformers/issues/50774), 2026-11-15). Probado con este archivo:
las versiones 5.0.0, 5.12.1 y 5.20.2 no cargan la cabeza; la 4.57.6 y de la 5.21.0 en adelante, sí, y la 5.21.0
sin tocar da la misma salida que la 5.12.1 con `restore_decoder_bbox_head`. Con una versión ya corregida la función
comprueba que la cabeza coincide con la del archivo y no hace nada. La versión fijada sigue siendo la 5.12.1, que
es con la que se midió.

**Qué cambió en las cifras, y otra diferencia de la misma versión.** Con la cabeza restaurada, el
mAP50 de base en el banco de imágenes quedó igual (0,5249 → 0,5248) y el F1 por episodio en el rodaje pasó de 0,714
a 0,676 (un episodio detectado menos, de 33, y dos falsas alertas más); ninguna conclusión cambió. Aparte, la
5.12.1 procesa distinto las posiciones del texto del prompt en Grounding DINO (tiny y base): la biblioteca lo
corrigió en la 5.23.0 ([#49886](https://github.com/huggingface/transformers/pull/49886)). No es un peso, así que
ninguna huella lo ve, y el adaptador no lo corrige: los resultados del proyecto son los de la versión fijada.

Documentación de referencia: [Ultralytics YOLOE](https://docs.ultralytics.com/models/yoloe/)
y [Transformers Grounding DINO](https://huggingface.co/docs/transformers/model_doc/grounding-dino).

**YOLOE-26: qué corre de cada checkpoint.** Inspección en CPU con `ultralytics` 8.4.86 (la fijada)
y el adaptador real. No cambia ninguna salida ni ningún resultado medido.

- **Solo hay pesos de segmentación.** Ultralytics publica YOLOE-26 únicamente como segmentación de instancias
  (`-seg.pt` y `-seg-pf.pt`), sin un archivo de detección. El adaptador carga ese archivo tal cual. En cada cuadro,
  la cabeza calcula prototipos y coeficientes de máscara, y el predictor arma la máscara de cada detección
  (`_patch_process_mask_for_fp16` existe para que ese paso funcione en media precisión). El adaptador lee solo cajas,
  clases y puntajes.
- **Lo que cuestan las máscaras.** Armado como detector desde los mismos pesos
  (`YOLOE("yoloe-26s.yaml").load("yoloe-26s-seg.pt")`, la receta de la documentación), las cajas, clases y puntajes
  salen idénticos. (La biblioteca borra una detección si su máscara sale vacía; contado en 254 imágenes con la 26s, no borró
  ninguna de 1.223.) Las operaciones por cuadro, a 640, bajan de 35,5 a 21,9 GFLOPs en la 26s y de 316,9 a 197,2 en la
  26x: **la rama de máscaras es el 38 %**. El tiempo en GPU no se midió.
- **Qué implica para la velocidad.** Las cifras de velocidad de YOLOE del proyecto incluyen ese costo. Juega en
  contra de YOLOE frente a Grounding DINO, no a favor.
- **El texto se precalcula, pero no se pliega.** `set_classes` codifica las frases una vez por vocabulario, no por
  cuadro. Pero la cabeza no queda reparametrizada (`head.is_fused` es `False`; `model.is_fused()` da `True` porque
  mira otra cosa, las Conv+BN). Ultralytics pliega el texto al exportar, no al predecir con PyTorch. Plegarlo da el
  mismo resultado y ahorraría el 3,2 % de las operaciones en la 26s y el 1,0 % en la 26x.
- **No se cambia nada.** Ni la rama de máscaras ni el plegado: los cuatro perfiles corren como se publicaron, en
  PyTorch y sin exportar. En un despliegue de producción, YOLOE se armaría como detector y se exportaría.
- **La publicación de YOLOE-26.** El paper oficial es el de YOLO26, de Ultralytics: Jocher et al. (2026),
  [arXiv:2606.03748](https://arxiv.org/abs/2606.03748), §3.6 y suplementos S6 y S7. Trae la receta, los datos
  (Objects365-v1, GQA y Flickr30k, con pseudo-etiquetas de un modelo maestro) y las cifras en LVIS, que son de la
  configuración de detección. El preprint de Sapkota y Karkee ([arXiv:2602.00168](https://arxiv.org/abs/2602.00168))
  es de terceros. El paper original de YOLOE (Wang et al., 2025, [arXiv:2503.07465](https://arxiv.org/abs/2503.07465))
  cubre las variantes sobre YOLOv8 y YOLO11, no YOLOE-26.

**Sobre MM-Grounding-DINO — familia ARCHIVADA (2026-08-19)**: son
re-entrenamientos abiertos de la arquitectura Grounding DINO publicados por
OpenMMLab (proyecto
[MMDetection](https://github.com/open-mmlab/mmdetection/tree/main/configs/mm_grounding_dino),
conversión oficial a transformers en la org `openmmlab-community` del Hub);
usaban el mismo adapter `grounding_dino` (transformers >= 4.50, model_type
`mm-grounding-dino`). Sus catálogos fueron archivados en
`configs/_archive/mm-grounding-dino/` y `scripts/download_models.sh` **ya no
descarga sus pesos**. En la primera selección de modelos,
MM-GDINO-tiny se descartó porque entregaba cajas degeneradas. Esas cajas no eran del
checkpoint, sino del mismo defecto de carga de `transformers` 5.12.1
(#49827): en los tres checkpoints MM-GDINO, las capas 1 a 5 de la cabeza de
cajas del decoder reciben la de la capa 0, sin aviso. Con la 5.21.0 el mismo
archivo da cajas normales. Medida después en `bench_v3` con la carga
corregida (control de desarrollo), ninguna variante supera a
`gdino-tiny-560`; ver la nota del 2026-12-07 en
`e-ovrt_experimental-setup/results/bench_imagenes/index.md`. La familia sigue
archivada: `restore_decoder_bbox_head` restaura solo la cabeza compartida de
`grounding-dino-base` y no corrige estos checkpoints, que tienen una cabeza
por capa. Los pesos que queden en disco
bajo `models/mm-grounding-dino/` son un remanente local.

**Finetunes EPP de terceros**: a la fecha (2026-06) no hay finetunes públicos
de Grounding DINO para EPP/PPE en HF Hub (búsquedas "grounding dino ppe/safety/
helmet" sin resultados verificables). Si aparecen, catalogarlos bajo
`finetuned/<tag>/` previa verificación de licencia y calidad.

Las variantes prompt-free de YOLOE (`yoloe-26*-seg-pf.pt`) existen en la misma
fuente de Ultralytics pero no se descargan: el proyecto prioriza evaluación
open-vocabulary guiada por prompts.

Convención por familia de modelo:

- `original/` — pesos publicados por el proveedor, sin modificar.
- `finetuned/<tag>/` — checkpoints propios. El `<tag>` identifica el
  entrenamiento (p. ej. `mocs-epp-v1`) y debe coincidir con el nombre de su
  entrada en el catálogo: `configs/models/<familia>/<variante>-ft-<tag>.yaml`.

## Alta de un peso nuevo

1. Copiar los pesos a `models/<familia>/{original|finetuned/<tag>}/`.
2. Crear su entrada de catálogo en `configs/models/<familia>/<nombre>.yaml`
   (ver ejemplos existentes: `family`, `variant`, `lineage`, `adapter`,
   ruta de pesos y umbrales por defecto).
3. Arrancar el servicio con ese modelo: `EOVRT_MODEL_REF=<familia>/<nombre> make serve`.

## Notas

- Los pesos **no se versionan** en Git (ver `.gitignore`); solo se versionan
  los archivos de configuración livianos (tokenizer, config.json, etc.).
- **`models/yoloe/original/mobileclip2_b.ts`** es el encoder de texto de los
  prompts de YOLOE. **Lo descarga `download_models.sh`** (es un archivo del
  release v8.4.0 de `ultralytics/assets`). El compose de `infra/` lo monta desde ahí como cache
  (`/app/mobileclip2_b.ts`) para que el contenedor no lo re-descargue: **si el
  archivo no existe en el host, Docker crea una carpeta vacía con ese nombre** y
  YOLOE falla al cargar. Bajarlo antes del primer `up` de cualquier detector, porque todos lo montan.
  Si ya pasó, borrar esa carpeta (`sudo rmdir models/yoloe/original/mobileclip2_b.ts`) y volver a bajar: el
  script solo mira que el nombre exista, así que con la carpeta ahí dice «ya existe» y no lo baja.
