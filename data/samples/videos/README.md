# Videos de prueba

Poner acá los videos propios. Git no los guarda. Para correr uno, con el servicio levantado, el pedido es
`POST /api/runs` con `"ingest": {"plugin": "video_file", "config": {"path": "data/samples/videos/<archivo>.mp4"}}`; hay un
ejemplo completo en [usage.md](../../../docs/usage.md#disparar-una-corrida).

- Para una primera prueba alcanza un video de menos de un minuto con los cuatro casos: con casco y chaleco, sin casco, sin
  chaleco y sin ninguno.
- `run.stride` procesa uno de cada tantos cuadros y `run.max_units` limita cuántos se leen.
- Para medir y no solo mirar, conviene un archivo por escena y anotar, para cada uno, de dónde salió, con qué licencia, la
  fecha de descarga, su SHA-256 y qué se ve: si el casco y el chaleco están, faltan o **no se pueden ver**. Lo que no se
  alcanza a ver se anota así, no como ausente.

El banco de clips del proyecto, con su referencia anotada, está en
[`e-ovrt_datasets`](https://github.com/Pandulc/e-ovrt_datasets/blob/main/datasets/registry/clip_bench.md).
