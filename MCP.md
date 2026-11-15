*[English version](MCP-server)*

# Servidor MCP: MonitorEO en Claude y otros modelos de lenguaje

El [Model Context Protocol](https://modelcontextprotocol.io) (MCP) permite a un asistente de IA usar herramientas
externas. Con el servidor MCP de MonitorEO, le preguntas a Claude (u otro asistente compatible) en lenguaje natural,
por ejemplo *"¿Ha cambiado el NDVI de verano del Parque Nacional de Doñana en los últimos 20 años?"*, y el asistente
busca el área, elige la variable, lanza el cálculo en Earth Engine (con la cuenta compartida de MonitorEO o con la
tuya) y te explica el resultado, con la
tabla, la gráfica y los ficheros.

Las funciones son las mismas que las de [Python](Python): el asistente no inventa los datos, los calcula con
MonitorEO. Conviene revisar qué herramienta ha llamado y con qué opciones (los clientes lo muestran).

**¿Sin Claude ni otro servicio de IA?** El [asistente para gestores](Asistente) usa este servidor desde un chat en una
ventana propia, con un modelo de lenguaje abierto en tu ordenador (Ollama). Muestra los resultados y los mapas sin
interpretarlos y los reúne en un informe para imprimir o guardar en PDF.

## Instalación

**¿No has usado nunca Python ni una terminal?** Sigue la [instalación paso a paso](Instalación-paso-a-paso), para
Windows y macOS, desde la cuenta de Earth Engine hasta la primera pregunta a Claude.

1. Instala el entorno de Python de MonitorEO y, para usar tu cuenta de Earth Engine, autentícate
   ([Primeros pasos](Primeros-pasos)).
2. Busca la ruta de la orden `monitoreo` del entorno:

   ```bash
   conda activate monitoreo
   which monitoreo        # macOS y Linux: p. ej. /Users/ana/miniforge3/envs/monitoreo/bin/monitoreo
   where monitoreo        # Windows: p. ej. C:\Users\ana\miniforge3\envs\monitoreo\Scripts\monitoreo.exe
   ```

3. Añade el servidor a tu asistente (abajo).

### Claude Desktop

En Claude Desktop: **Settings > Developer > Edit Config** (Configuración > Desarrollador), desde el menú de la
aplicación (macOS: menú **Claude**; Windows: menú **☰** > **File**), que abre la carpeta de
`claude_desktop_config.json`
(en macOS, `~/Library/Application Support/Claude/`; en Windows, `%APPDATA%\Claude\`). Añade `monitoreo` dentro de
`mcpServers`, con tu ruta y tu proyecto, sin borrar lo que ya tenga el fichero (p. ej. `"preferences"`):

```json
{
  "mcpServers": {
    "monitoreo": {
      "command": "/Users/ana/miniforge3/envs/monitoreo/bin/monitoreo",
      "args": ["mcp"],
      "env": {
        "EE_PROJECT": "mi-proyecto-ee",
        "MONITOREO_OUTPUT": "/Users/ana/MonitorEO",
        "PYTHONNOUSERSITE": "1"
      }
    }
  }
}
```

En Windows, las barras de la ruta van dobladas: `"C:\\Users\\ana\\miniforge3\\envs\\monitoreo\\Scripts\\monitoreo.exe"`.

Cierra Claude Desktop del todo (macOS: `Cmd+Q`; Windows: **☰ > File > Exit**, no basta con cerrar la ventana) y
vuelve a abrirlo. MonitorEO aparece en el botón **+** de la caja de texto > **Connectors** (Conectores).

### Claude Code

```bash
claude mcp add monitoreo -e EE_PROJECT=mi-proyecto-ee -e PYTHONNOUSERSITE=1 -- /ruta/a/envs/monitoreo/bin/monitoreo mcp
```

### Otros clientes

Cualquier cliente MCP que lance servidores locales (stdio) vale, con la orden `monitoreo`, el argumento `mcp` y las
variables de entorno de arriba.

### Variables de entorno

| Variable | Para qué |
|---|---|
| `EE_PROJECT` | Proyecto de Google Cloud registrado en Earth Engine, para calcular con tu cuenta (la de `earthengine authenticate`). Sin ella, el servidor calcula con la cuenta compartida de MonitorEO, que no exporta a Google Drive. También se puede dar en la conversación ("conéctate al proyecto ..."), con la herramienta `connect`. |
| `MONITOREO_OUTPUT` | Carpeta de los CSV, PNG y GeoTIFF que genera (por defecto `~/MonitorEO`) |
| `MONITOREO_EECU_LIMIT` | Cuota mensual de EECU de tu proyecto: `Community` (por defecto, 150 EECU-h), `Contributor`, `Partner` o un número de EECU-h ([Conceptos](Conceptos#eecu-gastados-este-mes)) |
| `PYTHONNOUSERSITE` | `1` evita que paquetes instalados con `pip install --user` sustituyan a los del entorno |

### Siempre la última versión

Al arrancar, `monitoreo mcp` comprueba si hay una versión más reciente en GitHub y, si la hay, la instala en su
entorno y arranca con ella. Sin conexión, arranca con la instalada. `monitoreo mcp --no-update` se salta la
comprobación. Una copia de desarrollo (`pip install -e`) no se actualiza.

## Ejemplos

Peticiones de ejemplo. Entre corchetes, la herramienta que usa el asistente y con qué opciones. Los datos son
resultados reales de MonitorEO; la redacción de las respuestas variará según el asistente.

**Encontrar el área**

> ¿Qué áreas protegidas se llaman Doñana?

[`find_protected_areas`, texto `Doñana`] Hay varias figuras con límites distintos: la ZEC (WDPA 555588792, 1139 km²),
el Parque Nacional (389012, 534 km²), el Parque Natural (349268, 682 km²), el sitio Ramsar...

**Serie temporal**

> Dame el NDVI mensual de MODIS de 2023 en el Parque Nacional de Doñana, con la gráfica y el CSV.

[`time_series`, región `{"wdpa_id": 389012}`, NDVI, Modis, 2023-01-01 a 2023-12-31, paso mensual] El NDVI medio baja
de 0,51 en enero a 0,28 en julio y agosto, y se recupera hasta 0,48 en diciembre. Octubre solo tiene una imagen
válida. El CSV y la gráfica están en `~/MonitorEO`.

**Tendencias**

> ¿Ha subido la temperatura de superficie de Doñana entre 2005 y 2024?

[`trend_table`, LST, Modis, 2005-01-01 a 2024-12-31, paso anual] La herramienta devuelve:

```json
{
 "title": "LST Modis | 2005-01-01 / 2024-12-31 | trends of the annual mean, spatial mean",
 "unit": "[ºC]",
 "scale": 1000.0,
 "csv": "/Users/ana/MonitorEO/trend_LST_Modis_annual_2005-01-01_2024-12-31_20261028-224359.csv",
 "chart": "/Users/ana/MonitorEO/trend_LST_Modis_annual_2005-01-01_2024-12-31_20261028-224359.png",
 "slope_unit": "[ºC] / year",
 "trends": [
  {"region": "Doñana", "key": "all", "label": "year", "n": 20, "tau": 0.063, "z": 0.389, "p_value": 0.697,
   "significant": false, "slope": 0.0252, "intercept": 32.92, "first_year": 2005, "last_year": 2024}
 ]
}
```

y el asistente lo resume: la temperatura de superficie diurna media sube unos 0,025 ºC por año (0,5 ºC en 20 años),
pero la tendencia no es significativa (p = 0,70): con esa variabilidad entre años no se puede afirmar que haya
subido. Puede seguir: *"¿Y por meses?"* (`step` mensual) o *"Hazme el mapa de la tendencia de agosto"*
(`download_trend`).

**Más peticiones que funcionan bien**

- *"Compara el NDVI de cada mes de 2020-2024 con el de 2005-2009 en el Parque Nacional de Sierra Nevada."*
  (`compare_series`)
- *"Descarga en GeoTIFF la mediana del NDVI de Sentinel-2 del verano de 2023 en un círculo de 2 km alrededor de
  37.13, -3.42."* (`download_image`)
- *"Haz el mapa del NBR de Landsat de 2006 en el Parque Nacional de Sierra Nevada y, con él, el color verdadero de las
  mismas imágenes, para ver si sus valores más bajos son una zona quemada, suelo desnudo o nieve."* (`map_layer` y
  `rgb_map` con los mismos argumentos; `download_rgb` para el GeoTIFF del color verdadero:
  [Conceptos](Conceptos#color-verdadero-rgb-de-las-imágenes))
- *"Estadísticas de la temperatura de superficie de julio de 2023 en los parques nacionales de Sierra Nevada y
  Doñana."* (`region_stats`, región `{"wdpa_id": [389011, 389012]}`)
- *"NDVI anual de MODIS desde 2015 en el Parque Nacional de Sierra Nevada, solo por encima de 1.500 m y donde llueve
  menos de 600 mm al año."* (`time_series` con `where`: [Conceptos](Conceptos#filtrar-el-área-de-estudio))
- *"La mediana de los años del NDSI y el NDVI mensuales de Sentinel-2 de 2018 a 2024 en el Parque Nacional de Sierra
  Nevada, en dos ejes."* (`time_series` con `doy: true`, `interannual: "median"`, `other_variable: "NDVI"` y
  `quality: {"snow": "auto"}`; cada eje del mínimo al máximo de su variable:
  [Conceptos](Conceptos#perfil-estacional-de-una-o-dos-variables))
- *"NDVI anual de Sentinel-2 desde 2018 en el Parque Nacional de Sierra Nevada, sin las masas de agua ni los pueblos
  de CORINE 2018."* (`time_series` con una máscara de usos del suelo en `where`, después de `landcover_maps`:
  [Conceptos](Conceptos#máscara-de-usos-del-suelo))
- *"Calcula la severidad del incendio de agosto de 2023 en el Parque Nacional del Teide con el dNBR de
  Sentinel-2."* (`burn_severity`)
- *"Severidad de ese incendio con el RdNBR y las clases de Miller y Thode, de mayo a agosto de 2023 y un año
  después; y con MODIS Aqua."* (`burn_severity` con `index: "RdNBR"`; para Aqua, `sensor: "Modis"` y
  `collection: "MODIS/061/MYD09GA"`)
- *"Dame el perímetro de ese incendio para usarlo como área de estudio, y la serie del NDVI de los dos años
  siguientes dentro de él."* (`burn_severity` con `perimeter: true`, que escribe un GeoPackage; después `time_series`
  con la región `{"file": <perimeter>, "name_field": "region"}`:
  [Conceptos](Conceptos#perímetro-de-la-superficie-quemada))
- *"Exporta a mi Drive el NDVI de Sentinel-2 de 2023 del Parque Natural de Sierra Nevada a 10 m"* y después *"¿Ha
  terminado?"* (`export_image_to_drive`, `task_status`)
- *"Prepara las variables de entrada de un modelo: NDVI p5 y p95 de Sentinel-2 y LST máxima anual de MODIS de 2021 a
  2023 sobre el Parque Nacional de Sierra Nevada; primero dime cuánto ocuparían."* (`download_variables`, con
  `dry_run`)

## Otros datos de Earth Engine

Además de las variables del catálogo, las herramientas que calculan aceptan cualquier imagen o colección de imágenes de
Earth Engine por su ID, en lugar de `variable` y `sensor`: `collection` (imágenes con fechas) o `image` (una imagen
fija, o una colección de teselas sin fechas), con `band` y, si hace falta, `band_scale`, `band_offset`, `unit` (en
UDUNITS) y, con `image`, `terrain` (ver [Conceptos](Conceptos#datos-de-earth-engine-por-su-id)). El asistente lee
primero el ID con `describe_asset`: si es una imagen o una colección, sus bandas con su unidad y escala, sus fechas y
cómo citarlo. Encuentra los conjuntos de datos del
[catálogo de la comunidad de GEE](Conceptos#catálogo-de-la-comunidad-de-gee) con `community_themes` y
`community_datasets`, de la copia de su índice en MonitorEO (sin Earth Engine). Dale el ID cuando lo sepas (está en la
página del conjunto de datos): el asistente no debe inventarse uno, y `describe_asset` dice cuándo no existe o la cuenta
no puede leerlo.

> Precipitación anual de TerraClimate (IDAHO_EPSCOR/TERRACLIMATE, banda pr) en el Parque Nacional de Sierra Nevada de
> 1991 a 2020.

[`describe_asset`, `IDAHO_EPSCOR/TERRACLIMATE`: una colección con fechas, cuya banda `pr` es la precipitación de cada
mes, en mm; después `time_series`, región `{"wdpa_id": 389011}`, `collection` `IDAHO_EPSCOR/TERRACLIMATE`, `band`
`pr`, `unit` `mm month-1`, de 1991-01-01 a 2020-12-31, paso anual, métrica `sum`] La precipitación anual de cada año,
en `mm`, con el CSV y la gráfica, y las referencias de TerraClimate (Abatzoglou et al., 2018).

> Temperatura media anual de WorldClim (WORLDCLIM/V1/BIO, banda bio01) en el Parque Nacional de Sierra Nevada.

[`describe_asset`: una imagen, cuya banda `bio01` está guardada en décimas de °C; después `region_stats` con `image`
`WORLDCLIM/V1/BIO`, `band` `bio01`, `band_scale` 0.1 y `unit` `degC`]

> ¿Qué modelos de elevación tiene el catálogo de la comunidad de GEE? Descarga la pendiente de FABDEM en un círculo de
> 1,5 km alrededor de 37.13, -3.42.

[`community_themes`, después `community_datasets` con el tema `Elevation and Bathymetry`; `describe_asset` de
`projects/sat-io/open-datasets/FABDEM`: una colección de teselas sin fechas, así que `image`; `download_image` con
`image` `projects/sat-io/open-datasets/FABDEM`, `band` `b1` y `terrain` `slope`, sin `unit`]

- Las respuestas llevan las referencias y créditos de los datos: los del catálogo de datos de Earth Engine, de su ficha;
  los del catálogo de la comunidad de GEE, el conjunto de datos con su página y licencia y el propio catálogo (Roy et
  al., 2026); y las líneas de crédito de los datos Copernicus Sentinel, el Copernicus DEM y Landsat, también en sus
  conjuntos de datos que no están en el catálogo de MonitorEO.
- La pendiente y la orientación (`terrain`) están en grados, sea cual sea la unidad de la banda: su unidad es `degree`.
  No indiques `unit`, o indica `degree`: los `m` de un MDE, que da `describe_asset` en sus `arguments`, dan un error.
- Un ID dado como `variable`, aunque lleve `sensor`, da un error que dice que se indique como `collection` o `image`,
  con `band`; `describe_variable` de un ID dice que se use `describe_asset`.
- `community_datasets` da todos los conjuntos de datos de un tema (algunos tienen más de 100), o como mucho `limit`:
  pide los que tienen unas palabras (`text`) o los de un tipo (`kind`) para acotarlos.
- Una `image` no tiene series temporales, tendencias ni comparaciones, y ninguno de estos datos tiene filtros por píxel
  (`quality`) ni color verdadero. Las condiciones de `where` siguen siendo variables del catálogo.
- Con la cuenta compartida, solo datos públicos: tus propios *assets* necesitan tu proyecto (`EE_PROJECT` o la
  herramienta `connect`).

## Consejos

- Cuanto más concreta la petición, mejor: variable, sensor, región (mejor con su ID de WDPA), periodo y paso.
- Las series largas sobre áreas grandes tardan minutos: pide paso mensual o anual, o la exportación a Google Drive.
- Pide el CSV para comprobar los datos y para usarlos en otros programas.
- Si un valor llama la atención, pregunta cuántas imágenes y píxeles válidos tiene (`n_images`, `n_pixels`).
- Los filtros por píxel están activados por defecto. Para el NDSI pide que no quite la nieve y para el NDWI, que no
  quite el agua (ver [Conceptos](Conceptos#filtros-por-píxel)).
- Pregunta «¿cuántos EECU me quedan este mes?» para ver qué parte de tus EECU de cálculo has gastado. Con la cuenta
  compartida son tus research EECUs (25 EECU-h al mes, solo para investigación): si queda menos del 10 %, las
  respuestas lo avisan, y cuando se acaban hay que pasar a tu cuenta y tu proyecto.

## Herramientas

| Herramienta | Qué hace |
|---|---|
| `about` | Qué es MonitorEO-OBSNEV y quién lo financia |
| `connect` | Conecta con otro proyecto de Earth Engine |
| `eecu_usage` | Tus EECU gastados este mes (con la cuenta compartida, tus research EECUs; con tu cuenta, la cuota de tu proyecto) |
| `list_variables`, `describe_variable` | Variables del catálogo y sus detalles |
| `describe_asset` | Qué es una imagen o colección de Earth Engine, por su ID: imagen o colección (`collection` o `image`), sus bandas con su unidad, escala y píxel, sus fechas, su licencia y cómo citarla |
| `find_datasets` | Búsqueda en el catálogo de datos de Earth Engine por palabras en inglés, fechas y zona (de la copia de su índice: sin Earth Engine) |
| `community_themes`, `community_datasets` | Temas y conjuntos de datos del catálogo de la comunidad de GEE, con su ID (de la copia de su índice: sin Earth Engine) |
| `find_protected_areas` | Áreas protegidas de WDPA por nombre, con su ID (`designation` `ramsar`: solo sitios Ramsar) |
| `find_admin_units` | Unidades administrativas de FAO GAUL 2025 por nombre, con su código |
| `time_series` | Serie temporal (tabla, CSV y gráfica); con `doy`, una línea por año sobre los días del año o, con `interannual` (la métrica entre años) u `other_variable` (una segunda variable del catálogo en el eje derecho, con `other_sensor`), el perfil estacional de una o dos variables; `ylim` y `other_ylim`, los ejes y, p. ej. `[-1, 1]` |
| `map_layer` | Mapa: URL de teselas y vista previa; con `figure: true`, en su lugar, una figura para un informe o un artículo (PNG con retícula, barra de escala, flecha del norte, escala de colores y créditos; su ruta en `file`) |
| `region_stats` | Estadísticas de un mapa en cada polígono (`stats`: media, mediana, mínimo, máximo, `std`, `cv` —coeficiente de variación, %— y percentiles) |
| `download_image` | Mapa en GeoTIFF en el ordenador |
| `region_stats` con `zones`, `transect` | Gradientes: los estadísticos de un mapa en cada franja de altitud (`zones`: `{"variable": "ELEVATION", "sensor": "Copernicus", "breaks": [1500, 2000]}`), y su perfil a lo largo de una línea (`line`: `[[lon, lat], ...]`) con la elevación; cada uno con su gráfico |
| `area_by_class` | Hectáreas y % de cada clase sobre cada polígono: de un mapa de usos del suelo de un año (`landcover`, `year`), del mapa de una variable cortado en unos valores (`breaks`) o de su tendencia en cada píxel (`trend: true`), con un gráfico de barras; con `other_year`, los cambios del mapa de usos del suelo entre los dos años y un diagrama de Sankey |
| `timelapse` | Animación (timelapse): un GIF (`video: true`, también un MP4) con un fotograma por año, mes, 16 días o día con imágenes, con su fecha, y su último fotograma como imagen |
| `rgb_map`, `download_rgb` | Color verdadero de las mismas imágenes y píxeles que un mapa (los argumentos de `map_layer` y `download_image`): URL de teselas y vista previa, o GeoTIFF con las bandas `red`, `green` y `blue`; solo las variables con `rgb` en `list_variables` (Sentinel-2, Landsat y la frecuencia de nubes de MODIS) |
| `download_variables` | Receta de varias variables en GeoTIFF (rejillas alineadas) |
| `trend_table`, `trend_map`, `download_trend` | Tendencias estacionales: tabla, mapa de teselas y GeoTIFF |
| `compare_series`, `compare_map`, `download_comparison` | Comparación de dos periodos: tabla, mapa y GeoTIFF |
| `burn_severity` | Severidad de un incendio: dNBR con las clases del USGS, hectáreas por clase y GeoTIFF; el RBR (`index: "RBR"`), continuo; o el RdNBR (`index: "RdNBR"`) con las clases de Miller y Thode (2007), la superficie que cambió y sus estadísticas, también con MODIS (`sensor: "Modis"`, Terra, o Aqua con `collection: "MODIS/061/MYD09GA"`); con `perimeter: true`, también los polígonos de la superficie quemada en un GeoPackage, para usarlos como región (`burned_min`, `min_ha`) |
| `export_image_to_drive`, `export_time_series_to_drive`, `task_status` | Exportaciones a Google Drive y su estado |

Las opciones de cada herramienta son las de la función de Python del mismo nombre ([Python](Python)); las regiones
son objetos JSON ([Conceptos](Conceptos#regiones)). Las herramientas que calculan aceptan, en lugar de `variable` y
`sensor`, `collection` o `image` con `band`, `band_scale`, `band_offset`, `unit` y `terrain`
([Otros datos de Earth Engine](#otros-datos-de-earth-engine)). Así que `variable` y `sensor` son opcionales, pero las
fechas no: `time_series`, `export_time_series_to_drive`, `trend_table`, `trend_map` y `download_trend` piden `start` y
`end`, y `compare_series`, `compare_map` y `download_comparison`, también `other_start` y `other_end`.
