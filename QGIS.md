# Plugin de QGIS

El plugin **MonitorEO** calcula series temporales, mapas, tendencias y comparaciones de las variables de MonitorEO
desde un panel de QGIS, sobre áreas protegidas, ecorregiones, la vista del mapa o tus propias capas. Los mapas llegan
como capas GeoTIFF con valores que se consultan con **Identificar**.

Las opciones (variables, regiones, métricas, filtros, tendencias) se explican en [Conceptos](Conceptos).

## Instalación

1. Descarga `monitoreo_qgis-<versión>.zip` de la
   [última release](https://github.com/monitoreo-obsnev/monitoreo/releases/latest) (en *Assets*).
2. En QGIS: **Complementos > Administrar e instalar complementos > Instalar a partir de ZIP**, elige el zip y pulsa
   **Instalar complemento**.
3. Aparece el botón **MonitorEO** en la barra de herramientas (y en el menú **Web**). Abre el panel.
4. Identifícate en Earth Engine por el navegador: pulsa **Autenticar…** e inicia sesión con tu cuenta de Google en la
   página que se abre (una vez por ordenador; no hace falta terminal ni `earthengine authenticate`).

El zip lleva dentro el paquete `monitoreo` y la librería de Earth Engine: no hay que instalar nada más. Funciona en
QGIS 4.0.3 o posterior, en Windows, macOS y Linux (en QGIS 3, las versiones del plugin hasta la 0.3.3). Para
actualizar, instala el zip de la nueva versión encima.

## El panel

<img src="images/qgis_panel.png" width="340" align="right" alt="Panel de MonitorEO en QGIS">

De arriba abajo:

- **Dónde se calcula**: en la nube de Google (Earth Engine) o en este ordenador, y qué credenciales hacen falta
  (ver [abajo](#dónde-se-calcula)).
- **Google Earth Engine**: el proyecto de Google Cloud, **Conectar** y **Autenticar…**.
- **Región**: sobre qué se calcula.
- **Variable**: variable y sensor, periodo, otro periodo para comparar, temporada y filtros por píxel.
- **Serie temporal**: paso, métricas y la lista de **Series** calculadas.
- **Tendencias (Mann-Kendall y Sen)**: tabla de la región o mapa por píxel.
- **Mapa**: la variable resumida en el tiempo como capa.
- **Exportar a Google Drive**: mapas y series grandes.
- **Acerca de MonitorEO**: descripción, agradecimientos y enlaces.

Cada opción tiene a su derecha un botón ⓘ: al pulsarlo, explica la opción en pocas líneas, con un enlace a su
sección de este manual. El de **Variable** describe además la variable elegida: unidad, píxel, fechas y qué filtros
se le pueden aplicar.

Los cálculos van en tareas de QGIS (barra de estado, abajo): QGIS no se bloquea mientras tanto y se pueden lanzar
varios a la vez. Los avisos salen en la barra de mensajes, sobre el mapa, y quedan en el panel **Mensajes de
registro**.

<br clear="right">

## Dónde se calcula

La primera caja del panel elige dónde se hacen los cálculos, y la línea de debajo dice siempre dónde se van a hacer y
qué credenciales necesitan:

| | En la nube de Google (Earth Engine) | En este ordenador (sin cuenta) |
|---|---|---|
| Credenciales | tu cuenta de Google con acceso a Earth Engine (**Autenticar…**) y un proyecto de Google Cloud registrado en Earth Engine | ninguna |
| Datos | el catálogo de Earth Engine | los datos abiertos de [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com) |
| Variables | Sentinel-2, Landsat y MODIS | Sentinel-2 y Landsat |
| Regiones | todas | una capa o la extensión del mapa |
| Cálculos | todos | series temporales y mapas |

En este ordenador, el plugin lee de cada imagen solo los píxeles de la región y hace el cálculo en tu ordenador, con
las mismas variables, filtros, pasos y métricas que en Earth Engine. Antes de cada cálculo dice en la barra de
mensajes cuántas imágenes y megas va a leer, y si son más de 1000 MB pregunta antes de empezar. Las cajas y opciones
que solo funcionan con Earth Engine (tendencias, comparación de periodos, Cloud Score+, exportaciones, áreas
protegidas, ecorregiones y MODIS) se desactivan. Para un área protegida, descarga su polígono de
[protectedplanet.net](https://www.protectedplanet.net) y úsalo como capa.

Con las mismas imágenes da los mismos valores que Earth Engine, con tres diferencias: las nubes de Sentinel-2 se
quitan con la clasificación SCL, Sentinel-2 antes del 25 de enero de 2022 difiere en torno a 0,01 de NDVI (Planetary
Computer tiene otros procesados de esas imágenes) y a Planetary Computer le faltan algunas imágenes. Los cálculos
largos tardan más que en Earth Engine, porque las imágenes se leen por internet: un año de Sentinel-2 a 10 m sobre
80 km² tarda unos 20 segundos.

## Tutorial: el NDVI del Parque Nacional de Sierra Nevada

### 1. Conectar

Escribe el identificador de tu proyecto de Earth Engine en **Proyecto** y pulsa **Conectar**. La primera vez en el
ordenador, pulsa antes **Autenticar…** e inicia sesión con tu cuenta de Google en el navegador (ver
[Primeros pasos](Primeros-pasos)). El proyecto se recuerda para la próxima vez.

### 2. Elegir la región

En **Región** hay cuatro opciones:

| Opción | Qué usa |
|---|---|
| **Capa (entidades seleccionadas o todas)** | Una capa de polígonos del proyecto: las entidades seleccionadas o, si no hay, todas. **Nombre** es el campo con el nombre de cada polígono; cada uno da su propia serie. |
| **Extensión del mapa** | El rectángulo que se ve en el mapa |
| **Área protegida (WDPA)** | Escribe parte del nombre, pulsa **Buscar** y elige el área en **Área** |
| **Ecorregión del centro del mapa** | La ecorregión de RESOLVE 2017 del centro de la vista |

Para el tutorial: **Área protegida (WDPA)**, escribe `Sierra Nevada`, **Buscar**, y en **Área** elige
*Sierra Nevada · Parque Nacional · ESP · 859 km² (WDPA 389011)*. Fíjate en la figura: el mismo nombre tiene también
un parque natural, una ZEC y una ZEPA, con límites distintos.

### 3. Elegir la variable y el periodo

- **Variable**: `NDVI · Sentinel-2 · 10 m · S2_SR_HARMONIZED`. Cada entrada dice el sensor, el píxel y la colección.
- **Periodo**: del `2023-06-01` al `2023-08-31` (el verano de 2023).
- **Temporada**: con la casilla **solo** y dos fechas `MM-DD`, solo esos días de cada año (útil en periodos de
  varios años).
- **Quitar píxeles con**: nubes, agua, nieve y aerosoles, marcados por defecto. Con el NDSI desmarca **nieve** y con
  el NDWI, **agua**: son lo que miden. La última casilla quita las nubes de Sentinel-2 con Cloud Score+; sin marcar,
  con la clasificación de escena (SCL) de Sentinel-2.

### 4. Añadir el mapa

En el grupo **Mapa**: **Métrica** `Mediana`, **Agregación temporal** `Todo el periodo` y **Añadir la capa al mapa**.

Al terminar (alrededor de un minuto) aparece una capa con la mediana del NDVI de cada píxel, con la rampa de colores de
MonitorEO (estirada entre los percentiles 5 y 95), y el mapa se centra en la región. Es un GeoTIFF temporal con los
valores: activa **Identificar objetos** y pulsa en el mapa para ver el NDVI de un píxel (aquí, 0,65).

![QGIS con la mediana del NDVI de Sentinel-2 del verano de 2023 en el Parque Nacional de Sierra Nevada y el valor de un píxel en el panel Identificar resultados](images/qgis_mapa.png)

- El mapa va a la resolución de los datos mientras la región tenga menos de 4 millones de píxeles; si no, con
  píxeles 2, 3... veces mayores (el parque, a 10 m, tendría 24 millones: se descarga a 30 m). Para la resolución
  completa, **Exportar a Google Drive**.
- **Agregación temporal**: `Todo el periodo` (la métrica de todas las imágenes), `Cada año y entre años` o `Cada mes y
  entre años` (la métrica de cada año o mes y después la **Métrica entre años**). P. ej. la mediana de los máximos
  anuales: Métrica `Máximo`, `Cada año y entre años`, Métrica entre años `Mediana`.

### 5. Calcular la serie temporal

En **Serie temporal**: **Paso** `Mensual`, **Métrica de cada paso** `Media` (de las imágenes de cada mes, en cada
píxel) y **Estadístico de la región** `Media` (de los píxeles de la región). Cambia el periodo a `2022-01-01` –
`2023-12-31` y pulsa **Calcular la serie temporal**.

Se abre una ventana con la gráfica, la tabla (con las imágenes y los píxeles válidos de cada valor) y los botones
**Guardar CSV…** y **Guardar gráfica…**. Cada serie calculada queda en la lista **Series**: elige una y pulsa
**Ver** para abrir su ventana otra vez.

Pasos: `Mensual`, `Anual`, `16 días` o `Diario (días con imágenes)`. Con una capa de varios polígonos, hay una línea
por polígono.

### 6. Tendencias

¿Ha cambiado la vegetación del parque en los últimos 20 años, y en qué meses? Para series largas conviene MODIS
(desde 2000): elige `EVI · Modis · 250 m · MOD13Q1` o el NDVI, periodo `2005-01-01` – `2024-12-31`.

En **Tendencias (Mann-Kendall y Sen)**: **Partes del año** `Meses`, **Métrica de cada año** `Media` y **Tabla de
tendencias de la región**. La ventana muestra, para cada mes, sus valores de cada año con la recta de Sen, y la
tabla con la tendencia de cada mes: años con datos, τ de Kendall, Z, p-valor, si es significativa (p < 0,05),
pendiente de Sen por año y valor inicial.

![Ventana de tendencias mensuales del EVI de MODIS de 2005 a 2024 en el Parque Nacional de Sierra Nevada](images/qgis_tendencias.png)

En el ejemplo, el EVI sube en casi todos los meses, pero solo de forma significativa en agosto y septiembre.

**Mapa de tendencia**: elige la **Parte del año del mapa** (un mes, un bloque de 16 días o el año), marca si quieres
**solo píxeles con tendencia significativa (p < 0,05)** y pulsa **Mapa de tendencia**. Se añade un GeoTIFF con seis
bandas por píxel: pendiente de Sen (la que se pinta, de rojo, descenso, a verde, aumento), τ, Z, p-valor, valor
inicial y número de años. **Identificar** da las seis.

Cómo se calculan y cómo leerlas: [Conceptos](Conceptos#tendencias-estacionales-mann-kendall-y-sen).

### 7. Comparar dos periodos

Marca **Comparar con › otro periodo** y elige sus fechas. El **Periodo** de arriba es el de referencia. Por ejemplo,
referencia `2005-01-01` – `2009-12-31` y otro periodo `2020-01-01` – `2024-12-31`. Con la casilla marcada:

- **Calcular la serie temporal** compara los dos periodos: la media de cada mes (o 16 días, o año, según el **Paso**)
  en cada periodo, en azul la referencia y en rojo el otro, con la tabla de valores y diferencias.
- **Añadir la capa al mapa** añade la diferencia (otro − referencia) de la métrica del mapa, con las bandas
  `difference`, `reference` y `other`.

### 8. Exportar a Google Drive

Para regiones grandes a resolución completa o series muy largas: **Resolución** (vacía, la de los datos), **Carpeta
de Drive** y **Mapa (GeoTIFF)** o **Serie (CSV)**. El panel sigue la tarea de Earth Engine y avisa al terminar. Si
tienes Google Drive para escritorio, el GeoTIFF se carga en el proyecto en cuanto se sincroniza.

## Consejos

- **Empieza pequeño**: un año y paso mensual. Los periodos largos con Sentinel-2 sobre áreas grandes tardan minutos.
- **Repetir es rápido**: Earth Engine guarda en caché lo ya calculado.
- **Varias regiones a la vez**: selecciona varios polígonos de una capa y elige su campo de nombre.
- **Comprueba `Píxeles` e `Imágenes` en la tabla**: un mes con pocos píxeles válidos (nubes, nieve) es poco fiable.
- Los mapas se guardan en una carpeta temporal del sistema: para conservarlos, botón derecho sobre la capa >
  **Exportar > Guardar como…**.

Si algo falla: [Problemas frecuentes](Problemas-frecuentes#qgis).
