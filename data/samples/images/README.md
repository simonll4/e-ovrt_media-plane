# Imágenes de prueba

Poner acá las imágenes propias (`.jpg`, `.jpeg` o `.png`). Git no las guarda. Para correrlas, con el servicio levantado:

```bash
curl -X POST http://localhost:8080/api/runs -H "Content-Type: application/json" -d '{
  "ingest": {"plugin": "image_folder", "config": {"path": "data/samples/images"}},
  "prompts": {"set_inline": {"id": "demo", "classes": [
    {"id": "person", "phrasings": {"default": ["person"]}},
    {"id": "helmet", "phrasings": {"default": ["helmet"]}},
    {"id": "vest", "phrasings": {"default": ["vest"]}}
  ]}}
}'
```

Se leen solo las imágenes de esta carpeta, no las de sus subcarpetas. El resto de las opciones está en
[usage.md](../../../docs/usage.md).

Para que el conjunto sirva para comparar modelos o palabras:

- entre 30 y 50 imágenes de obra, con personas **con y sin** casco y chaleco;
- casos fáciles y difíciles: personas lejanas, contraluz, gente tapada en parte;
- que no cambie: si hace falta agregar o quitar imágenes, armar otra carpeta;
- anotar de dónde salió cada imagen y con qué licencia.

Los bancos con los que se midió el proyecto están en
[`e-ovrt_datasets`](https://github.com/Pandulc/e-ovrt_datasets).
