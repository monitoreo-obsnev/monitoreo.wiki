# Línea de comandos

El paquete de Python instala la orden `monitoreo`, que hace lo mismo que las funciones de [Python](Python) desde la
terminal: útil para scripts de shell, tareas programadas o un vistazo rápido sin abrir Python. Instalación:
[Primeros pasos](Primeros-pasos).

El proyecto de Earth Engine se da con `--project` (antes de la orden) o con la variable de entorno `EE_PROJECT`:

```bash
export EE_PROJECT=mi-proyecto-ee            # en Windows: set EE_PROJECT=mi-proyecto-ee
monitoreo --help                            # órdenes disponibles
monitoreo series --help                     # opciones de una orden
```

Las regiones se escriben como JSON entre comillas simples (ver [Conceptos](Conceptos#regiones)):
`'{"wdpa_id": 389012}'`, `'{"bbox": [-6.6, 36.8, -6.2, 37.2]}'`, `'{"file": "zonas.gpkg", "name_field": "nombre"}'`.

## Buscar variables y áreas

```bash
monitoreo list --sensor Landsat
```

```
ref  variable  sensor   collection  resolution_m  unit        name
3    LSWI      Landsat  LANDSAT     30            [unitless]  Índice de Agua Superficial Terrestre
5    NDSI      Landsat  LANDSAT     30            [unitless]  Índice de Nieve de Diferencia Normalizada
9    NDWI      Landsat  LANDSAT     30            [unitless]  Índice de Agua de Diferencia Normalizada
...
```

```bash
monitoreo info NDSI --sensor Sentinel-2      # fórmula, colección, escala, filtros, notas (JSON)
monitoreo parks "Doñana" --limit 4
```

```
SITE_ID    NAME                  DESIG                                           ISO3  REP_AREA
555588792  Doñana                Zona de Importancia Comunitaria ZIC (ZEPA/ZEC)  ESP   1139
555595662  Doñana Norte y Oeste  Zona de Importancia Comunitaria ZIC (ZEPA/ZEC)  ESP   185.9
389012     Doñana                Parque Nacional                                 ESP   534.2
349268     Doñana                Parque Natural                                  ESP   682.4
```

## Serie temporal

El NDVI mensual de MODIS en el Parque Nacional de Doñana en 2023:

```bash
monitoreo series NDVI --sensor Modis --region '{"wdpa_id": 389012}' --start 2023-01-01 --end 2023-12-31 \
    --step monthly --csv ndvi_donana.csv --png ndvi_donana.png
```

```
region  date        value   n_pixels  n_images
Doñana  2023-01-01  0.508   4082      2
Doñana  2023-02-01  0.4685  4024      2
...
Doñana  2023-10-01  0.3484  3514      1
Doñana  2023-11-01  0.3828  4094      2
Doñana  2023-12-01  0.4757  4171      2

NDVI Modis | 2023-01-01 / 2023-12-31 | monthly mean, spatial mean | scale 250 m | unit [unitless] | CSV ndvi_donana.csv | chart ndvi_donana.png
```

Opciones: `--step` (`daily`, `16-day`, `monthly`, `annual`), `--metric` (en el tiempo: `mean`, `median`, `max`,
`p95`...), `--stat` (sobre la región), `--scale` (píxel en metros), `--csv` y `--png`.

## Tendencias y comparación de periodos

La tendencia de la temperatura de superficie media anual de Doñana de 2005 a 2024:

```bash
monitoreo trend LST --sensor Modis --region '{"wdpa_id": 389012}' --start 2005-01-01 --end 2024-12-31
```

```
region  key  label  n   tau      z       p_value  significant  slope   intercept
Doñana  all  año    20  0.06316  0.3893  0.697    False        0.0252  32.92

LST Modis | 2005-01-01 / 2024-12-31 | trends of the annual mean, spatial mean | scale 1000 m | slope in [ºC] / year
```

+0,025 ºC por año, pero no significativa (p = 0,70). Por meses, con gráfica:

```bash
monitoreo trend NDVI --sensor Modis --region '{"wdpa_id": 389011}' --start 2005-01-01 --end 2024-12-31 \
    --step monthly --csv tendencias.csv --png tendencias.png
```

Comparar 2020-2024 con 2005-2009, mes a mes:

```bash
monitoreo compare NDVI --sensor Modis --region '{"wdpa_id": 389011}' --start 2005-01-01 --end 2009-12-31 \
    --other-start 2020-01-01 --other-end 2024-12-31 --step monthly --csv comparacion.csv --png comparacion.png
```

## Descargar variables con una receta

Con una receta YAML (ver [Python](Python#12-varias-variables-para-un-modelo-recetas)) y el área de estudio, como
fichero vectorial o como región:

```bash
monitoreo download receta.yaml --area zona.gpkg --out variables --dry-run     # solo el plan
monitoreo download receta.yaml --area zona.gpkg --out variables               # descarga
monitoreo download receta.yaml --area '{"wdpa_id": 389011}' --out variables --only study
```

Opciones: `--layer` (capa del fichero), `--only study|ecoregion`, `--overwrite`, `--drive` (todo vía Google Drive),
`--drive-dir` (carpeta local de Google Drive), `--no-wait` (no esperar a las exportaciones: se importan al repetir la
orden), `--tile` y `--workers`.

## Sin Earth Engine: en tu ordenador

Antes de calcular, cada orden dice dónde lo hace y qué credenciales necesita. `series` e `image` (un mapa en GeoTIFF)
calculan en tu ordenador con `--local`, sin cuenta ni credenciales, con los datos abiertos de Microsoft Planetary
Computer (Sentinel-2 y Landsat; regiones `bbox`, `point`, `geojson` o `file`), y dicen además cuántas imágenes y
megas van a leer. `--plan` dice solo eso, sin calcular:

```bash
monitoreo series NDVI --sensor Sentinel-2 --region '{"bbox": [-3.62, 36.86, -3.50, 36.93]}' --start 2024-06-01 --end 2024-07-31 --local --plan
# Computing on this computer, with Microsoft Planetary Computer (...); credentials: none. 13 images, about 46.6 MB to read. ...
monitoreo image NDVI --sensor Landsat --region '{"file": "zona.gpkg"}' --start 2024-06-01 --end 2024-08-31 --local --out ndvi.tif
```

Ver [Python](Python#14-sin-earth-engine-en-tu-ordenador) para las diferencias con Earth Engine.

## Otras órdenes

```bash
monitoreo about --lang es       # descripción y agradecimientos
monitoreo mcp                   # servidor MCP (ver la página MCP)
monitoreo --version
```
