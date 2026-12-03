*[English version](Field-app)*

# App de campo: MonitorEO Campo para Android e iPhone

MonitorEO Campo es la app de MonitorEO para el trabajo de campo. Guardas puntos (por GPS, tocando el mapa, por
coordenadas o importados) y calculas en cada uno las variables de MonitorEO: el valor del periodo, la serie temporal,
la tendencia y la capa alrededor del punto. Calcula en Google Earth Engine **con el mismo código que la
[app de Earth Engine](App-de-Earth-Engine)** (`gee/core.js` y `gee/catalog.js`, sin cambios), así que da los mismos
resultados que las demás herramientas. Los resultados quedan guardados en el teléfono y se ven sin cobertura.

Está en español y en inglés: el botón **EN/ES** de la cabecera cambia el idioma (por defecto, el del teléfono) y se
conservan los puntos, los resultados y los ajustes. El asistente responde en el idioma elegido.

Tiene modo oscuro (desde la 0.5.1): **Ajustes → Apariencia → Tema** es **Automático (el del teléfono)**, por defecto,
que sigue al teléfono y cambia cuando él cambia, o **Claro** u **Oscuro**, diga lo que diga el teléfono. La página, los
controles del mapa, los gráficos y las barras del sistema toman sus colores; el mapa base no cambia.

## Instalar

