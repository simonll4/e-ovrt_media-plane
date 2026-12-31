# Qué está implementado y qué límites tiene

Describe el código como está hoy. Cómo se usa cada cosa está en [usage.md](usage.md); cómo se conectan las partes, en
[architecture.md](architecture.md), y por qué se eligió este despliegue, en
[las topologías](contexto/topologias-despliegue-dbe-ebe.md).

## El servicio

| Parte | Cómo se comporta |
|---|---|
| Corridas (`POST`, `GET` y `DELETE /api/runs`, `POST /api/runs/{id}/stop`) | Una actividad por vez, corrida o vista previa: el segundo pedido da 409. Un `model` en el pedido da 422, porque el modelo es el que se cargó al arrancar |
| Estado (`/healthz`, `/readyz`, `GET /api/model`) | Mientras el modelo carga, el servicio todavía no atiende y la conexión se rechaza. Después `/readyz` da 200, o 503 con el motivo si la carga falló: esperar no alcanza, hay que corregirlo y reiniciar. Para cambiar de modelo también hay que reiniciar |
| Seguimiento en vivo (WebSocket `/api/runs/{id}/stream`) | Avisa detecciones, tiempos, errores y el cambio de estado |
| Lectura de resultados (`/detections`, `/dropped`, `/artifacts/…`) | Por páginas; los archivos se pueden pedir por partes. Una ruta que intenta salir de la carpeta de la corrida da 404 |
| Vista previa (`/api/preview` y su WebSocket) | Muestra la cámara sin crear una corrida, siempre con el cuadro más reciente. Manda la imagen y las cajas por separado; las dibuja la consola |
| Bus de mensajes | Apagado, salvo que la corrida lo pida. Publica cada evento **después** de guardarlo en `detections.jsonl`, y nunca frena la corrida: si el receptor no llega, el mensaje se descarta y queda un salto en la numeración |
| Evaluación (`POST` y `GET /api/runs/{id}/evaluate`) | Solo para las corridas sobre los dos conjuntos del primer banco. Para el banco vigente, `python -m eovrt_media.tools.evaluate` con sus dos archivos ([cómo](usage.md#evaluar-contra-un-banco-de-imágenes)) |
| Catálogos (`/api/catalog/ingest-plugins`, `/api/catalog/datasets`) | Fuentes: carpeta de imágenes, video, cámara IP (RTSP) y OAK-D. La OAK-D figura como no disponible si falta su biblioteca |

## Qué se puede leer y dónde puede correr

| Combinación | Con qué |
|---|---|
| Archivos, en un equipo | Carpeta de imágenes o video. Procesa todos los cuadros, en orden, sin descartar |
| En vivo, en un equipo | Cámara IP u OAK-D. Conserva los cuadros más recientes y descarta los que no llega a procesar |
| Archivos o en vivo, en dos equipos | El primero lee y prepara; el segundo, con GPU, detecta y guarda. Por la red, con ZeroMQ: el puerto 5555 lleva los cuadros y el 5556, una señal de vida. Con Docker, en [`infra/twonode/`](../infra/twonode/README.md) |

La OAK-D puede además filtrar en la propia cámara los cuadros donde no ve personas, antes de mandarlos (en el informe,
«preselección en el borde» o «EN-2»). Es experimental: se probó un solo día, viene apagado y ningún resultado lo usa
([qué hace, cómo se activa y qué se probó](contexto/oak-d-integration.md#prefilter-en-2-y-latencia)).

## Cómo corre por dentro

En un equipo, dos hilos unidos por una cola en memoria:

```
Fuente → RateGate → normalize_spatial → NormalizedUnit
              (hilo productor)        │
                              MemoryTransportAdapter
                                      │
                              forward() → postproceso → archivos
                              (hilo consumidor)
```

En dos equipos, dos procesos unidos por la red:

```
Equipo A: Fuente → RateGate → normalize_spatial → NetworkTransportAdapter (responde cuadros, 5555)
                                                              │
Equipo B:                                         NetworkTransportAdapter (pide cuadros) → forward() → archivos
                                                              │
Equipo A:                                         recibe la señal de vida ←── la manda B (5556)
```

1. Antes de que la fuente empiece, el servicio prepara el modelo con las palabras de la corrida (`prepare_run`) y hace una
   inferencia de prueba. Sin ese paso, una cámara perdía decenas de cuadros mientras el modelo arrancaba.
2. El productor lee, aplica `stride` (`RateGate`) y prepara cada cuadro: lo lleva al tamaño del modelo sin deformarlo y
   guarda la cuenta para volver al tamaño original.
3. El consumidor pide un cuadro, detecta, lleva las cajas al tamaño original y escribe los archivos. Un error en un cuadro se
   anota en `errors.jsonl` y sigue con el siguiente.
4. Cuando la fuente se agota o alguien pide detener la corrida, se vacía la cola y se cierra. En dos equipos, si uno deja de
   dar señales, el otro corta.

## Cómo se elige cada comportamiento

- El tipo de fuente decide si es de archivo (`pulleable`) o en vivo (`live`), y eso decide la política: `deterministic`
  procesa todo; `bounded_freshness` conserva lo más reciente y cuenta lo que descarta en `units_dropped`.
- `topology.mode` decide el transporte: `single_host` usa memoria; `two_node`, la red.
- El formato en que viajan los cuadros (`payload_format`) es `uint8_rgb`, `fp32` o `fp16`. JPEG solo comprime `uint8_rgb`.
- `image_size`, en el catálogo de Grounding DINO, es el lado en píxeles de la imagen que recibe el modelo. Hay variantes de
  560 y de 800. `gdino-tiny-560` es el perfil operativo del proyecto, el que se usa salvo que se diga otra cosa.
- `source.warmup_frames` vale solo en fuentes en vivo.

Los archivos que deja cada corrida están en [usage.md](usage.md#leer-los-resultados) y sus campos, en
[contracts.md](contracts.md).

## Límites conocidos

**De las corridas**

- Las corridas pedidas por HTTP dicen siempre `scenario: DBE`, también con una cámara. Para saber si una fue en vivo hay que
  mirar `source_type` o `source_clock` en `summary.json`.
- El aviso de cierre del bus puede no coincidir con `summary.json`, que es el que vale. Si la corrida no procesó ningún cuadro, el
  resumen dice `failed` y el bus, `succeeded`; si se cortó por falta de avance, el resumen dice `failed` y el bus, `stopped`.
- Una fuente que se corta después del primer cuadro deja la corrida en `succeeded`, con lo que se alcanzó a procesar
  ([cómo darse cuenta](usage.md#seguirla-detenerla-y-borrarla)).
- Con una cámara IP, el decodificador retiene varios cuadros antes de entregar el primero, y el G2A no lo ve. Los resultados publicados con
  esa cámara lo tienen, y lo dicen ([cuánto es y cómo evitarlo](usage.md#la-fuente)).
- En dos equipos, los errores de la fuente y de la preparación de los cuadros no llegan a los archivos de la corrida: una cámara
  que no responde puede dejar `succeeded` con cero cuadros. En un solo equipo esa corrida queda en `failed`.
- En dos equipos no se registran los cuadros descartados (`/dropped` vacío significa «no se midió», no «no hubo»), el G2A
  sale como no interpretable, porque los relojes de los dos equipos no se comparan, y los contadores del filtro de la OAK-D
  no llegan al resumen.

**De la entrada del modelo**

- Cada cuadro se centra en un lienzo cuadrado con franjas negras. Grounding DINO no recibe una máscara que le diga qué parte
  es relleno, así que las franjas entran como parte de la imagen. No se midió cuánto influye.
- La imagen se achica con interpolación bilineal, sin filtro previo. De un video Full HD llevado a 560 px se usa cerca de un
  tercio de los píxeles. El procesador de referencia de Grounding DINO sí filtra. No se midió cuánto influye.

**De los modelos**

- En Grounding DINO, si el texto que el modelo asocia a una caja junta palabras de dos clases, la caja va a la primera de la
  lista de palabras. Con las palabras sueltas que usa el proyecto es raro; con frases largas, frecuente.
- En Grounding DINO, la supresión de cajas repetidas (NMS) se puede ajustar por configuración, pero no apagar.
- Con YOLOE, si una corrida pide las mismas palabras que la anterior pero en otro orden, la biblioteca conserva el orden
  anterior y las etiquetas salen cambiadas, sin aviso. Hay que mantener siempre el mismo orden, o reiniciar el servicio.
  Ninguna prueba de los resultados finales cambió el orden.
- `GET /api/model` informa los cuatro umbrales del esquema para cualquier modelo, aunque no todos actúen: Grounding DINO usa
  el de caja, el de texto y el de superposición (para la NMS); YOLOE-26, solo el de confianza.
- Lo que se sabe de cada modelo (versiones fijadas, un defecto corregido de la biblioteca y el costo de las máscaras de
  YOLOE) está en [models/README.md](../models/README.md).

## Cómo se comprueba

```bash
make test      # todas las pruebas, sin GPU, cámara ni pesos
make lint      # revisa el código
```

La comprobación con la cámara OAK-D está en [su página](contexto/oak-d-integration.md); la del reparto en dos equipos, en
[`infra/twonode/`](../infra/twonode/README.md#registro-de-la-verificación-2026-07-06).
