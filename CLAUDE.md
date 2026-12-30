# CLAUDE.md

Instrucciones para Claude Code, el asistente de programación con inteligencia artificial que se usó en este repositorio. Es público a
propósito: muestra con qué reglas trabajó. Para entender el servicio conviene empezar por el [README](README.md).

## Qué es

Un servicio HTTP que detecta objetos en imágenes o video con modelos de vocabulario abierto: se le dice en palabras qué buscar y entrega
cajas con un puntaje. No decide infracciones, no genera alertas, no sigue personas de un cuadro a otro y no tiene interfaz. De eso se ocupan los
otros repositorios de [E-OVRT-VDP](https://github.com/simonll4/e-ovrt-vdp).

## Comandos

```bash
python3.12 -m venv .venv && source .venv/bin/activate
pip install -c constraints.txt -e ".[gpu,edge,dev]"     # las versiones con que se midió

make test                            # sin GPU, cámara ni pesos
make lint
pytest tests/test_pipeline_mock.py   # un solo archivo

EOVRT_MODEL_REF=mock make serve      # modelo simulado, en :8080
make smoke                           # /healthz y /readyz
make download-models                 # unos 4 GB, con versión fijada
```

Cómo pedir una corrida, seguirla y evaluarla está en [docs/usage.md](docs/usage.md).

## Dónde está cada cosa

| Tema | Página |
|---|---|
| Las piezas del código y cómo agregar un modelo | [docs/architecture.md](docs/architecture.md) |
| Los eventos y cómo sumar un campo | [docs/contracts.md](docs/contracts.md) |
| Qué está hecho y qué límites tiene | [docs/implementation-status.md](docs/implementation-status.md) |
| Versiones, huellas y defectos conocidos de cada modelo | [models/README.md](models/README.md) |
| Repartirlo en dos equipos | [infra/twonode/README.md](infra/twonode/README.md) |

El recorrido de una corrida: `service/routers/runs.py` → `RunManager` → `runtime/pipeline.py:execute_run()`, con un hilo que lee y otro que
detecta. Los catálogos de modelos y de datos están en `configs/`; las palabras que se buscan (`prompts/`) y las corridas (`experiments/`), en
[`e-ovrt-vdp-experimental-setup`](https://github.com/simonll4/e-ovrt-vdp-experimental-setup).

## Reglas al cambiar el código

- **Todo sale de la configuración.** Ni rutas ni umbrales escritos en el código.
- **Un modelo nuevo es un adaptador:** una clase que hereda de `BaseDetectorAdapter` y se registra en `create_adapter()`. El resto no se toca.
- **El contrato solo crece.** Un campo nuevo del evento es opcional; no se renombra ni se borra ninguno.
- **El archivo manda.** Lo que sale por el bus tiene que ser, byte por byte, la línea ya escrita en `detections.jsonl`; el plano de control lo
  comprueba con una prueba. El bus nunca frena una corrida, y un mensaje perdido se nota por el salto en `seq`.
- **Un error en un cuadro no corta la corrida:** se anota en `errors.jsonl` y se sigue.
- **La hora de lectura viaja con el cuadro.** `normalize_spatial` la copia a mano; si se pierde esa copia, la latencia G2A da cero sin avisar.
- **El modelo se prepara antes de leer** (`prepare_run`). Sin eso, una cámara pierde decenas de cuadros mientras arranca.
- **Pruebas primero con `mock`,** que recorre todo sin pesos.

## Qué no tocar sin pensarlo

- **`constraints.txt`.** La versión de `transformers` cambia lo que Grounding DINO devuelve, y los resultados publicados son de la fijada. Por
  un defecto de esa versión, el adaptador completa los pesos del modelo base (`restore_decoder_bbox_head`).
- **`configs/models/grounding-dino/gdino-tiny-560.yaml` y los Dockerfile.** Las pruebas publicadas citan su huella.
- **Los límites conocidos de Grounding DINO y YOLOE.** Están declarados en [docs/implementation-status.md](docs/implementation-status.md#límites-conocidos);
  corregirlos cambia las detecciones y obliga a medir de nuevo.

Las referencias a «doc N», «spec N» o a una ADR de tres cifras en los comentarios son del cuaderno interno del equipo, que no se publica.
Qué quiere decir cada una está en [docs/README.md](docs/README.md#códigos-que-aparecen-en-los-comentarios-del-código).