El APK (Android) y el `.ipa` (iPhone) se adjuntan a cada
[versión de MonitorEO](https://github.com/monitoreo-obsnev/monitoreo/releases) como `MonitorEO-Campo-<versión>.apk` y
`MonitorEO-Campo-<versión>.ipa`.

### Android (8.0 o posterior)

1. Descarga el `.apk` en el teléfono, o cópialo por cable, Drive o Telegram, y ábrelo.
2. Android pedirá permitir **instalar apps desconocidas** para la app desde la que lo abres (el navegador, Archivos…).
3. Para actualizar, instala el APK nuevo encima: los puntos y los resultados se conservan.

Con el cable y la depuración USB activada también se puede instalar desde el ordenador:
`adb install -r MonitorEO-Campo-<versión>.apk`.

### iPhone

**De momento, la versión para iPhone solo se instala desde un ordenador, con [Sideloadly](https://sideloadly.io) o
[AltStore](https://altstore.io), y sirve para pruebas.** No está en la App Store ni en TestFlight. El `.ipa` no lleva
firma: esas herramientas lo firman con tu Apple ID al instalarlo. Abrir el `.ipa` en el propio iPhone no lo instala.

Con Sideloadly, desde Windows o Mac:

1. En Windows, instala iTunes (de apple.com, no de la Microsoft Store). Después instala [Sideloadly](https://sideloadly.io).
2. Conecta el iPhone por cable, arrastra el `.ipa` a Sideloadly, escribe tu Apple ID y pulsa **Start**.
3. En el iPhone, ve a **Ajustes › General › VPN y gestión de dispositivos** y confía en tu Apple ID.
4. En **Ajustes › Privacidad y seguridad**, activa el **Modo de desarrollador** y reinicia el teléfono.

Con AltStore los pasos son parecidos. Instala AltServer en el ordenador y AltStore en el iPhone, y abre el `.ipa` desde
AltStore. AltStore renueva la firma solo, por Wi-Fi, si el ordenador está encendido con AltServer.

Lo que hay que saber:

- **Caduca a los 7 días.** Con un Apple ID gratuito, la firma dura 7 días y después la app no abre. Reinstálala igual
  (o deja que AltStore la renueve): los puntos y los resultados se conservan.
- **Como mucho 3 apps.** Un Apple ID gratuito tiene como máximo 3 apps instaladas así a la vez.
- **Un Apple ID secundario.** Sideloadly y AltStore no son de Apple, y les das tu Apple ID: mejor usar uno secundario,
  no el principal.
- **Con un Mac y Xcode** también se instala desde el código (`campo/ios`, ver [Desarrollo](Desarrollo#app-de-campo)),
  con la misma caducidad de 7 días.

Para que dure un año, o para instalarla sin ordenador (TestFlight o App Store), hace falta la cuenta de desarrollador
de Apple (Apple Developer Program), que MonitorEO aún no tiene.

### Actualizar

Una vez al día, con conexión, la app comprueba si hay una versión nueva en GitHub y lo avisa. **Ajustes → Versiones**
muestra la versión instalada y, si hay otra más nueva, el botón **Descargar la versión nueva**. **Buscar versión nueva**
lo comprueba al momento. El aviso dice cómo instalarla:

- si el APK está firmado con la clave de la app, Android lo instala encima y se conservan los puntos y los resultados;
- si está firmado con una clave de prueba, antes hay que exportar los puntos (**Puntos → Exportar**), desinstalar la
  app e importar los puntos después; los resultados guardados se pierden;
- en el iPhone, se instala con Sideloadly o AltStore como la primera vez y se conservan los datos.

## Cuenta de Earth Engine

En **Ajustes → Cuenta de Earth Engine**:

- **Cuenta compartida de MonitorEO** (por defecto): gratis y sin configurar nada, con 25 h EECU al mes por instalación,
  como las demás herramientas sin proyecto (ver [Cuenta de Earth Engine](Cuenta-de-Earth-Engine)).
- **Mi cuenta de servicio**: copia al teléfono el JSON de una cuenta de servicio registrada en Earth Engine, pulsa
  **Elegir JSON de la cuenta de servicio** y borra después la copia de Descargas. La clave queda solo en el almacenamiento privado de la app (en
  el iPhone, en el llavero) y no se respalda. El proyecto es el `project_id` del JSON, salvo que escribas otro.

**Probar conexión** comprueba la cuenta.

## Uso en el campo

- **Antes de salir**, con wifi: añade los puntos y pulsa **Puntos → Precalcular ficha de todos los puntos**. Haz
  también las series o tendencias que quieras ver. Cada resultado queda guardado con su fecha.
- **En el campo**: ◎ en el mapa (o **+ Mi ubicación**) y después guardar o **Analizar**. Con cobertura se calcula al
  momento.
- **Análisis** de un punto:
  - **Ficha rápida**: NDVI, EVI, NDWI y NDSI de Sentinel-2 de los últimos 60 días, LST de Landsat de 90 días,
    precipitación de ERA5-Land del último año, elevación y pendiente.
  - **Valor del periodo**, **serie temporal** (mensual, 16 días o anual) y **tendencia anual** (Mann-Kendall, Hamed-Rao
    o TFPW, con la pendiente de Sen y la temporada opcional), como en las demás herramientas (ver
    [Conceptos](Conceptos)).
  - **Capa en el mapa**: la variable en un círculo de 3 km, guardada como imagen. Se ve también sin cobertura, y su
    leyenda permite cambiar la opacidad u ocultarla.
- **Radio**: el píxel del punto o un círculo de 30 a 500 m. Si el píxel de la variable es mayor que el círculo (MODIS,
  clima), se usa el píxel del punto. Cada resultado dice con qué tamaño de píxel se calculó, qué datos usó y, con ?, la
  sección del manual de su variable. Debajo van sus avisos (⚠, en inglés, como en las demás herramientas): los días
  del periodo sin datos, o los valores de una variable de Landsat sin armonizar que vienen de Landsat 5 o 7 y de
  Landsat 8 o 9 (p. ej. el NDSI a lo largo de 2013: parte de un cambio puede venir del cambio de sensor, ver
  [Conceptos](Conceptos)). Los resultados guardados antes de la versión 0.5.2 de la app no los tienen.
- **Opciones de calidad** de MonitorEO: corrección topográfica SCS+C de la reflectancia de Landsat (Sentinel-2 ya viene
  corregido) y nieve también por su NDSI ≥ 0,4.
- **Mapas sin conexión**: ⤓ en el mapa. Encuadra la zona, elige el detalle máximo y el mapa base (satélite y/o
  topográfico). Antes de descargar dice el tamaño de la zona, las teselas y los MB aproximados. Las zonas descargadas se
  ven o se borran en **Ajustes → Mapas sin conexión**. Descarga solo lo que vayas a visitar (uso personal).
- **Puntos**: se importan y exportan en GeoJSON o CSV.

Sin cobertura no hay cálculos nuevos, porque Earth Engine está en la nube. Sí funcionan los puntos, el GPS, los
resultados y capas guardados y el mapa base de las zonas descargadas.

## Preguntar (asistente)

La pestaña **Preguntar** responde preguntas sobre tus puntos, como «¿el NDVI de verano está aumentando aquí desde
2017?». Usa los resultados guardados o calcula lo que haga falta con las mismas funciones que los botones de Análisis.
Antes de un cálculo largo pide confirmación, y cada resultado queda guardado con el punto. El punto de la cabecera es
un botón para elegir sobre qué punto preguntar: la ubicación actual, uno de los puntos guardados o uno nuevo, tocando
el mapa o escribiendo sus coordenadas.

En **Ajustes → Asistente (Preguntar)** se elige el modelo: el de MonitorEO (gratis, con un límite diario, como el
[asistente](Asistente)) o tu propia clave de Claude, Gemini o GLM. Necesita conexión.

A diferencia del asistente de escritorio, aquí el modelo **recibe los valores agregados** de cada resultado (la media
del punto, la serie, la tendencia con su p) y sus avisos, para poder explicarlos. Todo número sale de un cálculo, una
tendencia solo es significativa con p < 0,05 y cada respuesta termina con la fuente de los datos. La conversación y esos
valores van al proveedor del modelo elegido.

## Citar

Los resultados de la app se citan como los de MonitorEO y Google Earth Engine (ver [Inicio](Home#cómo-citar)), con las
referencias y créditos de los datos de cada variable.

## Sugerir un cambio o informar de un error

En **Ajustes**, al final: en GitHub o con el formulario anónimo, como en las demás herramientas.

## Para desarrolladores

El código está en la carpeta `campo` del repositorio. Cómo se compila, se prueba y se sincroniza con su repositorio de
desarrollo: ver [Desarrollo](Desarrollo#app-de-campo).
