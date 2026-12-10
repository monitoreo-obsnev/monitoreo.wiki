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

**¿Sin Claude ni otro servicio de IA?** El [asistente de IA](Asistente) usa este servidor desde un chat en una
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
| `EE_PROJECT` | Proyecto de Google Cloud registrado en Earth Engine, para calcular con tu cuenta (la de `earthengine authenticate`). Sin ella, el servidor calcula con la cuenta compartida de MonitorEO, que no exporta a Google Drive. También se puede dar en la conversación ("conéctate al proyecto ..."), con la herramienta `connect`; la herramienta `own_projects` lista tus proyectos («¿qué proyectos de Earth Engine tengo?»). |
| `MONITOREO_OUTPUT` | Carpeta de los CSV, PNG y GeoTIFF que genera (por defecto `~/MonitorEO`) |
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
- *"Índice topográfico de humedad del Parque Nacional de Sierra Nevada, y el NDVI de MODIS solo en sus fondos de valle
  húmedos."* (`region_stats` con `variable: "TWI"`, `sensor: "MERIT Hydro"`, sin fechas; después `time_series` con
  `where` `[{"variable": "TWI", "sensor": "MERIT Hydro", "min": 10}]`:
  [Conceptos](Conceptos#twi-índice-topográfico-de-humedad))
- *"Mapa de los biomas de Andalucía."* (`map_layer` con `variable: "BIOME"`, `sensor: "RESOLVE"`, región
  `{"admin1": 3880}`: la leyenda de las clases de la región en `classes`, en lugar de una escala de colores:
  [Conceptos](Conceptos#ecoregion-y-biome-ecorregiones-y-biomas))
- *"Hectáreas de cada ecorregión del Parque Nacional de Sierra Nevada."* (`area_by_class` con `variable: "ECOREGION"`,
  `sensor: "RESOLVE"`, sin `breaks` ni `trend`: cada ecorregión con su bioma, y en `by_group` las hectáreas de cada
  bioma)
- *"NDVI de cada bioma de España con MODIS en el verano de 2023."* (`region_stats` con `zones`
  `{"variable": "BIOME", "sensor": "RESOLVE"}`, sin `breaks`)
- *"NDVI anual de MODIS desde 2015 solo en el bioma mediterráneo de España."* (`time_series` con la región
  `{"country": "ESP"}` y `where` `[{"variable": "BIOME", "sensor": "RESOLVE", "classes": [12]}]`; o, con la región
  `{"biome_id": 12, "within": {"country": "ESP"}}`, el contorno del bioma dentro de España:
  [Conceptos](Conceptos#biomas))
- *"Clorofila mensual de MODIS en el mar de Alborán en 2020."* (`find_seas` con `text` `Alboran`, después
  `time_series` con la región `{"sea": 3324}`, `variable: "Chl-a"` y `sensor: "Modis"`, la única con datos en mar
  abierto; para el Mediterráneo entero, la lista de sus áreas marinas: [océanos y mares](Conceptos#océanos-y-mares))
- *"Exporta a mi Drive el NDVI de Sentinel-2 de 2023 del Parque Natural de Sierra Nevada a 10 m"* y después *"¿Ha
  terminado?"* (`export_image_to_drive`, `task_status`)
- *"Prepara las variables de entrada de un modelo: NDVI p5 y p95 de Sentinel-2 y LST máxima anual de MODIS de 2021 a
  2023 sobre el Parque Nacional de Sierra Nevada; primero dime cuánto ocuparían."* (`download_variables`, con
  `dry_run`)

## Otros datos de Earth Engine

Además de las variables del catálogo, las herramientas que calculan aceptan cualquier imagen o colección de imágenes de
Earth Engine por su ID, en lugar de `variable` y `sensor`: `collection` (imágenes con fechas) o `image` (una imagen
fija, o una colección de teselas sin fechas), con `band` (una banda, o varias con `band_reducer`) y, si hace falta,
`band_scale`, `band_offset`, `unit` (en UDUNITS) y, con `image` y una banda, `terrain` (ver
[Conceptos](Conceptos#datos-de-earth-engine-por-su-id)). El asistente lee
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

**Varias bandas en un valor.** `band` también es una lista de bandas (o un texto con comas, `"aet,def"`), con
`band_reducer` `"sum"` o `"mean"`, que las combina en un valor en cada píxel: su suma o su media (ver
[Conceptos](Conceptos#varias-bandas-su-suma-o-su-media)). Cada banda se multiplica por `band_scale` y se le suma
`band_offset`, y después se combinan, solo en los píxeles con datos en todas ellas y sobre los píxeles de la primera.
`unit` es la de cada banda, y por tanto la de su suma o su media: una suma de bandas no pasa de una tasa a un total (la
métrica `sum` en el tiempo sí). Con dos bandas o más, `band_reducer` es obligatorio; con una, no se admite, y tampoco
`terrain` con varias:

> La suma de las bandas aet y def de IDAHO_EPSCOR/TERRACLIMATE en el Parque Nacional de Sierra Nevada, anual, de 1991
> a 2020.

[`describe_asset`: `aet` (evapotranspiración real) y `def` (déficit hídrico climático) en mm, guardadas en décimas;
después `time_series` con `collection` `IDAHO_EPSCOR/TERRACLIMATE`, `band` `["aet", "def"]`, `band_reducer` `sum`,
`band_scale` 0.1, `unit` `mm month-1`, paso anual y métrica `sum`] La evapotranspiración potencial de cada año, en `mm`.
El título nombra el reductor y las bandas (*IDAHO_EPSCOR/TERRACLIMATE sum of aet, def*), los ficheros también
(`TERRACLIMATE_sum_aet_def_...`; con más de tres bandas, el reductor, cuántas y la primera y la última, como
`sum12_jan-dec`), y el README dice *the sum of the bands aet and def on each pixel; values × 0.1 + 0 (each band, before
the sum)*.

> La media de bio05 y bio06 de WORLDCLIM/V1/BIO en el Parque Nacional de Sierra Nevada.

[`region_stats` con `image` `WORLDCLIM/V1/BIO`, `band` `["bio05", "bio06"]`, `band_reducer` `mean`, `band_scale` 0.1
y `unit` `degC`: la media de la temperatura máxima del mes más cálido y la mínima del más frío]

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
- Varias bandas sin `band_reducer`, `band_reducer` con una sola banda, una banda repetida o `terrain` con varias dan un
  error antes de Earth Engine, que dice qué hacer
  ([Problemas frecuentes](Problemas-frecuentes#datos-de-earth-engine-por-su-id)).
- `community_datasets` da todos los conjuntos de datos de un tema (algunos tienen más de 100), o como mucho `limit`:
  pide los que tienen unas palabras (`text`) o los de un tipo (`kind`) para acotarlos.
- Una `image` no tiene series temporales, tendencias ni comparaciones, y ninguno de estos datos tiene filtros por píxel
  (`quality`) ni color verdadero. Las condiciones de `where` siguen siendo variables del catálogo.
- Con la cuenta compartida, solo datos públicos: tus propios *assets* necesitan tu proyecto (`EE_PROJECT` o la
  herramienta `connect`).

## Los colores de los mapas

La rampa de colores de cada mapa (`map_layer`, `trend_map`, `compare_map`, `timelapse`, `download_image`,
`download_trend`, `download_comparison`, `rgb_map`, `download_rgb`) se estira entre los percentiles 1 y 99 de sus
propios valores en la región (en una animación, los del mapa de todo el periodo, los mismos en todos los fotogramas), y
su respuesta dice el rango y cómo se calculó (`stretch`; ver [Conceptos](Conceptos#colores-de-los-mapas)). Pide otros límites y el modelo pasa `percentiles` (dos
números, p. ej. `[2, 98]`) o `vmin` y `vmax` (con uno solo, el otro extremo sale de su percentil); `timelapse` con
`same_colours: false` da a cada fotograma su propia rampa. El color verdadero (`rgb_map`, `download_rgb`) toma
por defecto los percentiles 2 y 98, y `map_layer` y `trend_map`, `preview: false` (sin la vista previa PNG). Los mapas
de clases (usos del suelo, ecorregiones, severidad de incendios) mantienen el color de cada clase.

- *"El mapa de la mediana del NDVI de Sentinel-2 del verano de 2023 en el Parque Nacional de Sierra Nevada, con los
  colores entre los percentiles 2 y 98."* (`map_layer` con `percentiles: [2, 98]`)
- *"Una animación del NDVI anual de MODIS de 2001 a 2024 en el parque, cada fotograma con sus propios colores."*
  (`timelapse` con `same_colours: false`)
- *"La frecuencia de nieve de la temporada 2021-22 en toda su escala, de 0 a 100 %."* (`map_layer` con `vmin: 0` y
  `vmax: 100`)

## Recetas de los casos de estudio (skills)

El servidor MCP sirve las **recetas** de los casos de estudio hechos con MonitorEO, para repetirlos o adaptarlos: las
perturbaciones de ocho parques nacionales del proyecto EVEREST (incendios, una helada tardía, un decaimiento de pino
negro, un alud), once casos de estudio de preguntas aplicadas a la gestión (borreguiles y turberas, el pinsapar, el
retamar del Teide, los pinares aclarados, la procesionaria del pino, los microrrefugios nivales y térmicos, los
ungulados y sus pastos, la nieve y el polvo para las acequias de careo, la amortiguación térmica de la vegetación y su
efecto en el clima local) y el método que siguieron (`monitoreo-disturbance-case-study`: comprobar las imágenes, la zona afectada
y su control, la severidad, las anomalías y tendencias, la recuperación con un BACI, la validación y las citas). Cada
receta tiene las llamadas exactas a las herramientas en orden (con el equivalente actual donde una herramienta hace ya
un paso que se hizo a mano), las regiones y periodos, los resultados que cabe esperar con el fichero de cada cifra,
los problemas y las fuentes.

- Son **skills** de la [extensión Skills de MCP](https://modelcontextprotocol.io/extensions/skills/overview)
  (`io.modelcontextprotocol/skills`, con mcp 2): `skills/list` las lista y cada una es el recurso
  `skill://monitoreo/<nombre>/SKILL.md`, que los clientes con skills cargan cuando una tarea lo necesita.
- Para los clientes sin la extensión: la herramienta `recipes` (sin nombre, la lista; con un nombre, su texto), y
  también `monitoreo recipes [NOMBRE]` en la línea de comandos y `mo_recipes()` en R.
- El [asistente](Asistente) las encuentra cuando busca en el manual (también con preguntas en español).
- Cada nuevo caso de estudio hecho con MonitorEO añade su receta.

## Consejos

- Cuanto más concreta la petición, mejor: variable, sensor, región (mejor con su ID de WDPA), periodo y paso.
- Las series largas sobre áreas grandes tardan minutos: pide paso mensual o anual, o la exportación a Google Drive.
- Pide el CSV para comprobar los datos y para usarlos en otros programas.
- Si un valor llama la atención, pregunta cuántas imágenes y píxeles válidos tiene (`n_images`, `n_pixels`).
- Los resultados dicen de qué datos salen sus valores (`data_source`, p. ej. *COPERNICUS/S2_SR_HARMONIZED (Harmonized
  Sentinel-2 MSI, Level-2A (SR))*, también bajo las gráficas) y, si el periodo empieza antes de la primera imagen de los
  datos o termina después de la última de datos que terminaron, `warnings`, que el modelo te cuenta (los de una
  condición de `where` empiezan por «where, the condition on ...»); un periodo que termina antes de la primera imagen,
  cae entre Landsat 5 y Landsat 8 o empieza después de hoy es un error con las fechas de los datos. `describe_variable`
  las da (`data_dates`; ver [Conceptos](Conceptos#las-fechas-de-los-datos)).
- Los filtros por píxel están activados por defecto. Para el NDSI pide que no quite la nieve y para el NDWI, que no
  quite el agua (ver [Conceptos](Conceptos#filtros-por-píxel)).
- Con la cuenta compartida tienes tus research EECUs (25 EECU-h al mes, solo para investigación): cuando se acaban,
  hay que pasar a tu cuenta y tu proyecto (el error lo dice). MonitorEO no muestra los EECU gastados. Cuando Earth
  Engine pone el proyecto en modo restringido, las respuestas lo avisan (`quota_warning`)
  ([Conceptos](Conceptos#eecu-y-research-eecus)).
- Pregunta «¿qué proyectos de Earth Engine tengo?» para ver tus proyectos de Google Cloud registrados en Earth Engine
  (`own_projects`, tras `earthengine authenticate`) y conectar con uno. Google no deja que MonitorEO liste todos tus
  proyectos, así que da los que encuentra (el de `EE_PROJECT` o `earthengine set_project`, los de la CLI de Google
  Cloud, el `ee-<usuario>` que crea el registro de Earth Engine, los de BigQuery y, si uno de ellos tiene activada la
  API Resource Manager, todos), cada uno comprobado en Earth Engine sin calcular: si no está el tuyo, dalo igualmente
  ([Cuenta de Earth Engine](Cuenta-de-Earth-Engine#3-tu-proyecto-en-monitoreo)).

## Herramientas

| Herramienta | Qué hace |
|---|---|
| `about` | Qué es MonitorEO-OBSNEV y quién lo financia |
| `connect` | Conecta con otro proyecto de Earth Engine |
| `save_parameters` | Guarda los parámetros de un análisis en JSON, el mismo en todas las herramientas ([Conceptos](Conceptos#parámetros-de-un-análisis)); las herramientas que escriben ficheros ya los escriben junto a ellos (`parameters` en su respuesta) |
| `apply_parameters` | Lee ese JSON (texto o fichero) y dice qué herramienta lo calcula, con qué argumentos y qué no se puede aplicar, y por qué, sin calcular |
| `own_projects` | Tus proyectos de Google Cloud registrados en Earth Engine (los que encuentra, sin calcular), para conectar con uno; `project`, otro que comprobar |
| `list_variables`, `describe_variable` | Variables del catálogo y sus detalles (`theme` también `terrain`, con el `TWI` de `MERIT Hydro`, y `ecosystems`) |
| `list_classes` | Las clases de una capa categórica (`variable` `ECOREGION` o `BIOME`, `sensor` `RESOLVE` por defecto): su código (para `classes` o `exclude` de `where` y `classes` de `zones`), nombre, color y, en las ecorregiones, su bioma; `text` las busca por su nombre, `limit` y `lang` (`es`: los biomas en español). Sin Earth Engine |
| `describe_asset` | Qué es una imagen o colección de Earth Engine, por su ID: imagen o colección (`collection` o `image`), sus bandas con su unidad, escala y píxel, sus fechas, su licencia y cómo citarla |
| `find_datasets` | Búsqueda en el catálogo de datos de Earth Engine por palabras en inglés, fechas y zona (de la copia de su índice: sin Earth Engine) |
| `community_themes`, `community_datasets` | Temas y conjuntos de datos del catálogo de la comunidad de GEE, con su ID (de la copia de su índice: sin Earth Engine) |
| `find_protected_areas` | Áreas protegidas de WDPA por nombre, con su ID (`designation` `ramsar`: solo sitios Ramsar) |
| `find_admin_units` | Unidades administrativas de FAO GAUL 2025 por nombre, con su código; nivel 3, los municipios de España (IGN) |
| `find_seas` | [Océanos y mares](Conceptos#océanos-y-mares) (las áreas marinas de la OHI, Marine Regions) por su nombre en inglés, con su MRGID, área y límites (sin Earth Engine) |
| `find_burnt_areas` | Áreas quemadas de EFFIS (de 2000 a hoy) que tocan una región o en un país, de mayor a menor, con su fecha, hectáreas y lugar, y la región del perímetro de cada una, `{"effis_id": ID}` ([perímetros oficiales](Conceptos#perímetros-oficiales)) |
| `time_series` | Serie temporal (tabla, CSV y gráfica); con `doy`, una línea por año sobre los días del año o, con `interannual` (la métrica entre años) u `other_variable` (una segunda variable del catálogo en el eje derecho, con `other_sensor`), el perfil estacional de una o dos variables; `ylim` y `other_ylim`, los ejes y, p. ej. `[-1, 1]` |
| `map_layer` | Mapa: URL de teselas y vista previa; con `figure: true`, en su lugar, una figura para un informe o un artículo (PNG con retícula, barra de escala, flecha del norte, escala de colores y créditos; su ruta en `file`). Una capa categórica (`ECOREGION`, `BIOME`) tiene el color de cada clase y, en lugar de la escala de colores, la leyenda de las clases de la región (`classes`), también en la figura |
| `region_stats` | Estadísticas de un mapa en cada polígono (`stats`: media, mediana, mínimo, máximo, `std`, `cv` —coeficiente de variación, %— y percentiles); de una capa categórica, la clase mayoritaria (`mode`, por defecto, con `mode_label`, su código y nombre) y `count` |
| `download_image` | Mapa en GeoTIFF en el ordenador; `crs` `auto`: la zona UTM de la región, o EPSG:6933 si abarca más de 40° de longitud ([Conceptos](Conceptos#proyección-de-los-cálculos)). Una capa categórica da los códigos de sus clases, con la leyenda de las del fichero (`classes`) y su README |
| `region_stats` con `zones`, `transect` | Gradientes: los estadísticos de un mapa en cada franja de altitud (`zones`: `{"variable": "ELEVATION", "sensor": "Copernicus", "breaks": [1500, 2000]}`; también del `TWI`) o, sin `breaks`, en cada clase de una capa categórica (`{"variable": "BIOME", "sensor": "RESOLVE"}`, y `classes` para quedarse con algunas), y su perfil a lo largo de una línea (`line`: `[[lon, lat], ...]`) con la elevación (no de una capa categórica); cada uno con su gráfico |
| `area_by_class` | Hectáreas y % de cada clase sobre cada polígono: de un mapa de usos del suelo de un año (`landcover`, `year`), del mapa de una variable cortado en unos valores (`breaks`), de su tendencia en cada píxel (`trend: true`) o de las clases de una capa categórica (`variable` `ECOREGION` o `BIOME` y `sensor` `RESOLVE`, sin `breaks` ni `trend`: las ecorregiones con su bioma, y `by_group`, las hectáreas de cada bioma), con un gráfico de barras; con `other_year`, los cambios del mapa de usos del suelo entre los dos años y un diagrama de Sankey |
| `timelapse` | Animación (timelapse): un GIF (`video: true`, también un MP4) con un fotograma por año, mes, 16 días o día con imágenes, con su fecha y los mismos colores en todos (los del mapa del periodo, `percentiles`; `same_colours: false`, cada fotograma los suyos), y su último fotograma como imagen |
| `rgb_map`, `download_rgb` | Color verdadero de las mismas imágenes y píxeles que un mapa (los argumentos de `map_layer` y `download_image`): URL de teselas y vista previa, o GeoTIFF con las bandas `red`, `green` y `blue`; solo las variables con `rgb` en `list_variables` (Sentinel-2, Landsat y la frecuencia de nubes de MODIS) |
| `download_variables` | Receta de varias variables en GeoTIFF (rejillas alineadas) |
| `trend_table`, `trend_map`, `download_trend` | Tendencias estacionales: tabla, mapa de teselas y GeoTIFF |
| `anomalies` | [Anomalías estandarizadas](Conceptos#anomalías-estandarizadas): la z de cada paso frente a la misma parte del año en un periodo de referencia, y los episodios de pasos anómalos consecutivos; `compare_map` y `download_comparison` con `z` las cartografían |
| `compare_series`, `compare_map`, `download_comparison` | Comparación de dos periodos: tabla, mapa y GeoTIFF |
| `burn_severity` | Severidad de un incendio: dNBR con las clases del USGS, hectáreas por clase y GeoTIFF; el RBR (`index: "RBR"`), continuo; o el RdNBR (`index: "RdNBR"`) con las clases de Miller y Thode (2007), la superficie que cambió y sus estadísticas, también con MODIS (`sensor: "Modis"`, Terra, o Aqua con `collection: "MODIS/061/MYD09GA"`); con `perimeter: true`, también los polígonos de la superficie quemada en un GeoPackage, para usarlos como región (`burned_min`, `min_ha`) |
| `image_count` | Imágenes y observaciones válidas de cada paso de un periodo, después de los filtros por píxel, para elegir un periodo ([Conceptos](Conceptos#filtros-por-píxel)) |
| `recovery_metrics`, `recovery_map`, `control_ring` | Severidad y recuperación tras una perturbación (Marcos et al., 2023) en el área afectada, su control y su diferencia (`ring: true`: un anillo de control alrededor de la región), en cada píxel (GeoTIFF), y el anillo de control en un fichero vectorial ([Conceptos](Conceptos#recuperación-tras-una-perturbación)) |
| `publish_report` | Publica un informe con los ficheros de los resultados en el [visor de resultados](Visor-de-resultados#desde-el-asistente-mcp) |
| `export_image_to_drive`, `export_time_series_to_drive`, `task_status` | Exportaciones a Google Drive y su estado |

Las opciones de cada herramienta son las de la función de Python del mismo nombre ([Python](Python)), también
`percentiles`, `vmin` y `vmax` de las que hacen mapas ([los colores de los mapas](#los-colores-de-los-mapas)); las
regiones son objetos JSON ([Conceptos](Conceptos#regiones)), también un bioma de RESOLVE (`{"biome_id": 12}`, o
`{"biome_at": [lon, lat]}`) y cualquier región solo dentro de otra (`{"biome_id": 12, "within": {"country": "ESP"}}`;
ver [Conceptos](Conceptos#biomas) y [Conceptos](Conceptos#una-región-dentro-de-otra-within)). Un bioma entero abarca
continentes: dalo dentro de una región, o calcula con MODIS o el clima con un paso anual. Un océano o mar, una de las
101 áreas marinas de la OHI de Marine Regions ([océanos y mares](Conceptos#océanos-y-mares)), es `{"sea": 3324}` (el
MRGID de `find_seas`) o `{"sea": "Alboran Sea"}` (su nombre en inglés), o una lista de ellos (el Mediterráneo entero son
varios), y `{"sea_at": [lon, lat]}` es el mar de un punto; en mar abierto solo tiene datos la clorofila a de MODIS
(`Chl-a`, `Modis`), y los resultados de las demás variables sobre un mar llevan un aviso (`warnings`). Una región de más
de 100 000 km² (un país, un bioma, la mayoría de los mares) es un [área grande](Conceptos#áreas-grandes): se calcula por
defecto en píxeles de 1 a 10 km, nunca más finos que los de los datos, salvo que se dé `scale` o `resolution`. Los
títulos de una lista de ecorregiones dan sus nombres (*Iberian sclerophyllous and semi-deciduous forests (ecoregion 793
of RESOLVE Ecoregions 2017); ...*), no *Ecoregion [793, 794]*. Las herramientas que calculan aceptan, en lugar de
`variable` y `sensor`, `collection` o `image` con `band` (una o varias), `band_reducer`, `band_scale`, `band_offset`,
`unit` y `terrain` ([Otros datos de Earth Engine](#otros-datos-de-earth-engine)). Así que `variable` y `sensor` son
opcionales, pero las fechas no: `time_series`, `export_time_series_to_drive`, `trend_table`, `trend_map` y
`download_trend` piden `start` y `end`, y `compare_series`, `compare_map` y `download_comparison`, también `other_start`
y `other_end`.
