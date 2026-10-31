# App de Earth Engine

**https://ee-ugr-default-project.projects.earthengine.app/view/monitoreo**

La app de MonitorEO se usa en el navegador: no hay que instalar nada ni tener cuenta de Earth Engine, porque calcula
con el proyecto de Google Cloud de MonitorEO. Tiene casi todo lo del [plugin de QGIS](QGIS): mapas, series temporales,
tendencias, comparación de periodos y severidad de incendios, con las mismas variables, filtros y opciones (ver
[Conceptos](Conceptos)). Da los mismos resultados que el paquete de Python: el mismo cálculo en las dos herramientas
da los mismos valores (lo comprueban las pruebas del repositorio).

Está en español y en inglés (botón de arriba a la derecha del panel).

## El panel

De arriba abajo:

- **Región**: un **área protegida de WDPA** (escribe parte del nombre, **Buscar** y elígela; las grandes tardan unos
  segundos en cargar), la **ecorregión** de RESOLVE 2017 en la que pulses en el mapa, la **vista del mapa** o un
  **polígono dibujado** (un clic por vértice y doble clic para cerrarlo). Debajo sale su superficie.
- **Variable**: variable, sensor, píxel y colección; debajo, su nombre, unidad, fechas y fórmula.
- **Periodo** (AAAA-MM-DD), con dos casillas: **solo esta temporada de cada año** (MM-DD) y **comparar con otro
  periodo**.
- **Quitar píxeles con**: los filtros de nubes, agua, nieve y aerosoles. Al elegir una variable se desmarcan los que
  quitan lo que mide (agua con el NDWI, nieve con el NDSI).
- **Mapa**: métrica, agregación temporal y **Añadir al mapa**.
- **Serie temporal**: paso, métrica de cada paso, estadístico de la región y **Calcular la serie temporal**. Con
  **comparar con otro periodo** marcado, compara los dos periodos por mes, 16 días o año.
- **Tendencias (Mann-Kendall y Sen)**: **Tabla de tendencias** de la región y **Mapa de tendencia** de una parte del
  año (pendiente de Sen, τ, Z, p-valor, valor inicial o años con datos).
- **Severidad de un incendio (dNBR)**: sensor y periodos antes y después del fuego; da el mapa de las clases del USGS
  y la superficie de cada una.
- **Acerca de MonitorEO**: financiación, cómo citar y enlaces.

Los resultados salen en un panel a la derecha del mapa: la gráfica, la tabla y los botones **Descargar CSV** y
**Descargar GeoTIFF**, que preparan un enlace de descarga. El GeoTIFF va en la proyección UTM de la región, con NoData
-9999, y con píxeles más grandes que los de los datos si la región es grande. El botón ⤢ de una gráfica la abre en
otra pestaña, desde donde se descarga como imagen.

## Límites

Todos los usuarios de la app comparten la cuota mensual de cálculo del proyecto de MonitorEO, así que cada petición
tiene un tamaño máximo:

| | |
|---|---|
| Región | hasta 100 000 km² |
| Sentinel-2 | regiones de hasta 5000 km² (más grandes: Landsat o MODIS) |
| Series, tendencias y comparaciones | hasta 400 pasos (p. ej. 33 años con paso mensual) |
| GeoTIFF | unos 32 MB: en regiones grandes, con píxeles más grandes |

Para lo que la app no hace, usa el [plugin de QGIS](QGIS) o el paquete de [Python](Python) con tu propia cuenta:
regiones de tus capas o ficheros, exportaciones a Google Drive, GeoTIFF a la resolución de los datos en regiones
grandes, recetas de variables para modelos y series más largas.

## Para los administradores

El código está en la carpeta [`gee`](https://github.com/monitoreo-obsnev/monitoreo/tree/main/gee) del repositorio:
`core.js` (el núcleo del paquete de Python en JavaScript), `ui.js` (el panel) y `build.py`, que escribe
`monitoreo_app.js`, el script único de la app, con el catálogo y los textos del paquete. Para publicar una versión
nueva:

1. `python gee/build.py --project ee-ugr-default-project` (tras cambiar `core.js`, `ui.js`, `catalog.json` o
   `about.py`).
2. `EE_PROJECT=ee-ugr-default-project pytest tests/test_gee.py` (con `npm install` en `gee`): compara la app con el
   paquete de Python en los mismos casos.
3. Pega `monitoreo_app.js` en un script nuevo del Code Editor, con la cuenta del proyecto, y en **Apps**, el lápiz de
   **MonitorEO** > código fuente: **Current contents of editor** > **Update**.

Los límites de la tabla están al principio de `ui.js` (`LIMITS`).
