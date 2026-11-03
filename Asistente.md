# Asistente para gestores

El asistente es una forma más sencilla de usar el [servidor MCP](MCP): un chat en el navegador, en tu ordenador, con
un modelo de lenguaje abierto que funciona en el propio ordenador (con [Ollama](https://ollama.com), que el asistente
instala solo), sin Claude ni otro servicio de IA. Le pides en lenguaje natural lo que quieres calcular, por ejemplo *"Serie mensual del NDVI en el
Parque Nacional de Doñana en 2024"*. El asistente busca el área, elige la variable y el sensor, lanza el cálculo y
reúne los resultados en un informe para imprimir o guardar en PDF.

**El asistente no interpreta los resultados.** Las cifras, gráficas y mapas van directamente a tu pantalla y al
informe. Al modelo solo le llega un acuse de recibo ("calculado y mostrado"), sin los valores, así que no puede
describirlos ni sacar conclusiones. Si se lo pides, responde que la interpretación corresponde a personal técnico. Sí
aconseja sobre qué variable, sensor, periodo o herramienta conviene, con la información del catálogo de MonitorEO,
responde preguntas sobre MonitorEO con este manual (la wiki) y, si algo no se puede hacer con el asistente, te dice
qué otra herramienta de MonitorEO lo hace.

Usa las mismas herramientas que el [servidor MCP](MCP), con los mismos resultados. La diferencia es para quién está
pensado:

| | Asistente | MCP con Claude u otro asistente |
|---|---|---|
| Modelo de lenguaje | Abierto, en tu ordenador (Ollama) | El de tu cliente: Claude, etc. |
| Los resultados | Se muestran, sin interpretar | El asistente los lee y los explica |
| Informes | HTML para imprimir o guardar en PDF | Lo que pidas al asistente |
| Herramientas | Las de cálculo, las descargas de GeoTIFF y las exportaciones a Google Drive | Todas, también la publicación en el visor (administradores) |
| Instalación | Un instalador (doble clic en Windows, una orden en macOS); el resto lo descarga el asistente la primera vez | Paquete de Python y un cliente MCP |

## Dónde se calcula

- **Los cálculos**, en Google Earth Engine, con **tu cuenta de Google y tu proyecto** de Google Cloud (cuentan en su
  cuota), igual que en QGIS, Python o el MCP. Ojo: según las condiciones de Google, la gestión operativa de una
  administración necesita un proyecto comercial de Earth Engine, no uno de uso no comercial (ver
  [Primeros pasos](Primeros-pasos#1-cuenta-y-proyecto-de-earth-engine)).
- **El modelo de lenguaje**, en tu ordenador. Solo recibe el texto de la conversación.
- **Tus áreas de estudio** se envían a Earth Engine para calcular sobre ellas; el modelo solo ve su nombre.

La página lo recuerda en su cabecera, con el proyecto y el modelo que usa.

## Instalación

El instalador lo hace todo, sin permisos de administrador ni saber usar una terminal.

1. **Cuenta y proyecto de Earth Engine**: ver [Primeros pasos](Primeros-pasos#1-cuenta-y-proyecto-de-earth-engine).
2. **Abre el instalador**:
   - **macOS**: abre el **Terminal** (pulsa `Cmd+Espacio`, escribe *Terminal* e Intro), pega esta orden y pulsa
     Intro:

     ```bash
     /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/monitoreo-obsnev/monitoreo/main/installer/macos/instalar.sh)"
     ```

     Es la única vez que hace falta el Terminal. macOS bloquea los programas sin firmar que se descargan con el
     navegador, y el instalador no está firmado; lo que descarga esta orden no se bloquea. Paso a paso:

     <img src="images/asistente-mac-1-terminal.png" width="600" alt="Paso 1: Cmd y Espacio abren la búsqueda de Spotlight; se escribe Terminal y se pulsa Intro con la aplicación Terminal seleccionada">

     <img src="images/asistente-mac-2-orden.png" width="600" alt="Paso 2: en la ventana del Terminal se pega la orden de instalación con Cmd y V, detrás de usuario@Mac ~ %, y se pulsa Intro">

     <img src="images/asistente-mac-3-listo.png" width="600" alt="Paso 3: el Terminal muestra los pasos 1/3, 2/3 y 3/3 y termina con Listo; el asistente se abre en el navegador y la ventana debe quedar abierta">
   - **Windows 10 u 11**: descarga
     [asistente-monitoreo-windows.zip](https://github.com/monitoreo-obsnev/monitoreo/releases/latest/download/asistente-monitoreo-windows.zip), ábrelo y haz doble clic en
     **Instalar el asistente de MonitorEO**. Como no está firmado, Windows puede avisar «Windows protegió su PC»:
     pulsa **Más información** y **Ejecutar de todas formas**.

   Se abre una ventana que va contando lo que hace. Descarga e instala Python, Earth Engine, GDAL y MonitorEO en la
   carpeta `MonitorEO` de tu usuario (unos 0,2 GB de descarga y 1 GB en disco; en un Mac, un minuto). No hay que
   escribir nada.
4. Al terminar se abre el asistente en el navegador, y en el **Escritorio** queda **Asistente de MonitorEO** para
   abrirlo otra vez. Su ventana tiene que seguir abierta mientras lo usas. Para cerrar el asistente, pulsa **Cerrar
   el asistente**, arriba a la derecha de la página (o cierra esa ventana).
5. En **Configuración**, la primera vez:
   - **Iniciar sesión con Google**: abre el navegador para iniciar sesión, como `earthengine authenticate`. Se hace
     una vez por ordenador y vale también para QGIS, Python, R y el MCP.
   - **Proyecto de Google Cloud**: el de tu cuenta registrado en Earth Engine (el que ves arriba a la derecha en el
     Code Editor). Escríbelo y pulsa **Guardar**.
   - **Modelo de lenguaje**: pulsa **Instalar**. El asistente descarga el modelo (`qwen3:8b`, unos 5 GB) y el motor
     que lo hace funcionar, Ollama (0,2 GB en macOS y 1,5 GB en Windows y Linux).

   Cuando está todo, la configuración se pliega y dice «todo listo». Se guarda en `~/MonitorEO/assistant.json`.

> **La primera vez hay que descargar unos 5 GB** (5,4 GB en macOS y 6,7 GB en Windows y Linux, con el motor), así que
> conviene una buena conexión. **Solo ocurre la primera vez**: después el asistente arranca sin descargar nada, salvo
> las actualizaciones de MonitorEO, que son pequeñas.

### Si no funciona así

- **macOS, sin Terminal**: descarga [asistente-monitoreo-macos.zip](https://github.com/monitoreo-obsnev/monitoreo/releases/latest/download/asistente-monitoreo-macos.zip), ábrelo
  y haz doble clic en **Instalar el asistente de MonitorEO**. macOS no lo deja abrir la primera vez («Apple no ha
  podido verificar…»): pulsa **Hecho**, ve a **Ajustes del Sistema > Privacidad y seguridad**, baja hasta el aviso del
  instalador y pulsa **Abrir igualmente**, que pide la contraseña de un administrador del Mac.
- **Windows, si el ordenador no deja abrir el zip** (SmartScreen o una política de tu organización): abre el
  **Símbolo del sistema** (menú Inicio, escribe *cmd* e Intro), pega esta orden y pulsa Intro:

  ```bat
  curl -fsSLo "%TEMP%\instalar-monitoreo.bat" https://raw.githubusercontent.com/monitoreo-obsnev/monitoreo/main/installer/windows/instalar.bat && "%TEMP%\instalar-monitoreo.bat"
  ```

### Qué instala y dónde

Todo queda en tu carpeta de usuario, sin tocar el sistema:

| Carpeta | Qué es |
|---|---|
| `MonitorEO/entorno` | Python, Earth Engine, GDAL y MonitorEO (lo instala el instalador, con [micromamba](https://mamba.readthedocs.io)) |
| `MonitorEO/micromamba` | El programa que instala los paquetes de conda-forge |
| `MonitorEO/ollama` | El motor de los modelos, si no tenías Ollama |
| `MonitorEO/wiki` | Este manual, para responder preguntas (se actualiza cada día) |
| `.ollama/models` | Los modelos de lenguaje (unos 5 GB) |
| `MonitorEO` | Además: la configuración (`assistant.json`), tus áreas de estudio (`capas`), los informes (`informes`) y los resultados |

Para desinstalarlo, borra `MonitorEO/entorno`, `MonitorEO/micromamba`, `MonitorEO/ollama` y `.ollama`, y el acceso del
Escritorio (los resultados, las capas y los informes están en el resto de `MonitorEO`). Para instalarlo de nuevo,
borra `MonitorEO/entorno` y abre otra vez el instalador.

### Con el entorno de conda

Si ya tienes el entorno de MonitorEO ([Primeros pasos](Primeros-pasos#paquete-de-python-también-para-el-mcp-y-r)), no
necesitas el instalador:

```bash
conda activate monitoreo
monitoreo assistant
```

Para cerrarlo, **Cerrar el asistente** en la página o `Ctrl+C` en la terminal.

### El motor de los modelos (Ollama)

El asistente usa [Ollama](https://ollama.com), un programa abierto que hace funcionar modelos de lenguaje en el
ordenador:

- Si ya tienes Ollama instalado (su aplicación, abierta o no), usa ese y sus modelos.
- Si no, **Instalar** descarga la versión oficial de Ollama de GitHub, comprueba que es la publicada (su SHA-256) y
  la guarda en `~/MonitorEO/ollama`, sin permisos de administrador ni instalar nada en el sistema. El asistente la
  arranca al abrirse y la para al cerrarse.

Los modelos se guardan donde los guarda Ollama (`~/.ollama/models`), así que también los aprovecha una aplicación de
Ollama que instales más adelante. La versión de Ollama la fija MonitorEO y se actualiza con él.

### Qué modelo

En **Configuración**, el desplegable **Modelo de lenguaje** tiene los tres modelos recomendados, con su tamaño;
`qwen3:8b (recomendado)` es el primero. Los que ya están en tu ordenador llevan **✓ descargado**, y debajo se avisa
de que no hay que descargar nada. Si el modelo elegido no está descargado pero otro de la lista sí, el asistente
usa ese al abrirse. Para otro modelo de [Ollama](https://ollama.com/library) que use herramientas, escribe su
nombre en la caja de al lado y pulsa **Descargar** (o **Instalar**, la primera vez).

| Modelo | Descarga | Comentario |
|---|---|---|
| `qwen3:8b` | 5 GB | Por defecto. Probado: unos 4 s por respuesta en un Mac M3 Pro de 18 GB (la primera, unos 20 s, mientras carga el modelo) |
| `qwen3:4b` | 2,5 GB | Más rápido y con menos memoria; se equivoca más (sin probar) |
| `gpt-oss:20b` | 14 GB | Para ordenadores con 16 GB o más de memoria libre (sin probar) |

Conviene un ordenador con 16 GB de memoria para `qwen3:8b`.

### Ollama en un servidor

Si Ollama funciona en otro ordenador (por ejemplo, un servidor de tu organización, para no descargar los modelos en
cada ordenador), cambia `"ollama": "auto"` en `~/MonitorEO/assistant.json` por su dirección, p. ej.
`"ollama": "http://servidor:11434"`. El texto de la conversación viaja entonces a ese servidor; los cálculos siguen
siendo con tu cuenta de Earth Engine.

### Siempre la última versión

Como `monitoreo mcp`, al arrancar `monitoreo assistant` comprueba si hay una versión más reciente en GitHub y, si la
hay, la instala y arranca con ella. Sin conexión, arranca con la instalada.

Mientras está abierto, lo comprueba también cada 6 horas: si sale una versión nueva, aparece arriba el botón
**Actualizar MonitorEO**. Al pulsarlo, la instala, el asistente se reinicia y la página se recarga sola (en un minuto).
Se pierde la conversación de la página, pero no los resultados, las capas ni los informes, que están en la carpeta
`MonitorEO`.

```bash
monitoreo assistant --no-update     # sin comprobar la versión
monitoreo assistant --port 8800     # en otro puerto (por defecto, 8765)
monitoreo assistant --no-browser    # sin abrir el navegador
```

Si ya está abierto, `monitoreo assistant` solo abre la página otra vez.

## Uso

Escribe en la caja de abajo (Intro para enviar) o pulsa uno de los ejemplos de la página. Más ejemplos:

- *"¿Qué sensor me conviene para seguir la vegetación de una finca pequeña desde 2015?"* (consejo, sin calcular)
- *"Serie anual del NDVI de Sentinel-2 en el Parque Nacional de Sierra Nevada de 2019 a 2024"*
- *"Compara los veranos de 2023 a 2025 con los de 2018 a 2022 en Doñana con el NDVI"*
- *"Mapa de la mediana del NDVI del verano de 2024 en el área de estudio parcelas"*
- *"Descarga en GeoTIFF la mediana del NDVI de Sentinel-2 del verano de 2024 en el área de estudio parcelas"* (para abrirlo en
  QGIS u otro SIG)
- *"Exporta a mi Google Drive el NDVI de Sentinel-2 de 2023 del Parque Natural de Sierra Nevada"* y, más tarde,
  *"¿Ha terminado la exportación?"* (para regiones grandes a resolución completa)
- *"Tendencia anual de la temperatura de superficie de MODIS de 2005 a 2024 en el Parque Natural de Cazorla"*

Cuanto más concreta la petición (variable, sensor, lugar y fechas), mejor. Si falta algo, el asistente propone una
opción y pregunta.

### Preguntas sobre MonitorEO

También responde preguntas sobre la herramienta con este manual, que descarga de GitHub (y guarda en
`MonitorEO/wiki` para usarlo sin conexión): *"¿Qué es el NDVI?"*, *"¿Cada cuánto hay imágenes de Sentinel-2 y cuál es
su resolución?"*, *"¿Qué filtros de nubes se aplican?"*, *"¿Cómo cito MonitorEO?"*. Debajo de la respuesta salen los
apartados del manual de los que la ha sacado (**Del manual: …**), con su enlace.

Si pides algo que el asistente no hace, te dice qué herramienta de MonitorEO lo hace, con su manual: cálculos que se
repiten solos o de muchas regiones a la vez, el [paquete de Python](Python) o la [línea de comandos](Línea-de-comandos);
editar capas o hacer mapas para imprimir, el [plugin de QGIS](QGIS); trabajar en R, el [paquete de R](R); usarlo sin
instalar nada, la [app de Earth Engine](App-de-Earth-Engine); publicar informes, el
[visor de resultados](Visor-de-resultados).

### Espacios protegidos

El asistente busca el espacio por su nombre en la base de datos mundial de áreas protegidas (WDPA) y te muestra la
lista: un mismo lugar suele tener varias figuras con límites distintos (Parque Nacional, Parque Natural, ZEC, ZEPA,
sitio Ramsar...). La que coincide con lo que has pedido sale la primera y resaltada. Pulsa la que quieras usar.

Si el modelo se equivoca de identificador (se lo inventa o copia uno), el asistente busca él mismo el lugar que has
nombrado y, si solo uno coincide con la designación que has pedido (*"el Parque Nacional de Sierra Nevada"*), calcula
con ese; si no, te enseña la lista para que elijas.

### Tu área de estudio

Para calcular sobre tus polígonos (fincas, parcelas, zonas de gestión...), pulsa **Subir área de estudio** o arrastra
el archivo a la página. Valen un GeoPackage, un GeoJSON, un KML o un shapefile comprimido en `.zip`, en cualquier
sistema de coordenadas. El asistente comprueba la capa y dice cuántos polígonos tiene y su superficie; después
aparece bajo la cabecera, en **Áreas de estudio**, con su nombre (la × la quita), y puedes pedir cálculos sobre ella:
*"Serie anual del NDVI en el área de estudio parcelas desde 2018"*.

Cada polígono da su propia serie o fila de la tabla. Si la capa tiene un campo con un nombre distinto para cada
polígono (`nombre`, `name`, `id`...), se usa para etiquetarlos. Las áreas de estudio se copian a `~/MonitorEO/capas`
y siguen ahí la próxima vez.

### Resultados

Cada resultado sale en una tarjeta: la gráfica o el mapa (con su leyenda), la tabla, **Cómo se calcula** (región,
variable, sensor, periodo, métricas, filtros y método) y **Descargar CSV** o **Descargar TIF**. Los GeoTIFF (float32,
NoData -9999, en la proyección UTM de la región) se guardan también en la carpeta `MonitorEO`, con una vista previa
del mapa en la tarjeta y en el informe. Las regiones grandes se descargan con píxeles más grandes (pídelo: *"a 100
m"*) o se exportan a Google Drive. Revisa **Cómo se calcula** antes de usar
un resultado: es lo que se ha calculado de verdad, aunque el modelo diga otra cosa.

### Informe

**Crear informe** reúne los resultados marcados con **En el informe**: pide un título, lo guarda en
`~/MonitorEO/informes` y lo abre en el navegador. Es un solo archivo HTML, con las gráficas y los mapas dentro, que
se puede mover, enviar o abrir sin conexión. Para el PDF: **Imprimir** y, como destino, **Guardar como PDF**
(desactiva «Encabezados y pies de página» en las opciones del diálogo).

Cada resultado lleva su ficha (cómo se calculó), la gráfica o el mapa, la tabla (las largas, en un anexo al final) y
la llamada de Python que lo reproduce. Al final van la cita de MonitorEO, la financiación y los logos. El informe no
tiene ningún texto del modelo ni interpretación de los resultados.

**Nueva consulta** empieza otra conversación. Los archivos de los resultados se quedan en `~/MonitorEO`.

Si cierras la pestaña o el navegador mientras calcula, el cálculo sigue. Al abrir el asistente otra vez (doble clic en
**Asistente de MonitorEO** del Escritorio), la página muestra toda la conversación, con lo que esté en marcha y los
resultados que hayan llegado mientras tanto.

## Límites

- **El modelo es pequeño y a veces se equivoca**: lee mal una lista, pide permiso para algo que podría hacer, nombra
  mal el área en su respuesta o se alarga. Por eso los resultados se comprueban en su ficha, la app no deja calcular
  con un identificador de área protegida que no haya salido de la búsqueda (o que no hayas escrito tú): busca el lugar
  que has nombrado. Los enlaces al manual que no existen se cambian por el apartado que responde a la pregunta.
- **Las exportaciones a Google Drive** van al Drive de tu cuenta de Earth Engine: el asistente dice cuándo terminan,
  pero los ficheros se abren desde Drive. Publicar en el [visor de resultados](Visor-de-resultados) es solo para sus
  administradores, con el [MCP](MCP) o [Python](Python).
- **Una consulta a la vez.** Las series largas sobre áreas grandes tardan minutos: pide paso mensual o anual.
- **Solo en tu ordenador**: la página solo responde en `127.0.0.1` y con la clave de la dirección que abre el
  asistente.

Si algo falla, ver [Problemas frecuentes](Problemas-frecuentes#asistente).
