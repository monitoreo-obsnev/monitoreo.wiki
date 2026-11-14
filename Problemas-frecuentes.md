*[English version](Troubleshooting)*

# Problemas frecuentes

## Informar de un error o sugerir un cambio

¿Has encontrado un fallo (un *bug*) o tienes un comentario o una sugerencia? Si algo no funciona, o echas en falta
una variable o una opción, cuéntanoslo de una de estas dos formas (el asistente, el complemento de QGIS y la app de
Earth Engine tienen el botón **Suggest a change or report an error**, que rellena la herramienta y su versión):

- **[Un issue en GitHub](https://github.com/monitoreo-obsnev/monitoreo/issues/new/choose)**: público, con una cuenta de GitHub. Elige *Report an error* o *Suggest a change*;
  puedes pegar o arrastrar pantallazos y verás nuestra respuesta.
- **[El formulario anónimo](https://docs.google.com/forms/d/e/1FAIpQLSddJakYhTHL2sVhIQtUX5rC7gYuaAAWYQ4krgFxS3-nzZMg0w/viewform)**: sin cuenta, nombre ni correo, así que no podremos contestarte. Los pantallazos
  van como enlace (súbelos a Drive, Imgur u otro sitio, compártelos con enlace y pega el enlace).

Para un error, di la herramienta, la variable, el sensor, la región, las fechas y el mensaje que viste.

## Earth Engine

**"Please authorize access to your Earth Engine account" o "credentials not found".** Falta autenticarse en este
ordenador: `earthengine authenticate` en la terminal del entorno, o el botón **Authenticate…** de QGIS
([Primeros pasos](Primeros-pasos#2-autenticación)).

**"Project ... is not registered" o "Caller does not have required permission to use project".** El proyecto no
está registrado en Earth Engine o tu cuenta no tiene permiso en él. Comprueba el identificador (no el nombre visible)
y regístralo en https://code.earthengine.google.com/register.

**"... needs your own Earth Engine account".** Las exportaciones a Google Drive no se pueden hacer con la cuenta
compartida de MonitorEO: inicia sesión con tu cuenta y da tu proyecto en la herramienta (`mo.init('mi-proyecto-ee')`,
`mo_init("mi-proyecto-ee")`, `--project`, el campo **Project** de QGIS, **Your project (optional)** en el asistente) o en la
variable de entorno `EE_PROJECT`. Con la cuenta compartida, los GeoTIFF de regiones no muy grandes se descargan al
ordenador (`download_image`, **Map (GeoTIFF)** con **Add the layer to the map**).

**"cannot connect to Earth Engine with the shared account of MonitorEO".** La cuenta compartida no responde: no hay
conexión a internet, se han pedido demasiadas conexiones desde tu red en una hora o el servicio está parado. Vuelve a
intentarlo más tarde o usa tu cuenta y tu proyecto. Lo mismo si un cálculo grande falla por la cuota de la cuenta
compartida, que comparten todos sus usuarios.

**"Less than 10% of your research EECUs of this month are left" o "You have spent your research EECUs of this month".** Con la
cuenta compartida, cada usuario tiene 25 EECU-h de cálculo al mes, solo para investigación; cuando los gasta, la
cuenta compartida no calcula para él hasta el día 1 del mes siguiente. Pasa a tu cuenta de Earth Engine y tu proyecto
(como arriba) ([Conceptos](Conceptos#eecu-gastados-este-mes)).

**"this version of MonitorEO is too old for the shared account: update it".** Las versiones anteriores a la 0.3.21
no pueden usar la cuenta compartida: actualiza el paquete (`pip install -U` o `mo_install()`) o el plugin de QGIS.

**"to see the EECUs spent, enable the Cloud Monitoring API" (o "it needs the roles Monitoring Viewer...").** Para
leer los EECU que gasta tu proyecto, actívala en ese proyecto (gratuita, en el enlace del mensaje) o pide a su
propietario el rol Monitoring Viewer. Los cálculos funcionan igual sin ella; solo falta la barra.

**"Computation timed out", "User memory limit exceeded" o "Too many concurrent aggregations".** El cálculo es
demasiado grande para una petición interactiva. MonitorEO ya parte las series en trozos y reintenta cuando Earth
Engine lo pide, pero si persiste:

- usa un paso más largo (mensual o anual en lugar de diario),
- acorta el periodo o divide la región,
- usa un píxel mayor (`scale` en las series, `resolution` en los mapas),
- o exporta a Google Drive, que no tiene esos límites.

**Va lento.** La primera vez que se calcula algo, Earth Engine procesa todas las imágenes; repetirlo es mucho más
rápido. Sentinel-2 y Landsat sobre áreas grandes y periodos largos son lo más costoso: para tendencias de muchos años,
MODIS suele bastar.

**Las URL de teselas de un mapa dejan de funcionar.** Caducan a las pocas horas: vuelve a pedir el mapa.

## Datos

**El NDSI sale vacío o muy bajo; el NDWI no ve el agua.** El filtro de nieve quita la nieve que mide el NDSI y el de
agua, el agua del NDWI, la Chl-a y el NDCI. Desactívalo: `quality={'snow': False}` o `{'water': False}`, o las
casillas de QGIS ([Conceptos](Conceptos#filtros-por-píxel)).

**Un mes tiene un valor raro.** Mira `n_images` y `n_pixels`: con una sola imagen o pocos píxeles válidos (nubes,
nieve) el valor es poco representativo. Una métrica robusta (`median`) o un paso más largo ayudan.

**"no protected area of WDPA".** El ID no existe o no es un `SITE_ID` de WDPA. Búscalo por nombre
(`find_protected_areas`).

**La tendencia sale sin valores (`n` < 2) o con p-valores altos.** Hacen falta al menos 2 años con datos, y para que
el test tenga sentido, 8-10 o más. Un p-valor alto no prueba que no haya cambio.

**"has no true colour", "is a fixed layer, without dates: it has no images, nor true colour" o "the true colour of the
images takes the metrics mean, median, min, max or pN, not ...".** Solo tienen color verdadero las variables de
Sentinel-2 y Landsat y la frecuencia de nubes de MODIS (`rgb` en `list_variables` y `describe_variable`, `"rgb": true`
en `monitoreo info`): no el NDVI, el EVI, la LST y los demás productos de MODIS, el clima, la elevación, la pendiente
ni las variables BIO. Y la suma, la desviación típica, el recuento o la moda de las bandas roja, verde y azul no es un
color: usa `median`, `mean`, `min`, `max` o un percentil, también como métrica entre años (`interannual`). Estos
errores salen antes de calcular nada ([Conceptos](Conceptos#color-verdadero-rgb-de-las-imágenes)).

**"... compares a period before and a period after a fire: compute it with burn_severity and index ...".** El RBR y
el RdNBR comparan dos periodos: las series temporales, los mapas, las tendencias y las comparaciones los rechazan.
Calcúlalos con la severidad de un incendio y su índice (`index="RBR"` o `index="RdNBR"`;
[Conceptos](Conceptos#severidad-de-incendios-dnbr)).

**"the burn index ... is computed with the sensors Sentinel-2, Landsat, not Modis: MODIS only with index RdNBR" o
"collection is only for the index RdNBR with sensor Modis".** MODIS (500 m) es solo para el RdNBR, y `collection`
solo elige su MODIS: `MODIS/061/MOD09GA` (Terra, la de por defecto) o `MODIS/061/MYD09GA` (Aqua). Para el dNBR y el
RBR, usa Sentinel-2 o Landsat ([Conceptos](Conceptos#rdnbr-dnbr-relativo-miller-y-thode-2007)).

### Datos de Earth Engine por su ID

**"Earth Engine has no image or collection ..., or this account cannot read it"** (en la app de Earth Engine, *"or this
app cannot read it"*). El ID está mal, o el *asset* es privado. El ID es el texto entre las comillas de
`ee.Image('...')` o `ee.ImageCollection('...')` en la página del conjunto de datos (p. ej. `IDAHO_EPSCOR/TERRACLIMATE`),
con sus mayúsculas y sus barras; `describe_asset` (`monitoreo asset`, `mo_asset()`, **Read** en QGIS y en la app) lo
comprueba. Los datos del catálogo de datos de Earth Engine y del catálogo de la comunidad de GEE son públicos; un
*asset* privado necesita la cuenta que pueda leerlo: tu propia cuenta y proyecto (la cuenta compartida de MonitorEO y la
app de Earth Engine leen solo datos públicos), o que su dueño lo comparta con tu cuenta
([Conceptos](Conceptos#datos-de-earth-engine-por-su-id)).

**"... is a table (ee.FeatureCollection), not an image" o "... is a folder".** MonitorEO calcula imágenes y colecciones
de imágenes. Una tabla de polígonos puede ser la región (como fichero o GeoJSON: [Regiones](Conceptos#regiones)); en
una carpeta, indica el ID de una imagen o una colección que haya dentro.

**"... is an image, not a collection of images: give it as an image (a fixed layer, without dates: maps, GeoTIFFs and
statistics of the region)"** o **"... is a collection of images without dates (tiles): give it as an image (their
mosaic, a fixed layer, without dates)".** Una imagen, o una colección de teselas sin fechas (un MDE en trozos, como
FABDEM), no tiene fechas, y como colección el periodo la dejaría vacía: indícala como `image` (en la línea de comandos,
`monitoreo image --image ID`, que añade el error; **Use as** > **Fixed image (image)** en QGIS; en la app, **Read** ya
la deja como imagen fija).

**"... is given as a fixed image, without dates (image=): it has maps, GeoTIFFs and statistics of the region ..., but
no ...".** Con `image` no hay fechas, así que solo mapas, sus estadísticas y GeoTIFF. Si el ID es una colección
con fechas, indícala como `collection`; una colección de teselas sin fechas (un MDE) solo tiene mapas.

**"... is not a variable of the catalog: give an ID of Earth Engine as a collection or an image (describe_asset says
which), with its band, instead of the variable"** (en la línea de comandos, *"... is not a variable of the catalog
(monitoreo list): give an ID of Earth Engine with --collection ... and --band, instead of VARIABLE"*; en el servidor
MCP y en R, *"... as collection or image ..., with band, instead of variable"*). Se ha indicado un ID de Earth Engine
como variable, con sensor o sin él: indícalo como `collection` o `image`, con `band`, y sin `variable` ni `sensor`.
`monitoreo info` y `describe_variable` de un ID remiten a `monitoreo asset` y `describe_asset`.

**"variable ...: give the band of ... (one; describe_asset lists them)"** (*"give band"* en el servidor MCP y en R,
*"give --band"* en la línea de comandos). Con `collection` o `image`, `band` es obligatoria, y es una sola banda:
`describe_asset` las lista.

**"the unit of ... is written in UDUNITS (the units of the CF conventions), e.g. 'mm', 'degC', 'kg m-2', 'mm day-1' or
'1' (dimensionless), not ...".** `unit` se escribe en
[UDUNITS](https://docs.unidata.ucar.edu/udunits/current/), con letras, cifras, espacios y `. ^ ( ) * / % + -`: `mm`,
`mm month-1`, `degC`, `m`, `W m-2`, `kg m-2`, `degree`, `1`. Sin tildes ni otros símbolos (`mm/día`, `µm`: `um`), y no
el código de una variable del catálogo (`NDVI`: un índice es adimensional, `1`). Las grafías de las fichas del catálogo
de datos de Earth Engine se traducen: `°C`, `C` y `deg C` son `degC`; `°`, `deg` y `degrees` son `degree`; `W/m^2` es
`W m-2`; `mm/d` es `mm day-1`; `unitless`, `dimensionless`, `fraction` e `index` (en mayúsculas o no) son `1`. Una
`unit` vacía es una unidad no indicada (los resultados no tienen), no una adimensional.

**"the slope of ... is in degrees: give no unit, or 'degree' (not 'm', the unit of its band)"** (o *the aspect*). Con
`terrain`, el resultado es la pendiente o la orientación de la banda, en grados sea cual sea la unidad de la banda: no
indiques `unit` (entonces es `degree`) o indica `degree`. Los `arguments` de `describe_asset` llevan la unidad de la
banda (los `m` de un MDE): quítala al añadir `terrain`. Y **"terrain is for an image (image=, e.g. a DEM), not for a
collection"**: indica el MDE como `image`.

**"... has its unit in the catalog (...): unit is for the data of Earth Engine outside it".** Las variables del catálogo
tienen su unidad: `unit` es solo para `collection` o `image` sin `variable`.

**"only the variables of the catalog of MonitorEO have a true colour".** `rgb_map`, `download_rgb` (`--rgb`) y la
severidad de un incendio son solo para las variables del catálogo, no para los datos que se dan por su ID.

**"unknown theme ... of the GEE Community Catalog".** Indica uno de los temas de `community_themes` (`monitoreo
community`, `mo_community_themes()`), con su nombre en inglés o en español
([Conceptos](Conceptos#catálogo-de-la-comunidad-de-gee)).

**Los valores de un ID son 10, 100 o 10.000 veces demasiado grandes.** El conjunto de datos los guarda como enteros:
indica `band_scale` (y `band_offset`) como dice su página, p. ej. `band_scale=0.1` para `bio01` de WorldClim (décimas de
grado). Los conjuntos de datos del catálogo de datos de Earth Engine los dan en `describe_asset`; los del catálogo de la
comunidad de GEE, solo en su página.

**Un mapa de cubiertas del suelo o de clases con valores decimales.** Las bandas con clases o con bits son códigos: su
media o su mediana no es una clase. Usa la métrica `mode`, `min` o `max` (en QGIS y en la app de Earth Engine, que no
tienen la moda, **Minimum** o **Maximum**).

**`describe_asset` dice que no se pudo leer la ficha del catálogo de datos de Earth Engine (STAC).** MonitorEO la lee de
`storage.googleapis.com` para dar las unidades, la escala y el desplazamiento de las bandas y cómo citar el conjunto de
datos: sin internet, con un cortafuegos que no la deja pasar o tras agotarse el tiempo de espera, los resultados citan
el conjunto de datos con su página en el catálogo de datos de Earth Engine y sus condiciones de uso. MonitorEO la vuelve
a leer un minuto después: repite la petición cuando vuelva la conexión.

## Python y MCP

**`ModuleNotFoundError: No module named 'monitoreo'`.** Estás en otro Python: activa el entorno
(`conda activate monitoreo`) o instala el paquete en el tuyo ([Primeros pasos](Primeros-pasos)).

**Errores raros al importar (`typing_extensions`, `pydantic`, `numpy`) en el MCP.** Paquetes instalados con
`pip install --user` en `~/.local` sustituyen a los del entorno. Pon `PYTHONNOUSERSITE=1` en el `env` del servidor
MCP (ya está en la configuración de ejemplo).

**Leer regiones desde ficheros o descargar GeoTIFF falla con "No module named 'osgeo'".** Falta GDAL: usa el
entorno de conda (`conda install -c conda-forge gdal`).

**El servidor MCP no aparece en Claude Desktop.** Revisa que la ruta de `command` existe (`which monitoreo` o `where
monitoreo` con el entorno activado), que el JSON es válido (si no lo es, Claude Desktop avisa al abrirse: suele faltar
o sobrar una coma) y que no has borrado lo que ya tenía el fichero, y cierra Claude Desktop del todo antes de
abrirlo (macOS: `Cmd+Q`; Windows: **☰ > File > Exit**). Los registros del servidor están en el menú **Developer** de
Claude Desktop (en macOS, en `~/Library/Logs/Claude/mcp-server-monitoreo.log`; en Windows, en
`%APPDATA%\Claude\logs\`). Paso a paso: [instalación paso a paso](Instalación-paso-a-paso#paso-6-añadir-monitoreo-a-claude-desktop).

**El MCP no se actualiza.** Necesita conexión con GitHub al arrancar y que el paquete esté instalado en el entorno
(no una copia de desarrollo). Reinicia el cliente para que arranque de nuevo.

**"Field required" para `start` o `end` en el MCP.** Las herramientas de series temporales, tendencias y comparaciones
necesitan sus fechas (`start` y `end`; las comparaciones, también `other_start` y `other_end`), con una variable del
catálogo o con datos indicados por su ID: indícalas, como `AAAA-MM-DD`.

**"ambiguous option: --c could match --collection, --csv"** (o *--te could match --terrain, --temporal*). Escribe las
opciones de la línea de comandos enteras (`--csv`, `--temporal`): con `--collection` y `--terrain`, algunas
abreviaturas que antes funcionaban ya no dicen qué opción son.

## Asistente

**Windows no deja abrir el instalador («Windows protegió su PC», en un Windows en español).** El instalador no está firmado: pulsa **Más
información** y **Ejecutar de todas formas**.

**macOS no deja abrir el instalador («No se ha abierto…», «Apple no ha podido verificar…» o «de un desarrollador no
identificado»).** macOS bloquea los programas sin firmar descargados con el navegador, como el archivo `.command` del
zip. Permítelo una vez: pulsa **Aceptar** (o **Listo**), ve a **Ajustes del Sistema > Privacidad y seguridad**, baja hasta
**Seguridad** y pulsa **Abrir igualmente**, con tu contraseña del Mac (o la de un administrador); los pasos están en
[Asistente](Asistente#instalación). O instálalo con la orden del Terminal, que no se bloquea ni pide contraseña.

**El archivo `.command` se abre como texto o dice que no tienes permiso.** Se descargó fuera del zip y perdió el
permiso de ejecutarse: descarga
[asistente-monitoreo-macos.zip](https://github.com/monitoreo-obsnev/monitoreo/releases/latest/download/asistente-monitoreo-macos.zip)
y abre el archivo que lleva dentro.

**En macOS, el instalador se para con «ERROR: the Terminal may not access the Desktop…»** (o, en versiones
anteriores del instalador, con «Operation not permitted» en el Escritorio). Pulsaste **No permitir** cuando macOS
preguntó si **Terminal** puede acceder a tu carpeta Escritorio, y ya no lo vuelve a preguntar. Ve a **Ajustes del
Sistema > Privacidad y seguridad > Archivos y carpetas > Terminal**, activa **Escritorio** (y **Descargas**, si usas el
archivo `.command`) y abre otra vez el instalador.

**El instalador se para con un «ERROR: ...».** Casi siempre es la conexión: vuelve a abrirlo, que empieza de nuevo. Si
falla otra vez, borra la carpeta `MonitorEO/entorno` de tu usuario (en Windows, también `C:\MonitorEO-pkgs`, si está)
y ábrelo otra vez.

**Windows: «micromamba needs the runtime of Visual C++ of Microsoft».** micromamba necesita el runtime de Visual C++,
que un Windows recién instalado no tiene. El instalador pone sus DLL junto a micromamba (las del paquete
`vc14_runtime` de conda-forge, si las firma Microsoft); este error sale cuando no ha podido descargarlas. Vuelve a
abrirlo con conexión o instala el runtime de Microsoft,
[vc_redist.x64.exe](https://aka.ms/vs/17/release/vc_redist.x64.exe) (pide un administrador), y abre otra vez el
instalador.

**Al cerrar la ventana se cierra el asistente.** Es así: la ventana es el asistente. Si está calculando, antes
pregunta, porque el cálculo se perdería; minimízala mientras esperas un cálculo largo.

**El asistente no se abre con el doble clic.** Espera un minuto: si hay una versión nueva, antes la instala (se ve la
ventanita **Updating MonitorEO…**). Si no se abre, sus mensajes están en `MonitorEO/assistant-output.log`:
adjúntalo al escribir a OBSNEV. Si el ordenador no puede abrir la ventana propia del asistente, lo abre en el
navegador; en Linux, la ventana necesita Qt WebEngine, que pone el instalador de Ubuntu.

**El asistente hace algo raro o falla una y otra vez.** Cada llamada del modelo a una herramienta, con su respuesta o
su error, queda en `MonitorEO/assistant.log`: adjúntalo al escribir a OBSNEV o en un
[issue](https://github.com/monitoreo-obsnev/monitoreo/issues). Sale lo que se ha pedido (regiones, fechas), no los
valores de los resultados.

**El asistente no responde a una pregunta sobre MonitorEO.** Necesita el manual, que descarga de GitHub la primera vez:
con conexión, vuelve a preguntar. Si el manual no lo dice, el asistente lo dice; la wiki entera está en
https://github.com/monitoreo-obsnev/monitoreo/wiki.

**El modelo sale como no descargado** (o dice «The model ... has to be downloaded»). Pulsa **Install** (o **Download**) en **Settings**: la primera vez descarga
unos 5 GB. Si la descarga falla, comprueba la conexión y el espacio libre en disco (al menos 10 GB) y pulsa otra vez (el
modelo sigue donde se quedó).

**"Ollama does not start: see ...".** El registro del motor está en `~/MonitorEO/ollama/ollama.log`. Si ya tienes la aplicación de
Ollama, ábrela y abre el asistente otra vez: la usará. En un sistema para el que MonitorEO no tiene Ollama (p. ej.
Windows en ARM), instálalo desde [ollama.com](https://ollama.com/download).

**"Ollama does not answer at http://servidor:11434".** Con un Ollama en otro ordenador (`"ollama"` en
`~/MonitorEO/assistant.json`), comprueba que ese servidor está encendido y accesible.

**"before computing with your project, sign in with your Google account...".** Has escrito un proyecto en **Your project (optional)** sin iniciar
sesión: pulsa **Use my Google account**, o deja el proyecto vacío y pulsa **Save** para calcular con la cuenta
compartida de MonitorEO.

**"ERROR: the port 8765 is in use".** Otro programa usa ese puerto: arranca con `monitoreo assistant --port 8800`.

**"This page is of an earlier session of the assistant".** El asistente se ha cerrado o reiniciado: cierra la
pestaña y abre el asistente otra vez (doble clic en **MonitorEO Assistant** del Escritorio o `monitoreo assistant`).

**Un cálculo tarda mucho y quiero pedir otra cosa.** Pulsa **Stop** (el botón **Send** mientras el asistente
responde): para la respuesta y el cálculo en Earth Engine, y puedes escribir otra petición en el momento, por ejemplo
con un periodo más corto o un sensor de píxel más grueso.

**Un mapa llega sin su imagen, con «has no preview image».** Earth Engine no ha conseguido hacer la vista previa PNG en
5 minutos (antes, el mapa fallaba con «HTTPError: HTTP Error 400: Bad Request»). El mapa está en el panel de los
mapas; para el informe, pulsa **Add this view to the report**.

**El mapa sale en gris o sin la capa de Earth Engine.** Los mapas de Earth Engine caducan a las pocas horas: el
asistente los pide otra vez al moverte por el mapa. Si sigue sin verse, pide de nuevo el mapa. El fondo **PNOA orthophoto
(Spain only)** solo cubre España: fuera, elige **Sentinel-2 cloudless (EOX, whole world)**.

**Una capa no se puede leer.** Tiene que tener polígonos y un sistema de coordenadas (el `.prj` de un shapefile, que
va dentro del `.zip`). Leer capas necesita GDAL: usa el entorno de conda.

**Un documento no se puede leer.** El mensaje dice por qué: un PDF escaneado no tiene texto (pásalo por OCR o copia lo
importante a un `.txt`); un PDF con contraseña, guárdalo sin ella; los `.doc`, `.xls` y `.pptx` antiguos, guárdalos como
PDF, `.docx`, `.xlsx` o CSV. Los PDF necesitan el paquete `pypdf`, que el asistente instala al abrirse: si dice que
falta, ciérralo y ábrelo otra vez y, si sigue faltando (una red que no deja llegar a PyPI), instálalo con
`pip install pypdf` en el entorno de MonitorEO. Si los documentos superan los 10 MB, quita alguno (× en **Documents**). Ver
[Tus documentos](Asistente#tus-documentos-informes-y-tablas).

**El asistente se equivoca de área o de opciones.** Mira **How it is computed** en la tarjeta del resultado y pídele
que lo repita con lo correcto (por ejemplo, el WDPA del área que quieres); pulsar el área en la lista de «Protected areas named...»
evita la mayoría de las confusiones.

## R

**"the Python package monitoreo is not in the Python of reticulate".** R está usando otro Python. Fija
`RETICULATE_PYTHON` con la ruta del Python del entorno de conda **antes** de `library(monitoreo)` (mejor en
`~/.Renviron`) y reinicia R, o instala el paquete en el Python de reticulate con `mo_install()`.

**Las búsquedas con tildes o eñes no encuentran nada** (`mo_protected_areas("Doñana")`). La sesión de R no está en
UTF-8 (`Sys.getlocale()`). R 4.2 o posterior en Windows y RStudio usan UTF-8; en una terminal, define
`LANG=es_ES.UTF-8`.

## QGIS

**El plugin no aparece tras instalar el zip.** Actívalo en **Complementos > Administrar e instalar complementos >
Instalados**. Si da un error al cargar, desinstálalo, reinicia QGIS e instala el zip de nuevo.

**La capa se añade pero no se ve.** Comprueba que el mapa está centrado en la región (el plugin lo hace al añadirla)
y que la capa está encendida en el panel de capas. Si la región es muy grande, se descarga con píxeles mayores; si
no se puede descargar, el plugin añade las teselas de Earth Engine, que solo tienen colores.

**Identify Features no da valores.** Funciona con las capas GeoTIFF (el caso normal). Las capas de teselas de Earth Engine
(el recurso cuando la descarga falla) no tienen valores: usa **Export to Google Drive**.

**Layer sale en gris (sin color verdadero).** Su ayuda emergente dice por qué: la variable es una capa fija, sus
imágenes no tienen bandas roja, verde y azul (solo las tienen las de Sentinel-2 y Landsat y la frecuencia de nubes de
MODIS) o **Compare with** está marcado, y el mapa es entonces una diferencia. Con **Both**, si solo falla el color
verdadero, el índice se añade con un aviso ([QGIS](QGIS#4-añadir-el-mapa)).

**El mapa sale con píxeles más grandes que los de los datos.** Los mapas del plugin tienen como mucho 4 millones de
píxeles. Para la resolución completa: **Export to Google Drive**.

**QGIS se cierra o se congela al calcular.** Actualiza el plugin a la última versión: las primeras versiones dibujaban
las gráficas fuera del hilo principal, lo que en QGIS 4 para macOS podía cerrar QGIS.

¿Otro problema? Abre un [issue](https://github.com/monitoreo-obsnev/monitoreo/issues) con la herramienta, la versión
(`monitoreo --version` o la del plugin) y el mensaje de error.
