*[English version](Command-line)*

# Línea de comandos

El paquete de Python instala la orden `monitoreo`, que hace lo mismo que las funciones de [Python](Python) desde la
terminal: útil para scripts de shell, tareas programadas o un vistazo rápido sin abrir Python. Instalación:
[Primeros pasos](Primeros-pasos).

Sin proyecto, calcula con la cuenta compartida de MonitorEO. Para usar tu cuenta de Earth Engine (y exportar a Google
Drive), da tu proyecto con `--project` (antes de la orden) o con la variable de entorno `EE_PROJECT`:

```bash
export EE_PROJECT=mi-proyecto-ee            # en Windows: set EE_PROJECT=mi-proyecto-ee
monitoreo --help                            # órdenes disponibles
monitoreo series --help                     # opciones de una orden
```

Las regiones se escriben como JSON entre comillas simples (ver [Conceptos](Conceptos#regiones)):
`'{"wdpa_id": 389012}'`, `'{"bbox": [-6.6, 36.8, -6.2, 37.2]}'`, `'{"file": "zonas.gpkg", "name_field": "nombre"}'`.

Escribe las opciones enteras (`--csv`, `--temporal`): algunas abreviaturas que antes funcionaban, como `--c` o `--te`,
ahora también podrían ser `--collection` o `--terrain`, y la orden se para con `ambiguous option`.

## Buscar variables y áreas

```bash
monitoreo list --sensor Landsat
```

```
ref  variable  sensor   collection  resolution_m  unit        name
3    LSWI      Landsat  LANDSAT     30            [unitless]  Land Surface Water Index
5    NDSI      Landsat  LANDSAT     30            [unitless]  Normalized Difference Snow Index
9    NDWI      Landsat  LANDSAT     30            [unitless]  Normalized Difference Water Index
...
```

```bash
monitoreo info NDSI --sensor Sentinel-2      # fórmula, colección, escala, filtros, notas (JSON)
monitoreo parks "Doñana" --limit 4
monitoreo parks "Doñana" --ramsar
monitoreo units Granada --level 2 --country ESP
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
`std`, `cv`, `p95`...), `--stat` (sobre la región: `mean`, `median`, `min`, `max`, `std`, `cv` o `pN`; `cv`, el
coeficiente de variación en %, ver [Conceptos](Conceptos#desviación-típica-y-coeficiente-de-variación)), `--scale`
(píxel en metros), `--csv` y `--png`.

Con `--doy`, el gráfico tiene una línea por año sobre los días del año:

```bash
monitoreo series NDSI --sensor Modis --region '{"wdpa_id": 389011}' --start 2019-01-01 --end 2024-12-31 --step 16-day --doy --png snow.png
```

Con `--doy` y `--interannual` (la métrica entre años de cada paso del año: `mean`, `median`, `min`, `max`, `std`, `cv`
o `pN`) u `--other-variable` (una segunda variable del catálogo, en el eje derecho; su sensor, `--other-sensor`, por
defecto el de `--sensor`), en cambio, el **perfil estacional**, una línea por variable (ver
[Conceptos](Conceptos#perfil-estacional-de-una-o-dos-variables)). `--ylim` y `--other-ylim` dan el mínimo y el máximo
del eje izquierdo y del derecho cuando los quieras; por defecto, cada eje va del mínimo al máximo de los valores de su
variable. La mediana de los años del NDSI mensual de MODIS (de 0 a 100) y de su NDVI, de 2018 a 2024:

```bash
monitoreo series NDSI --sensor Modis --region '{"wdpa_id": 389011}' --start 2018-01-01 --end 2024-12-31 \
    --step monthly --doy --interannual median --other-variable NDVI --csv ndsi_ndvi.csv --png ndsi_ndvi.png
monitoreo series NDVI --sensor Sentinel-2 --region '{"wdpa_id": 389011}' --start 2018-01-01 --end 2024-12-31 \
    --step monthly --doy --interannual p25 --ylim -0.2 0.8          # el percentil 25 de los años, un solo eje
```

Imprime el perfil, lo que tienen el gráfico y el CSV (una fila por región, variable y paso del año: `part`, `doy`,
`label`, `value` y `n_years`, los años con valor), y después su título con el tamaño del píxel, la unidad y el eje y de
cada variable. Los ejes también se escriben con comas: `--ylim=-1,1`.

Solo los píxeles por encima de 1.500 m (`--where`, también en `image`, `trend` y `compare`; ver
[Conceptos](Conceptos#filtrar-el-área-de-estudio)):

```bash
monitoreo series NDVI --sensor Modis --region '{"wdpa_id": 389011}' --start 2015-01-01 --end 2024-12-31 \
  --step annual --where '[{"variable": "ELEVATION", "sensor": "Copernicus", "min": 1500}]'
```

Sin las masas de agua ni las zonas urbanas de CORINE Land Cover 2018 (una máscara de usos del suelo, también una
condición de `--where`; `monitoreo landcover` lista los mapas, sus años y los usos, y `monitoreo landcover --map CORINE`
las clases de un mapa en cada uno; ver [Conceptos](Conceptos#máscara-de-usos-del-suelo)):

```bash
monitoreo landcover
monitoreo series NDVI --sensor Sentinel-2 --region '{"wdpa_id": 389011}' --start 2018-01-01 --end 2024-12-31 \
  --step annual --where '[{"landcover": "CORINE", "year": 2018, "exclude": ["water", "built"]}]'
```

## Mapa en GeoTIFF

La mediana del NDVI de Sentinel-2 del verano de 2023 en un círculo de 1,5 km de radio en Sierra Nevada, a la
resolución de los datos (10 m):

```bash
monitoreo image NDVI --sensor Sentinel-2 --region '{"point": [-3.42, 37.13], "buffer": 1500}' \
    --start 2023-06-01 --end 2023-08-31 --out ndvi_verano.tif
```

```
ndvi_verano.tif: NDVI Sentinel-2 | 2023-06-01 / 2023-08-31 (median) | 300 x 301 pixels of 10 m | 19 images | p5-p95 0.2322 to 0.8115 [unitless]
```

Opciones: `--metric` (`median` por defecto), `--temporal` y `--interannual` (la métrica de cada año y después entre
años, ver [Conceptos](Conceptos#mapas-agregación-en-el-tiempo)), `--resolution` (píxel en metros), `--out` y `--rgb`
(abajo). Es `download_image` de [Python](Python#7-descargar-un-mapa-en-geotiff): para regiones pequeñas; las grandes,
mejor exportadas a Google Drive.

**Color verdadero.** `--rgb FICHERO` escribe el color verdadero de las mismas imágenes y píxeles: un GeoTIFF con las
bandas `red`, `green` y `blue` (reflectancia de superficie en float32, NoData −9999), con la misma métrica (ver
[Conceptos](Conceptos#color-verdadero-rgb-de-las-imágenes)). Con `--out` también, se escriben los dos ficheros en la
misma rejilla (primero el mapa); con `--rgb` sin `--out`, solo el color verdadero, y sin `--out` ni `--rgb` la orden
se detiene antes de conectar con Earth Engine:

```bash
monitoreo image NDVI --sensor Sentinel-2 --region '{"point": [-3.42, 37.13], "buffer": 1500}' \
    --start 2023-06-01 --end 2023-08-31 --out ndvi_verano.tif --rgb ndvi_verano_rgb.tif
```

Tras la línea del mapa sale la del color verdadero, con el rango de su reflectancia (el menor percentil 2 y el mayor
percentil 98 de las tres bandas):

```
<fichero>: <nombre>, true colour | <ancho> x <alto> pixels of <m> m | <n> images | bands red, green, blue | reflectance <mín> to <máx> (p2-p98)
```

Es `download_rgb` de [Python](Python#color-verdadero-de-las-imágenes). Solo lo tienen las variables de Sentinel-2 y
Landsat y la frecuencia de nubes de MODIS (`"rgb": true` en `monitoreo info VARIABLE --sensor S`), con `--metric`
`median`, `mean`, `min`, `max` o `pN`; las demás terminan con una línea `ERROR:` que dice por qué, antes de calcular
nada (ver [Problemas frecuentes](Problemas-frecuentes#datos)).

## Animación (timelapse)

Un GIF (o, con ffmpeg, un MP4; sin él, el GIF) de un fotograma por segundo (`--fps`) con un fotograma por año, mes, 16 días o día con imágenes (`--step`), cada uno con su
fecha, los mismos colores en todos (`--vmin`, `--vmax`; por defecto los del mapa del periodo o, con `--metric sum` o
`count`, los de la mediana de los fotogramas) y su README (ver [Conceptos](Conceptos#animaciones-timelapses)):

```bash
monitoreo timelapse NDVI --sensor Modis --region '{"wdpa_id": 389011}' --start 2001-01-01 --end 2024-12-31 \
  --out ndvi.gif
monitoreo timelapse NDSI --sensor Sentinel-2 --region '{"wdpa_id": 389011}' --start 2019-01-01 --end 2024-12-31 \
  --step monthly --fps 2 --out ndsi.mp4
```

## Figura de un mapa

Para un informe o un artículo (PNG, PDF o SVG; ver [Conceptos](Conceptos#figuras-de-los-mapas)):

```bash
monitoreo figure NDVI --sensor Modis --region '{"wdpa_id": 389011}' --start 2023-06-01 --end 2023-08-31 --out ndvi.pdf
```

## Estadísticas de un mapa por polígono

`monitoreo stats` da los estadísticos del mapa de una variable (con las mismas opciones que `image`) en cada polígono
de la región: `--stats`, separados por comas, cualquiera de `mean`, `median`, `min`, `max`, `std`, `cv` (coeficiente
de variación, en %) y `pN`; por defecto `mean,std,cv,min,p5,p50,p95,max` (con `--zones`, también `p25` y `p75`).
También de las capas fijas, sin fechas:

```bash
# cuánto cambia de un año a otro la precipitación anual (CV entre años, en %), en el parque
monitoreo stats PRECIP --sensor TerraClimate --region '{"wdpa_id": 389011}' --start 2001-01-01 --end 2020-12-31 \
    --metric sum --temporal annual --interannual cv --stats mean,median,p90
monitoreo stats ELEVATION --sensor Copernicus --region '{"wdpa_id": 389011}'
```

Es `region_stats` de [Python](Python#6-estadísticas-de-un-mapa-por-polígono).

## Superficie por clase

Las hectáreas y el % de cada clase sobre cada polígono (ver [Conceptos](Conceptos#superficie-por-clase)):

```bash
monitoreo areas --region '{"wdpa_id": 389011}' --landcover CORINE --year 2018 --csv corine.csv --png corine.png
monitoreo areas --region '{"wdpa_id": 389011}' --landcover CORINE --year 2006 --other-year 2018 --png sankey.png
monitoreo areas ELEVATION --sensor Copernicus --region '{"wdpa_id": 389011}' --breaks 1500,2000,2500,3000
monitoreo areas NDVI --sensor Modis --region '{"wdpa_id": 389011}' --start 2001-01-01 --end 2024-12-31 --trend
```

## Gradientes: franjas de altitud y perfiles

Ver [Conceptos](Conceptos#gradientes-franjas-de-altitud-y-perfiles).

```bash
monitoreo stats NDVI --sensor Modis --region '{"wdpa_id": 389011}' --start 2023-06-01 --end 2023-08-31 \
  --stats p25,p50,p75 --zones '{"variable": "ELEVATION", "sensor": "Copernicus", "breaks": [1500, 2000, 2500, 3000]}' \
  --csv bands.csv --png bands.png
monitoreo transect LST --sensor Modis --line '[[-3.60, 37.15], [-3.45, 37.10], [-3.39, 37.06]]' \
  --start 2023-07-01 --end 2023-08-31 --png profile.png
```

## Tendencias y comparación de periodos

La tendencia de la temperatura de superficie media anual de Doñana de 2005 a 2024:

```bash
monitoreo trend LST --sensor Modis --region '{"wdpa_id": 389012}' --start 2005-01-01 --end 2024-12-31
```

```
region  key  label  n   tau      z       p_value  significant  slope   intercept
Doñana  all  year   20  0.06316  0.3893  0.697    False        0.0252  32.92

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

## Severidad de un incendio

El incendio de agosto de 2023 en el Parque Nacional del Teide, con el dNBR de Sentinel-2: un periodo antes del incendio
(`--start`, `--end`) y otro después (`--other-start`, `--other-end`), ver
[Conceptos](Conceptos#severidad-de-incendios-dnbr):

```bash
monitoreo burn --region '{"wdpa_id": 389013}' --start 2023-05-15 --end 2023-08-14 \
    --other-start 2023-09-15 --other-end 2023-11-30 --csv severidad.csv
```

```
region    class  label                    dnbr_min  dnbr_max  ha
El Teide  -2     Enhanced regrowth, high            -0.25     5.9
El Teide  -1     Enhanced regrowth, low   -0.25     -0.1      525.8
El Teide  0      Unburned                 -0.1      0.1       17204.4
El Teide  1      Low severity             0.1       0.27      559.0
El Teide  2      Moderate-low severity    0.27      0.44      317.9
El Teide  3      Moderate-high severity   0.44      0.66      79.3
El Teide  4      High severity            0.66                0.3

El Teide: burned area (dNBR >= 0.1) 956.4 ha

Burn severity (dNBR, USGS) Sentinel-2 (median) | before 2023-05-15 / 2023-08-14, after 2023-09-15 / 2023-11-30 | pixels of 10 m | CSV severidad.csv | README severidad.README.txt
```

Las hectáreas de cada clase del USGS y la superficie quemada (dNBR ≥ 0,1) de cada región, como en el
[paquete de Python](Python#severidad-de-un-incendio). Con `--out severidad.tif`, también el GeoTIFF, con las bandas
`dnbr`, `severity` (clase −2 a 4), `nbr_before` y `nbr_after`. Con `--index RBR`, el Relativized Burn Ratio, continuo y
sin clases (ver [Conceptos](Conceptos#rbr-relativized-burn-ratio)): su media, mediana, percentiles 10 y 90, mínimo,
máximo y hectáreas con datos, y un GeoTIFF con las bandas `rbr`, `dnbr`, `nbr_before` y `nbr_after`:

```bash
monitoreo burn --region '{"wdpa_id": 389013}' --start 2023-05-15 --end 2023-08-14 \
    --other-start 2023-09-15 --other-end 2023-11-30 --index RBR --out rbr.tif
```

Con `--index RdNBR`, el dNBR relativo de Miller y Thode (2007), con las clases de severidad del artículo (ver
[Conceptos](Conceptos#rdnbr-dnbr-relativo-miller-y-thode-2007)): las hectáreas de cada clase (`class` 0 a 3, `label`,
`rdnbr_min`, `rdnbr_max`, `ha`), la superficie que cambió (*changed area*, RdNBR ≥ 0,069) de cada región, las
estadísticas del RdNBR (media, mediana, percentiles 10 y 90, mínimo, máximo y hectáreas con datos), el CSV de las
clases y un GeoTIFF con las bandas `rdnbr`, `severity` (clase 0 a 3), `dnbr`, `nbr_before` y `nbr_after`. Sus clases
se calibraron un año después del incendio: da un periodo después de alrededor de un año tras el incendio, en la misma
época del año que el periodo antes:

```bash
monitoreo burn --region '{"wdpa_id": 389013}' --start 2023-05-15 --end 2023-08-14 \
    --other-start 2024-05-15 --other-end 2024-08-14 --index RdNBR --csv rdnbr.csv --out rdnbr.tif
```

El RdNBR se calcula también con MODIS (`--sensor Modis`, 500 m, solo con `--index RdNBR`): la reflectancia de
superficie diaria de Terra (`MODIS/061/MOD09GA`, desde 2000, la de por defecto) o, con
`--collection MODIS/061/MYD09GA`, de Aqua (desde julio de 2002). Sus clases son aproximadas (un píxel de 500 m mezcla
tierra quemada y sin quemar), para incendios grandes:

```bash
monitoreo burn --region '{"wdpa_id": 389013}' --start 2023-05-15 --end 2023-08-14 \
    --other-start 2024-05-15 --other-end 2024-08-14 --index RdNBR --sensor Modis --collection MODIS/061/MYD09GA
```

Opciones: `--index` (`dNBR` por defecto, `RBR` o `RdNBR`), `--sensor` (`Sentinel-2`, 10 m desde 2017, por defecto,
20 m con `--index RBR`; `Landsat`, 30 m desde 1984, para incendios más antiguos; `Modis`, 500 m desde 2000, solo con
`--index RdNBR`), `--collection` (solo con `--index RdNBR` y `--sensor Modis`: `MODIS/061/MOD09GA`, Terra, por
defecto, o `MODIS/061/MYD09GA`, Aqua), `--metric` (`median` por defecto), `--resolution` (píxel en metros), `--where`
(solo los píxeles que cumplen unas condiciones, calculadas sobre el periodo antes del incendio; ver
[Conceptos](Conceptos#filtrar-el-área-de-estudio)), `--csv` y `--out`.

Con `--perimeter`, también el **perímetro de la superficie quemada** en un fichero de polígonos (`.gpkg`, `.geojson`
o `.shp`), con sus hectáreas en pantalla, para usarlo como región de otro análisis (ver
[Conceptos](Conceptos#perímetro-de-la-superficie-quemada)). `--burned-min` es el valor del índice desde el que un
píxel está quemado (por defecto, dNBR 0,1 o RdNBR 0,069; obligatorio con `--index RBR`) y `--min-ha`, el parche quemado
y la isla sin quemar más pequeños (1 ha por defecto):

```bash
monitoreo burn --region '{"wdpa_id": 389013}' --start 2023-05-15 --end 2023-08-14 \
    --other-start 2023-09-15 --other-end 2023-11-30 --perimeter perimetro.gpkg --min-ha 2
monitoreo series NDVI --sensor Sentinel-2 --region '{"file": "perimetro.gpkg", "name_field": "region"}' \
    --start 2023-09-01 --end 2025-08-31
```

## Otros datos de Earth Engine, por su ID

`series`, `image`, `trend` y `compare` calculan también cualquier imagen o colección de imágenes de Earth Engine por su
ID, en lugar de una variable del catálogo (ver [Conceptos](Conceptos#datos-de-earth-engine-por-su-id)): sin `VARIABLE`
ni `--sensor`, con `--collection ID` (imágenes con fechas) o, en `image`, `--image ID` (una imagen fija, o una colección
de teselas sin fechas), y `--band`; si hace falta, `--band-scale`, `--band-offset` y `--unit` (en UDUNITS), y en `image`
con `--image`, `--terrain slope` o `aspect` (en grados: su unidad es `degree`, así que no indiques `--unit`, o indica
`--unit degree`). O una variable con `--sensor`, o un ID con `--band` (`--collection` o `--image`, no los dos): si no,
la orden se para antes de Earth Engine, con su uso y una línea `error:` que dice qué falta; también con un ID dado como
`VARIABLE`, aunque lleve `--sensor` (`monitoreo info ID` dice que se use `monitoreo asset ID`). Los errores en los datos
(un ID que esta cuenta no puede leer, una imagen o una colección de teselas sin fechas dada con `--collection`, una
unidad que no está en UDUNITS) terminan con una línea `ERROR:`; cuando los datos se tienen que dar como imagen, añade
cómo (en `image`, `--image ID` en lugar de `--collection`; en `series`, `trend` y `compare`,
`monitoreo image --image ID --band B`, que da su GeoTIFF).

Primero, qué es el ID: `monitoreo asset` imprime `describe_asset` en JSON (si es una imagen o una colección, y por tanto
`--collection` o `--image`, sus bandas con su unidad, escala y píxel, sus fechas, su licencia y cómo citarlo). Lee los
metadatos en Earth Engine, sin calcular, con la cuenta compartida o con tu proyecto, como las órdenes que calculan:

```bash
monitoreo asset IDAHO_EPSCOR/TERRACLIMATE
```

La precipitación anual de TerraClimate (la suma de la precipitación de los 12 meses de cada año: su unidad es `mm
month-1`, y la de la suma, `mm`) y su tendencia, en el Parque Nacional de Sierra Nevada:

```bash
monitoreo series --collection IDAHO_EPSCOR/TERRACLIMATE --band pr --unit "mm month-1" \
    --region '{"wdpa_id": 389011}' --start 1991-01-01 --end 2020-12-31 --step annual --metric sum \
    --csv precipitacion.csv --png precipitacion.png
monitoreo trend --collection IDAHO_EPSCOR/TERRACLIMATE --band pr --unit "mm month-1" \
    --region '{"wdpa_id": 389011}' --start 1991-01-01 --end 2020-12-31 --metric sum
```

La temperatura media anual de WorldClim (1960-1990), una imagen fija guardada en décimas de grado, en GeoTIFF:

```bash
monitoreo image --image WORLDCLIM/V1/BIO --band bio01 --band-scale 0.1 --unit degC \
    --region '{"wdpa_id": 389011}' --out bio01.tif
```

**Catálogo de la comunidad de GEE.** `monitoreo community` lista sus conjuntos de datos de la copia de su índice que
trae el paquete, sin Earth Engine ([Conceptos](Conceptos#catálogo-de-la-comunidad-de-gee)): sin `--theme`, `--text`
ni `--kind`, una tabla de sus temas, con cuántos conjuntos de datos tiene cada uno (`--lang es`, sus nombres en
español); con ellos, una tabla con el ID, el tipo y el título de cada conjunto de datos de ese tema (su nombre en inglés
o en español, o parte de él), con esas palabras en su título, ID, proveedor o etiquetas, o de ese tipo (`--kind image` o
`image_collection`). Todos, o como mucho `--limit`:

```bash
monitoreo community --lang es
monitoreo community --theme "Elevación y batimetría"
monitoreo community --text fabdem
```

```
id                                    type              title
projects/sat-io/open-datasets/FABDEM  image_collection  FABDEM (Forest And Buildings removed Copernicus 30m DEM)
```

FABDEM es una colección de teselas sin fechas (lo dice `monitoreo asset projects/sat-io/open-datasets/FABDEM`): va en
`--image`. La elevación del suelo (sin árboles ni edificios) y su pendiente, en un círculo de 1,5 km:

```bash
monitoreo image --image projects/sat-io/open-datasets/FABDEM --band b1 --unit m \
    --region '{"point": [-3.42, 37.13], "buffer": 1500}' --out fabdem.tif
monitoreo image --image projects/sat-io/open-datasets/FABDEM --band b1 --terrain slope \
    --region '{"point": [-3.42, 37.13], "buffer": 1500}' --out fabdem_pendiente.tif
```

La pendiente está en grados (unidad `degree`), sea cual sea la unidad de la banda: sin `--unit`, o con `--unit degree`;
`--unit m` da un error.

`monitoreo list --theme community` (o `earth_engine`) no tiene variables del catálogo: dice qué órdenes y opciones
calculan esos datos (`monitoreo community`, `monitoreo asset`, `--collection`, `--image` y `--band`).

`--rgb` y `burn` son solo para las variables del catálogo (en `burn`, `--collection` solo elige la de MODIS del
RdNBR: Terra o Aqua). Los errores (un ID que esta cuenta no puede leer, una imagen
dada con `--collection`, sin `--band`, una unidad que no está en UDUNITS) se explican en
[Problemas frecuentes](Problemas-frecuentes#datos).


Busca en el catálogo de datos de Earth Engine por palabras en inglés, fechas y zona, sin Earth Engine (ver [Conceptos](Conceptos#buscar-en-el-catálogo-de-datos-de-earth-engine)).
`--bbox` es oeste, sur, este y norte en grados: cuatro números, o `--bbox=W,S,E,N` con comas:

```bash
monitoreo datasets soil moisture --start 2020-01-01 --bbox -3.6 36.9 -2.6 37.3 --limit 5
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

## Otras órdenes

```bash
monitoreo eecu                  # tus EECU de Earth Engine de este mes (research EECUs con la cuenta compartida)
monitoreo --project mi-proyecto-ee eecu --limit Contributor   # los de tu proyecto, de nivel Contributor
monitoreo about                 # descripción y agradecimientos
monitoreo mcp                   # servidor MCP (ver la página MCP)
monitoreo assistant             # asistente para gestores, en su ventana (ver la página Asistente)
monitoreo --version             # la versión y la fecha en que se publicó: 0.3.41 (released 2026-11-13)
```

`monitoreo eecu` dibuja una barra con la parte de tus EECU del mes gastada (con la cuenta compartida, tus research
EECUs; ver [Conceptos](Conceptos#eecu-gastados-este-mes)); las órdenes que calculan avisan al terminar si queda menos
del 10 %.
