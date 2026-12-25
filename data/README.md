# Imágenes y videos de prueba

Acá van las imágenes y los videos propios con los que se quiera probar el servicio. **Git no los guarda**: solo se versionan
estas páginas.

```
data/
├── samples/
│   ├── images/     # imágenes de prueba (.jpg, .jpeg, .png)
│   └── videos/     # videos de prueba
├── raw/            # material pesado de cada equipo (se crea a mano)
└── datasets/       # ídem, ya procesado (se crea a mano)
```

Qué conviene poner y cómo usarlo está en [images/](samples/images/README.md) y [videos/](samples/videos/README.md).

## Los conjuntos de datos del proyecto no están acá

Viven en el repositorio [`e-ovrt_datasets`](https://github.com/Pandulc/e-ovrt_datasets), que se clona **al lado** de este. Los
archivos de [`configs/datasets/`](../configs/README.md#catálogos) los nombran con una ruta relativa
(`../e-ovrt_datasets/...`), así que el servicio se arranca desde la raíz de este repositorio.
