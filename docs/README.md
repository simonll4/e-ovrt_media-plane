# Documentación del plano de medios

Qué hace este repositorio y cómo probarlo está en el [README](../README.md). Acá está el resto, en tres listas: cómo
funciona hoy, por qué se decidió así y lo que queda como registro. Si dos páginas se contradicen, vale la primera lista.

En estas páginas, «DBE» es una corrida sobre archivos (imágenes o video) y «EBE», una corrida en vivo con una cámara.

> Las menciones a «docs/operacion», «doc N» o a una ADR sin enlace son del cuaderno interno del equipo, que no se publica. No
> hacen falta para entender estas páginas. Las ADR-0001 a ADR-0005 son de este repositorio y están más abajo; [los demás
> códigos](#códigos-que-aparecen-en-los-comentarios-del-código), al final.

## Cómo funciona hoy

| Si querés… | Andá a |
|---|---|
| instalarlo, lanzar una corrida y leer los resultados | [usage.md](usage.md) |
| entender las partes del sistema y cómo se conectan | [architecture.md](architecture.md) |
| leer las detecciones desde otro programa, campo por campo | [El evento](contracts.md#el-evento) |
| conocer los archivos que deja una corrida y los objetos que pasan de una etapa a otra | [contracts.md](contracts.md) |
| sumar un modelo | [Agregar un modelo](architecture.md#agregar-un-modelo) |
| sumar un dato a cada detección | [Cómo sumar un dato al evento](contracts.md#cómo-sumar-un-dato-al-evento) |
| entender un código que aparece en un comentario | [Códigos que aparecen en los comentarios](#códigos-que-aparecen-en-los-comentarios-del-código) |
| saber qué está implementado y qué límites tiene | [implementation-status.md](implementation-status.md) |
| elegir un modelo o una fuente, o escribir un archivo de corrida | [configs/README.md](../configs/README.md) |
| saber de dónde sale cada modelo, su versión y su licencia | [models/README.md](../models/README.md) |
| poner imágenes o videos de prueba | [data/README.md](../data/README.md) |
| conectar la cámara OAK-D | [contexto/oak-d-integration.md](contexto/oak-d-integration.md) |
| levantarlo con Docker en un equipo | [infra/README.md](../infra/README.md) |
| repartirlo con Docker en dos equipos | [infra/twonode/README.md](../infra/twonode/README.md) |

## Decisiones

| Documento | Qué decide o justifica |
|---|---|
| [ADR-0001](decisions/ADR-0001-repo-scope.md) | Qué entra en este repositorio y qué no |
| [ADR-0002](decisions/ADR-0002-dbe-first.md) | Empezar por las corridas sobre archivos (DBE) |
| [ADR-0003](decisions/ADR-0003-model-adapters.md) | Cada familia de modelos entra por un adaptador intercambiable |
| [ADR-0004](decisions/ADR-0004-config-catalogs.md) | Catálogos de configuración que se nombran por referencia |
| [ADR-0005](decisions/ADR-0005-ebe-via-rtsp.md) | Corridas en vivo (EBE) con la fuente de cámara IP (RTSP), sin una capa intermedia |
| [Topologías](contexto/topologias-despliegue-dbe-ebe.md) | Corridas sobre archivos y en vivo, en uno o en dos equipos |
| [Lenguaje](contexto/justificacion-lenguaje-python.md) | Por qué Python |
| [Fuentes externas](contexto/justificacion_fuentes_externas_plano_medios.md) | Justificación de las fuentes externas al plano de medios |

## Archivo

Registro de cómo se llegó hasta acá. No describe necesariamente lo que hay hoy.

| Documento | Contenido |
|---|---|
| [Diseño arquitectónico](contexto/diseno-arquitectonico.md) | Diseño ampliado, escrito para la tesis |
| [Guía de desarrollo](contexto/guia-desarrollo-media-plane.md) | Guía inicial con que se empezó a construir |
| [Modelos candidatos](contexto/modelos-candidatos.md) | Modelos de vocabulario abierto que se compararon para elegir |
| [Referencias de modelos](contexto/referencias-modelos.md) | Pesos y documentación consultada; lo vigente está en [models/README.md](../models/README.md) |
| [Informe de partida sobre *prompts*](contexto/investigacion-prompts.md) | Cómo escribir las palabras que se le piden al modelo, con lo que se adoptó y lo que no |
| [Investigación de la capa de *prompts*](research/prompt_module_research.md) | El relevamiento con que se diseñó esa capa (2026-06-26) |
| [Comprobación de rendimiento](evaluaciones/2026-06-23-bench-gate-rendimiento.md) | Precisión antes y después de acelerar la inferencia (2026-06-23) |
| [Prueba del reparto en dos nodos](evaluaciones/2026-06-24-bench-gate-two-node.md) | Los dos nodos simulados en una misma máquina, con y sin JPEG (2026-06-24) |
| [Dos nodos con Docker](deployment/two-node-docker.md) | Redirección a [infra/twonode/README.md](../infra/twonode/README.md) |
| [Diseños y planes](_archive/README.md) | Especificaciones ya implementadas |

## Códigos que aparecen en los comentarios del código

Los comentarios nombran decisiones y diseños del cuaderno interno del equipo. Lo que dicen está en estas páginas.

| Código | De qué trata | Dónde está explicado |
|---|---|---|
| ADR-003, ADR-007, spec 42 | El bus que lleva las detecciones a otro programa, y el aviso de fin | [Publicar en el bus](usage.md#publicar-en-el-bus) |
| ADR-004 | El identificador que une las corridas de un mismo experimento (`experiment_id`) | [Uso](usage.md) |
| ADR-006, spec 40 | Qué quiere decir que una medida no se pudo calcular, y cómo se mide el G2A | [Los campos que conviene conocer](contracts.md#los-campos-que-conviene-conocer) |
| ADR-009 | La configuración de cada corrida llega con el pedido | [Uso](usage.md) |
| Spec A, Fase 1 | El diseño con que dejó de ser una línea de comandos y pasó a ser un servicio | [Arquitectura](architecture.md) |
| EN-0, EN-2 | Con la OAK-D: detectar todo en el equipo (EN-0), o que la cámara descarte antes los cuadros donde no ve personas (EN-2, experimental y apagado por defecto) | [La cámara OAK-D](contexto/oak-d-integration.md) |
| T1, T2, E-04, D-FT-NN | Los dos modelos ajustados por el proyecto y sus decisiones | [El ajuste fino](https://github.com/simonll4/e-ovrt-vdp-experimental-setup/blob/main/finetuning/README.md) |
| DBE, EBE | Corrida sobre archivos y corrida en vivo | [Topologías](contexto/topologias-despliegue-dbe-ebe.md) |

Una ADR de tres cifras es del cuaderno interno, y una de cuatro, de este repositorio: no hablan de lo mismo aunque el número coincida.
«SS4» quiere decir «sección 4» del documento que se nombra.
