# Python

El paquete `monitoreo` es la base de todas las herramientas: el plugin de QGIS, el servidor MCP y el paquete de R
llaman a sus funciones. Todas están en `monitoreo.services`, devuelven diccionarios y listas de Python (fáciles de
pasar a pandas) y pueden escribir CSV, PNG y GeoTIFF.

Instalación y autenticación: [Primeros pasos](Primeros-pasos). Las opciones comunes (regiones, periodos, métricas,
filtros) se explican en [Conceptos](Conceptos).

Los ejemplos de esta página son reales y usan el **Parque Nacional de Sierra Nevada** (ID de WDPA 389011).

## 1. Conectar con Earth Engine

```python
from monitoreo import services as mo

mo.init('mi-proyecto-ee')     # o mo.init() con la variable de entorno EE_PROJECT
```

## 2. Elegir la variable

```python
mo.list_variables(sensor='Sentinel-2', text='NDVI')
```

```python
[{'ref': 27, 'variable': 'NDVI', 'sensor': 'Sentinel-2', 'collection': 'COPERNICUS/S2_SR_HARMONIZED',
  'name': 'Índice de Vegetación de Diferencia Normalizada', 'group': 'Carbono (Producción Primaria)',
  'resolution_m': 10, 'dates': '28/03/2017-now', 'unit': '[unitless]'}]
```

`mo.list_variables()` da las 34 del catálogo (con el NBR). `mo.describe_variable('NDSI', 'Sentinel-2')` da su fórmula
(`N(B3, B11)`), escala, filtros por píxel que se le aplican y qué filtros quitarían su señal (`'measures':
['snow']`: con el NDSI hay que dejar la nieve, `quality={'snow': False}`).

## 3. Elegir la región

```python
mo.find_protected_areas('Sierra Nevada')
```

```python
[{'SITE_ID': 555722086, 'NAME': 'Sierra Nevada', 'DESIG': 'Special Areas of Conservation (Habitats Directive)', ...},
 ...
 {'SITE_ID': 389011, 'NAME': 'Sierra Nevada', 'DESIG': 'Parque Nacional', 'IUCN_CAT': 'II', 'ISO3': 'ESP',
  'REP_AREA': 858.83, 'STATUS_YR': 1999, ...},
 {'SITE_ID': 349467, 'NAME': 'Sierra Nevada', 'DESIG': 'Parque Natural', ...}, ...]
```

La región del parque nacional es `{'wdpa_id': 389011}`. Otras formas de dar la región (ecorregiones, rectángulos,
puntos, GeoJSON, ficheros): [Conceptos](Conceptos#regiones).

```python
sn = {'wdpa_id': 389011}
zonas = {'file': 'zonas.gpkg', 'name_field': 'nombre'}          # una serie por polígono
punto = {'point': [-3.42, 37.13], 'buffer': 1500}               # círculo de 1,5 km de radio
```

## 4. Serie temporal

La media mensual del NDVI de Sentinel-2 en el parque, de 2022 a 2023, con CSV y gráfica:

```python
ts = mo.time_series(sn, 'NDVI', 'Sentinel-2', '2022-01-01', '2023-12-31', step='monthly',
                    metric='mean', stat='mean', csv='ndvi_sierra_nevada.csv', chart='ndvi_sierra_nevada.png')
ts['rows'][:2]
```

```python
[{'region': 'Sierra Nevada', 'date': '2022-01-01', 'value': 0.3537, 'n_pixels': 346520, 'n_images': 30},
 {'region': 'Sierra Nevada', 'date': '2022-02-01', 'value': 0.4036, 'n_pixels': 298880, 'n_images': 29}]
```

`ts` también trae `title`, `unit`, `scale` (el píxel usado: 50 m, porque el parque es grande; ver
[Conceptos](Conceptos#del-montón-de-imágenes-a-un-número-métrica-y-estadístico)), `csv` y `chart`:

![Serie mensual del NDVI de Sentinel-2 en el Parque Nacional de Sierra Nevada, 2022-2023](images/ndvi_sierra_nevada.png)

Con pandas:

```python
import pandas as pd
df = pd.DataFrame(ts['rows'])
df['date'] = pd.to_datetime(df['date'])
df.pivot(index='date', columns='region', values='value')      # una columna por región
```

Variantes:

```python
mo.time_series(sn, 'LST', 'Modis', '2010-01-01', '2023-12-31', step='annual', metric='max')   # máximo anual
mo.time_series(sn, 'NDVI', 'Landsat', '1985-01-01', '2023-12-31', step='annual',
               season=['06-01', '09-30'])                                           # solo los veranos
mo.time_series(sn, 'NDSI', 'Modis', '2022-10-01', '2023-06-30', step='16-day',
               quality={'snow': False})                                             # la nieve no se quita
mo.time_series(punto, 'NDVI', 'Sentinel-2', '2023-01-01', '2023-12-31', step='daily')  # cada imagen
```

## 5. Mapa

La mediana del NDVI del verano de 2023, como teselas de Earth Engine y una vista previa en PNG:

```python
capa = mo.map_layer(sn, 'NDVI', 'Sentinel-2', '2023-06-01', '2023-08-31', metric='median',
                    thumbnail='ndvi_verano_2023.png')
capa['url']       # 'https://earthengine.googleapis.com/v1/projects/.../maps/.../tiles/{z}/{x}/{y}'
capa['min'], capa['max'], capa['bounds']   # rampa (percentiles 5 y 95) y extensión [oeste, sur, este, norte]
```

![Mediana del NDVI de Sentinel-2 del verano de 2023 en el Parque Nacional de Sierra Nevada](images/ndvi_verano_2023.png)

La rampa de colores es la de MonitorEO para el NDVI: del azul (agua, roca o nieve, NDVI cercano a 0) al verde oscuro
(vegetación densa).

La URL vale unas horas en cualquier visor de teselas XYZ. Con folium:

```python
import folium
m = folium.Map(location=[37.07, -3.1], zoom_start=10)
folium.TileLayer(capa['url'], attr='Google Earth Engine', name=capa['name']).add_to(m)
m
```

Para trabajar con la imagen de Earth Engine (geemap, más cálculos con `ee`), `composite_image` la devuelve con la
región:

```python
imagen, regiones = mo.composite_image(sn, 'NDVI', 'Sentinel-2', '2023-06-01', '2023-08-31', metric='median')
# imagen es un ee.Image con la banda 'value'
```

Agregaciones entre años (ver [Conceptos](Conceptos#mapas-agregación-en-el-tiempo)):

```python
mo.map_layer(sn, 'LST', 'Modis', '2014-01-01', '2023-12-31', metric='max', temporal='annual', interannual='median')
```

## 6. Estadísticas de un mapa por polígono

```python
mo.region_stats(sn, 'LST', 'Modis', '2023-06-01', '2023-08-31', metric='mean')
```

```python
{'rows': [{'region': 'Sierra Nevada', 'mean': 32.21, 'std': 1.98, 'min': 27.27, 'p5': 29.41, 'p50': 32.09,
           'p95': 34.90, 'max': 40.86, 'n_pixels': 1051}],
 'scale': 1000.0, 'unit': '[ºC]', 'title': 'LST Modis | 2023-06-01 / 2023-08-31 (mean)'}
```

## 7. Descargar un mapa en GeoTIFF

El percentil 95 del NDVI de 2023 en un círculo de 1,5 km, a 10 m:

```python
r = mo.download_image(punto, 'NDVI', 'Sentinel-2', '2023-01-01', '2023-12-31', metric='p95', path='ndvi_p95.tif')
```

```python
{'file': 'ndvi_p95.tif', 'grid': {'crs': 'EPSG:32630', 'resolution': 10.0, 'width': 300, 'height': 301, ...},
 'resolution': 10.0, 'native_resolution': 10.0, 'images': 74, 'unit': '[unitless]', 'min': 0.31, 'max': 1.0, ...}
```

El GeoTIFF es float32 con NoData −9999, en UTM (`crs='auto'`) u otro sistema (`crs='EPSG:25830'`), con el píxel de
los datos o el que se pida (`resolution=20`). Earth Engine lo calcula por teselas en paralelo: para regiones de unos
millones de píxeles. Con `max_pixels=4_000_000`, una región mayor se descarga con píxeles 2, 3... veces más grandes;
a resolución completa, mejor [exportarlo a Google Drive](#11-exportar-a-google-drive).

## 8. Tendencias estacionales

¿Ha cambiado el NDVI de cada mes entre 2005 y 2024? Con MODIS (20 años):

```python
t = mo.trend_table(sn, 'NDVI', 'Modis', '2005-01-01', '2024-12-31', step='monthly',
                   csv='tendencias_ndvi.csv', chart='tendencias_ndvi.png')
[(r['label'], round(r['slope'], 4), round(r['p_value'], 3), r['significant']) for r in t['rows']]
```

```python
[('enero', -0.0003, 0.697, False), ('febrero', 0.0007, 0.65, False), ('marzo', 0.0015, 0.119, False),
 ('abril', 0.0004, 0.795, False), ('mayo', 0.0009, 0.516, False), ('junio', 0.0012, 0.243, False),
 ('julio', 0.0013, 0.27, False), ('agosto', 0.0019, 0.005, True), ('septiembre', 0.002, 0.023, True),
 ('octubre', 0.001, 0.399, False), ('noviembre', 0.0011, 0.436, False), ('diciembre', 0.0005, 0.516, False)]
```

El NDVI medio del parque sube en todos los meses salvo enero, pero la subida solo es significativa (p < 0,05) a
finales del verano: unas +0,002 unidades por año en agosto y septiembre. Cada fila trae también `n` (años con
datos), `tau`, `z` e `intercept`; `t['yearly']` tiene los valores anuales de cada mes. La gráfica muestra esos valores
y la recta de Sen de cada mes:

![Tendencias mensuales del NDVI de MODIS de 2005 a 2024 en el Parque Nacional de Sierra Nevada](images/tendencias_ndvi.png)

**En cada píxel.** El mapa de la pendiente de Sen del NDVI anual, solo donde la tendencia es significativa:

```python
mo.trend_map(sn, 'NDVI', 'Modis', '2005-01-01', '2024-12-31', step='annual', output='slope', alpha=0.05,
             thumbnail='tendencia_ndvi_anual.png')
```

![Pendiente de Sen del NDVI anual de MODIS de 2005 a 2024, solo los píxeles con p < 0,05: verde, aumento; rojo, descenso](images/tendencia_ndvi_anual.png)

Verde: aumento; rojo: descenso; en blanco, los píxeles sin tendencia significativa. Con valores, en GeoTIFF:

```python
d = mo.download_trend(sn, 'NDVI', 'Modis', '2005-01-01', '2024-12-31', step='annual', path='tendencia_ndvi_anual.tif')
d['bands']    # ['slope', 'tau', 'z', 'p_value', 'intercept', 'n']
d['unit']     # '[unitless] / year'
```

Para un mes o un bloque de 16 días: `step='monthly', part=8` (agosto) o `step='16-day', part=14` (días 209-224).
`output` elige la banda del mapa de teselas: `'slope'`, `'tau'`, `'z'`, `'p_value'`, `'intercept'` o `'n'`.

## 9. Comparar dos periodos

El NDVI de cada mes en 2020-2024 frente a 2005-2009:

```python
c = mo.compare_series(sn, 'NDVI', 'Modis', '2005-01-01', '2009-12-31',     # periodo de referencia
                      '2020-01-01', '2024-12-31',                          # el otro periodo
                      step='monthly', csv='comparacion_ndvi.csv', chart='comparacion_ndvi.png')
c['profile'][:2]
```

```python
[{'region': 'Sierra Nevada', 'part': 1, 'key': 'm01', 'label': 'enero', 'reference': 0.4954, 'other': 0.4953,
  'difference': -0.0002, 'n_reference': 5, 'n_other': 5},
 {'region': 'Sierra Nevada', 'part': 2, 'key': 'm02', 'label': 'febrero', 'reference': 0.4681, 'other': 0.4829,
  'difference': 0.0149, 'n_reference': 5, 'n_other': 5}]
```

![NDVI mensual medio de MODIS en 2005-2009 y en 2020-2024 en el Parque Nacional de Sierra Nevada](images/comparacion_ndvi.png)

`c['rows']` tiene los valores de cada año de los dos periodos. El mapa de la diferencia (la mediana de 2020-2024 menos
la de 2005-2009):

```python
mo.compare_map(sn, 'NDVI', 'Modis', '2005-01-01', '2009-12-31', '2020-01-01', '2024-12-31',
               metric='median', thumbnail='diferencia_ndvi.png')
mo.download_comparison(sn, 'NDVI', 'Modis', '2005-01-01', '2009-12-31', '2020-01-01', '2024-12-31',
                       metric='median', path='diferencia_ndvi.tif')     # bandas difference, reference, other
```

![Diferencia de la mediana del NDVI de MODIS entre 2020-2024 y 2005-2009: verde, aumento; rojo, descenso](images/diferencia_ndvi.png)

### Severidad de un incendio

El incendio de agosto de 2023 en el Parque Nacional del Teide, con Sentinel-2 (ver
[Conceptos](Conceptos#severidad-de-incendios-dnbr)):

```python
s = mo.burn_severity({'wdpa_id': 389013}, 'Sentinel-2', '2023-05-15', '2023-08-14',   # antes
                     '2023-09-15', '2023-11-30', path='severidad.tif', csv='severidad.csv')   # después
s['burned_ha']                                  # {'El Teide': 956.4}: hectáreas con dNBR >= 0,1
[(r['label'], round(r['ha'])) for r in s['classes'] if r['class'] >= 1]
# [('Severidad baja', 559), ('Severidad moderada-baja', 318), ('Severidad moderada-alta', 79), ('Severidad alta', 0)]
```

## 10. Leer los GeoTIFF

Con GDAL (viene en el entorno de conda) o rasterio:

```python
from osgeo import gdal
ds = gdal.Open('tendencia_ndvi_anual.tif')
nombres = [ds.GetRasterBand(i + 1).GetDescription() for i in range(ds.RasterCount)]   # slope, tau, ...
pendiente = ds.GetRasterBand(1).ReadAsArray()        # NoData: -9999
```

## 11. Exportar a Google Drive

Para mapas grandes a resolución completa o series muy largas. Earth Engine los calcula sin límite de tiempo y los
deja en una carpeta de tu Google Drive:

```python
tarea = mo.export_image(sn, 'NDVI', 'Sentinel-2', '2023-01-01', '2023-12-31', metric='median',
                        resolution=10, folder='MonitorEO')
mo.task_status(tarea['operation'])     # {'state': 'RUNNING', 'progress': 0.4, ...} hasta 'SUCCEEDED'

mo.time_series_to_drive(sn, 'NDVI', 'Sentinel-2', '2017-04-01', '2023-12-31', step='daily', folder='MonitorEO')
```

Las tareas también se ven en https://code.earthengine.google.com/tasks.

## 12. Varias variables para un modelo: recetas

`download_variables` descarga varias variables y métricas en **rejillas alineadas** (mismo CRS, mismos bordes,
NoData −9999) sobre un área de estudio y, con un píxel más grueso, sobre las ecorregiones que toca. Es lo que usa
[eHabitat+](https://github.com/javimarlop/eHabpy) para preparar sus variables de entrada. La receta es un YAML (o un
diccionario):

```yaml
crs: auto                                   # UTM del centro del área, o p. ej. EPSG:25830
study: {resolution: 10, buffer: 500}        # área de estudio: rectángulo + 500 m, descarga directa
ecoregion: {resolution: 100, drive: true}   # opcional: ecorregiones que toca, vía Google Drive
period: ['2021-01-01', '2023-12-31']
quality: {clouds: true, water: true, snow: true, aerosols: true, cloud_score: 0.6}
variables:
  - {index: NDVI, sensor: Sentinel-2, metric: [p95, p5]}                       # un fichero por métrica
  - {index: LST, sensor: Modis, temporal: annual, metric: max, interannual: median}
  - {name: pendiente, image: COPERNICUS/DEM/GLO30_2024_1, band: DEM, terrain: slope}  # cualquier imagen de Earth Engine
```

Primero, un ensayo (`dry_run`) para ver el tamaño de las rejillas y el número de imágenes:

```python
p = mo.download_variables('receta.yaml', {'wdpa_id': 389011}, 'variables', dry_run=True)
p['grids']['study']       # {'crs': 'EPSG:32630', 'resolution': 10.0, 'width': 7962, 'height': 3102,
                          #  'pixels': 24698124, 'mb_per_variable': 94.22, ...}
[f['file'] for f in p['files']]
# ['1_NDVI_S2_p95.tif', '2_NDVI_S2_p5.tif', '3_LST_MODIS_annual-max_median.tif', '4_pendiente.tif']
```

Y después la descarga:

```python
mo.download_variables('receta.yaml', 'area_estudio.gpkg', 'variables', log=print)
```

- Las variables del área de estudio quedan en `variables/` y las de las ecorregiones en `variables/ecoregion/`, con
  sus polígonos en `ecoregions.gpkg`.
- `monitoreo.json` guarda con qué se hizo cada fichero: al repetirlo solo se descarga lo que haya cambiado
  (`overwrite=True` lo descarga todo).
- Las rejillas con `drive: true` se exportan a Google Drive (sin límite de tamaño) y se importan desde Google Drive
  para escritorio al terminar. Si se interrumpe, al repetirlo se esperan las exportaciones en curso en vez de
  lanzarlas otra vez.

## 13. Otros datos de Earth Engine

Todas las funciones aceptan, en lugar de una variable del catálogo, una colección o una imagen de Earth Engine:

```python
mo.time_series(sn, collection='IDAHO_EPSCOR/TERRACLIMATE', band='pr', start='2000-01-01', end='2023-12-31',
               step='annual', metric='sum')                                   # precipitación anual
mo.region_stats(sn, image='COPERNICUS/DEM/GLO30_2024_1', band='DEM', terrain='slope')   # pendiente del terreno
```

## 14. Sin Earth Engine: en tu ordenador

Las series temporales y los mapas en GeoTIFF de Sentinel-2 y Landsat se calculan también en tu ordenador, sin cuenta
ni credenciales, con los datos abiertos de Microsoft Planetary Computer: `where='local'` (por defecto, `'gee'`).
`plan` dice antes dónde se calcula y qué credenciales hacen falta y, en tu ordenador, cuántas imágenes y megas va a
leer; cada resultado lo repite (`where`, `computed_on`, `credentials`, `notes`). Las regiones son rectángulos,
puntos, GeoJSON o ficheros (las áreas protegidas y las ecorregiones se buscan en Earth Engine).

```python
caja = {'bbox': [-3.62, 36.86, -3.50, 36.93]}
mo.plan(caja, 'NDVI', 'Sentinel-2', '2024-06-01', '2024-07-31', step='monthly', where='local')
# {'where': 'local', 'computed_on': 'on this computer', 'credentials': 'none', 'images': 13, 'read_mb': 46.6, ...}
ts = mo.time_series(caja, 'NDVI', 'Sentinel-2', '2024-06-01', '2024-07-31', step='monthly', where='local')
[(r['date'], round(r['value'], 3)) for r in ts['rows']]   # [('2024-06-01', 0.304), ('2024-07-01', 0.273)]
mo.download_image(caja, 'NDVI', 'Landsat', '2024-06-01', '2024-08-31', path='ndvi.tif', where='local')
mo.where_info('gee')   # {'computed_on': "in Google's cloud (Google Earth Engine)", 'credentials': 'a Google account ...'}
```

Con las mismas imágenes da los mismos valores que Earth Engine, con tres diferencias: las nubes de Sentinel-2 se quitan con la clasificación SCL
(Cloud Score+ solo está en Earth Engine), Sentinel-2 antes del 25 de enero de 2022 difiere en torno a 0,01 de NDVI (Planetary
Computer tiene otros procesados) y a Planetary Computer le faltan algunas imágenes. En este ejemplo, Earth Engine da 0,288 y 0,273: la diferencia de junio
son las nubes (Cloud Score+ en Earth Engine, SCL en tu ordenador).

## Referencia

| Función | Qué hace | Devuelve |
|---|---|---|
| `init(project)` | Conecta con Earth Engine | el proyecto |
| `where_info(where)`, `plan(region, ..., where)` | Dónde se calcula, qué credenciales necesita y, en tu ordenador, qué lee | dict |
| `about(lang)` | Descripción, agradecimientos, logotipos y enlaces | dict |
| `list_variables(sensor, text)` | Variables del catálogo | lista |
| `describe_variable(variable, sensor)` | Todo sobre una variable | dict |
| `find_protected_areas(text)` | Áreas protegidas de WDPA por nombre | lista |
| `time_series(region, variable, sensor, start, end, step, metric, stat, ...)` | Serie temporal | `rows`, `csv`, `chart`, `scale`, `unit`, `title` |
| `map_layer(region, variable, sensor, start, end, metric, temporal, ...)` | Teselas del mapa | `url`, `min`, `max`, `palette`, `bounds`, `thumbnail` |
| `thumbnail(...)` | Vista previa del mapa | PNG (bytes) |
| `composite_image(...)` | La imagen de Earth Engine del mapa | `(ee.Image, ee.FeatureCollection)` |
| `region_stats(...)` | Estadísticas del mapa por polígono | `rows`, `scale`, `unit` |
| `download_image(..., path)` | Mapa en GeoTIFF | `file`, `grid`, `resolution`, ... |
| `trend_table(..., step, alpha)` | Tendencias de la región | `rows`, `yearly`, `csv`, `chart` |
| `trend_map(..., step, part, output, alpha)` | Teselas del mapa de tendencias | como `map_layer` |
| `download_trend(..., step, part, path)` | Tendencias por píxel en GeoTIFF | `file`, `bands`, ... |
| `compare_series(..., other_start, other_end, step)` | Comparación de periodos | `profile`, `rows`, `csv`, `chart` |
| `compare_map(...)` / `download_comparison(..., path)` | Mapa de la diferencia | como `map_layer` / `download_image` |
| `burn_severity(region, sensor, start, end, other_start, other_end, path, csv)` | Severidad de un incendio (dNBR, clases del USGS) | `classes`, `burned_ha`, `file` |
| `export_image(...)` / `time_series_to_drive(...)` | Exportaciones a Google Drive | `operation`, `file`, `folder` |
| `task_status(operation)` | Estado de una exportación | `state`, `progress`, `error` |
| `download_variables(recipe, area, folder, ...)` | Receta de variables en GeoTIFF | resumen |

Cada función tiene su documentación completa: `help(mo.time_series)`.
