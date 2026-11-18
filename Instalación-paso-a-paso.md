*[English version](Step-by-step-installation)*

# Instalación paso a paso (sin saber programar)

Esta guía instala MonitorEO para preguntarle a **Claude** en lenguaje natural (por ejemplo, *"¿Ha cambiado el NDVI de
verano del Parque Nacional de Doñana en los últimos 20 años?"*), sin saber qué es Python ni programar: solo hay que
copiar y pegar unas órdenes. Se hace una sola vez y lleva una media hora, casi toda esperando a que se descarguen
cosas.

> **¿Solo quieres mapas y gráficas, sin conversar con un asistente?** El [plugin de QGIS](QGIS) no necesita terminal
> ni Python: instala el zip del plugin en QGIS ([Plugin de QGIS](Primeros-pasos#plugin-de-qgis)) y ya calcula con
> la cuenta compartida de MonitorEO. Para usar tu cuenta, haz el paso 1 de esta guía y, en el panel de MonitorEO,
> identifícate en Earth Engine por el navegador con el botón **Authenticate…**.
>
> **¿Quieres pedir cálculos en lenguaje natural sin Claude?** El [asistente para gestores](Asistente) tiene un
> instalador para Windows (doble clic) y macOS (doble clic o una sola orden en el Terminal), sin nada más que
> instalar.

## Qué vas a instalar

- **Una cuenta de Earth Engine, si quieres**: Google Earth Engine es donde se calculan los datos de satélite. Sin
  cuenta propia, MonitorEO calcula con su cuenta compartida; con la tuya (gratis para uso no comercial), los cálculos
  cuentan en tu cuota y puedes exportar a Google Drive.
- **Claude Desktop**: la aplicación de escritorio de Claude.
- **Miniforge**: instala Python, el lenguaje en el que está escrito MonitorEO, en una carpeta propia
  (`miniforge3`), sin tocar nada más del ordenador.
- **MonitorEO**: la parte que hace los cálculos y que Claude usa como herramienta (un "servidor MCP"). Se actualiza
  sola.

Todo se hace en una **terminal**: una ventana donde se escriben órdenes en lugar de pulsar botones. Para cada orden
de esta guía: cópiala del recuadro gris (el botón de copiar está a la derecha del recuadro), pégala en la terminal
(Windows: botón derecho del ratón o `Ctrl+V`; macOS: `Cmd+V`) y pulsa **Intro**. Espera a que termine (vuelve a
aparecer el cursor parpadeando, sin texto nuevo) antes de pegar la siguiente.

## Paso 1. Cuenta y proyecto de Earth Engine

**Opcional.** Sin este paso, MonitorEO calcula con su cuenta compartida: puedes saltártelo y, en los pasos 5 y 6,
seguir lo que se indica para la cuenta compartida. Hazlo para calcular con tu cuota o exportar a Google Drive. La
cuenta compartida es de un proyecto de uso no comercial, así que vale para los mismos usos que se describen en el
punto 2: para la gestión operativa de una administración, el trabajo por encargo o el de una empresa, usa tu propio
proyecto comercial.

1. Entra con tu cuenta de Google en https://console.cloud.google.com/earth-engine. Para uso personal vale una de
   Gmail; si trabajas en una administración pública, Google exige la cuenta institucional de Google de tu organismo.
2. Crea un proyecto (**Create a Cloud project**) y regístralo para uso **no comercial** (*noncommercial*,
   *Unpaid usage*) si es para investigación, docencia, una ONG o uso personal sin ánimo de lucro. Hay que contestar
   unas preguntas sobre el uso; no hace falta tarjeta de crédito. Detalles en
   https://developers.google.com/earth-engine/guides/access.

   > **Administraciones públicas y empresas.** Según las
   > [condiciones de Google](https://earthengine.google.com/noncommercial/), las empresas necesitan en general un
   > proyecto comercial (*Paid usage*), y una administración solo puede usar Earth Engine gratis para investigación
   > académica (artículos, tesis, informes), salvo las de países menos desarrollados y los gobiernos indígenas. La
   > gestión operativa (seguimiento continuado, herramientas o productos para la gestión) y las pruebas internas
   > necesitan un proyecto comercial, y el uso no comercial tampoco cubre el trabajo por encargo o remunerado para
   > administraciones o empresas. Google revisa cada caso.
3. **Apunta el identificador del proyecto** (*Project ID*), por ejemplo `mi-proyecto-ee`: va en minúsculas y con
   guiones, y puede ser distinto del nombre que le pusiste. Lo necesitarás en los pasos 5 y 6.

Si ya usas el editor de código de Earth Engine, ya tienes un proyecto: es el que aparece arriba a la derecha.
Para crear tu cuenta y tu proyecto paso a paso, con los problemas más frecuentes, sigue la guía
[Cuenta de Earth Engine](Cuenta-de-Earth-Engine).

## Paso 2. Claude Desktop

Descarga Claude Desktop de https://claude.ai/download, instálalo y entra con tu cuenta de Claude.

## Paso 3. Python (Miniforge)

Si ya tienes Anaconda o Miniforge, sáltate este paso y sigue la [instalación habitual](Primeros-pasos#paquete-de-python-también-para-el-mcp-y-r).

### Windows

1. Descarga el instalador
   [Miniforge3-Windows-x86_64.exe](https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-Windows-x86_64.exe)
   y ábrelo.
2. Acepta las opciones que vienen marcadas (**Next**, **I Agree**, **Just Me**, **Install**).
   Una excepción: si tu nombre de usuario de Windows tiene espacios, tildes o eñes (`C:\Users\José García`), cambia la
   carpeta de destino por `C:\miniforge3`.
3. Abre la terminal de Miniforge: menú Inicio, escribe **Miniforge Prompt** y ábrelo. Es una ventana negra que empieza
   por `(base)`. Usa esta ventana en los pasos 4, 5 y 6.

### macOS

1. Abre la aplicación **Terminal**: `Cmd+Espacio`, escribe *Terminal* y pulsa Intro.
2. Pega esta orden, que descarga el instalador adecuado para tu Mac:

   ```bash
   curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
   ```

3. Y esta, que lo instala en la carpeta `miniforge3` de tu usuario sin hacer preguntas:

   ```bash
   bash Miniforge3-$(uname)-$(uname -m).sh -b
   ```

   Tarda uno o dos minutos y termina con `Transaction finished`.

En Linux es igual que en macOS.

## Paso 4. MonitorEO

En la misma terminal del paso 3, esta orden descarga la lista de lo que necesita MonitorEO (en Windows, macOS y
Linux):

```bash
curl -O https://raw.githubusercontent.com/monitoreo-obsnev/monitoreo/main/environment.yml
```

Y esta lo instala. Windows (Miniforge Prompt):

```bash
conda env create -f environment.yml
```

macOS y Linux:

```bash
~/miniforge3/bin/conda env create -f environment.yml
```

Tarda varios minutos: descarga unos 200 MB, que ocupan algo más de 1 GB en el disco. Entre los últimos mensajes sale
`conda activate monitoreo`: es la señal de que ha ido bien.

## Paso 5. Conectar con tu cuenta de Google y comprobar

Si te has saltado el paso 1, sáltate también `earthengine authenticate` y comprueba sin `--project`
(`monitoreo parks "Sierra Nevada"`, o en macOS y Linux `~/miniforge3/envs/monitoreo/bin/monitoreo parks "Sierra Nevada"`).

Esta orden abre el navegador para que entres con tu cuenta de Google (la del proyecto del paso 1) y des permiso a
Earth Engine. Al terminar, el navegador dice que ya puedes cerrarlo.

Windows (Miniforge Prompt):

```bash
conda activate monitoreo
earthengine authenticate
```

macOS y Linux:

```bash
~/miniforge3/envs/monitoreo/bin/earthengine authenticate
```

Comprueba que todo funciona, cambiando `mi-proyecto-ee` por el identificador de tu proyecto. Windows:

```bash
monitoreo --project mi-proyecto-ee parks "Sierra Nevada"
```

macOS y Linux:

```bash
~/miniforge3/envs/monitoreo/bin/monitoreo --project mi-proyecto-ee parks "Sierra Nevada"
```

Debe salir una tabla con las áreas protegidas que se llaman Sierra Nevada. Si sale un error, mira
[Si algo falla](#si-algo-falla).

## Paso 6. Añadir MonitorEO a Claude Desktop

1. Copia la ruta completa de MonitorEO, que da esta orden. Windows (Miniforge Prompt, con `monitoreo` activado):

   ```bash
   where monitoreo
   ```

   sale algo como `C:\Users\ana\miniforge3\envs\monitoreo\Scripts\monitoreo.exe`. macOS y Linux:

   ```bash
   ls ~/miniforge3/envs/monitoreo/bin/monitoreo
   ```

   sale algo como `/Users/ana/miniforge3/envs/monitoreo/bin/monitoreo`.

2. En Claude Desktop, abre la configuración desde el menú de la aplicación, no desde la ventana de la conversación:
   en macOS, el menú **Claude** de la barra de arriba de la pantalla > **Settings…** (*Configuración*); en Windows, el
   menú **☰** de arriba a la izquierda > **File** > **Settings…**. Ve a la pestaña **Developer** (*Desarrollador*) y
   pulsa **Edit Config** (*Editar configuración*).

3. Se abre la carpeta del fichero `claude_desktop_config.json`. Ábrelo con el editor de texto: en macOS, botón derecho
   > **Abrir con** > **TextEdit**; en Windows, botón derecho > **Abrir con** > **Bloc de notas**.

4. Si el fichero está vacío o solo tiene `{}`, sustituye todo su contenido por esto. macOS y Linux:

   ```json
   {
     "mcpServers": {
       "monitoreo": {
         "command": "/Users/ana/miniforge3/envs/monitoreo/bin/monitoreo",
         "args": ["mcp"],
         "env": {
           "EE_PROJECT": "mi-proyecto-ee",
           "PYTHONNOUSERSITE": "1"
         }
       }
     }
   }
   ```

   Windows (las barras `\` de la ruta van dobles):

   ```json
   {
     "mcpServers": {
       "monitoreo": {
         "command": "C:\\Users\\ana\\miniforge3\\envs\\monitoreo\\Scripts\\monitoreo.exe",
         "args": ["mcp"],
         "env": {
           "EE_PROJECT": "mi-proyecto-ee",
           "PYTHONNOUSERSITE": "1"
         }
       }
     }
   }
   ```

   Cambia la ruta de `command` por la tuya (la del punto 1) y `mi-proyecto-ee` por tu proyecto, sin borrar las
   comillas. Si te saltaste el paso 1, borra `"EE_PROJECT": "mi-proyecto-ee",` (con su coma): MonitorEO calculará con
   su cuenta compartida.

   Si el fichero **ya tiene contenido** (Claude Desktop guarda en él sus preferencias, en `"preferences"`), no lo
   borres: añade el bloque `"mcpServers"` justo después de la primera llave `{`, con una coma después de su llave de
   cierre. Por ejemplo, si el fichero era

   ```json
   {
     "preferences": {
       "keepAwakeEnabled": false
     }
   }
   ```

   queda así:

   ```json
   {
     "mcpServers": {
       "monitoreo": {
         "command": "/Users/ana/miniforge3/envs/monitoreo/bin/monitoreo",
         "args": ["mcp"],
         "env": {"EE_PROJECT": "mi-proyecto-ee", "PYTHONNOUSERSITE": "1"}
       }
     },
     "preferences": {
       "keepAwakeEnabled": false
     }
   }
   ```

   Si ya hay un bloque `"mcpServers"` con otros servidores, añade `"monitoreo": {...}` dentro de él, separado de los
   otros por una coma.

5. Guarda el fichero.

6. **Cierra Claude Desktop del todo** y vuelve a abrirlo: no basta con cerrar la ventana. En macOS, menú **Claude** >
   **Quit Claude** (`Cmd+Q`); en Windows, el menú **☰** > **File** > **Exit**, o botón derecho sobre el icono de
   Claude junto al reloj > **Quit**.

## Paso 7. La primera pregunta

En una conversación nueva, pulsa el botón **+** de la caja de texto > **Connectors** (*Conectores*): debe aparecer
**monitoreo**, activado. Pregunta, por ejemplo:

> ¿Qué áreas protegidas se llaman Doñana? Dame después el NDVI mensual de MODIS de 2023 en el Parque Nacional, con la
> gráfica y el CSV.

La primera vez que Claude use una herramienta de MonitorEO te pedirá permiso; si lo permites siempre, no volverá a
preguntarlo. Las tablas (CSV), gráficas (PNG) y mapas (GeoTIFF) se guardan en la carpeta
**MonitorEO** de tu carpeta de usuario. Más ejemplos y consejos en [MCP](MCP).

## Si algo falla

| Qué pasa | Qué hacer |
|---|---|
| `conda`, `earthengine` o `monitoreo` *no se reconoce* (Windows) | Usa el **Miniforge Prompt**, no el Símbolo del sistema ni PowerShell, y antes `conda activate monitoreo` |
| `No such file or directory` (macOS) | Revisa que el paso 3 terminó con `Transaction finished` y el 4 sin errores |
| El navegador no se abre con `earthengine authenticate` | Copia la dirección que sale en la terminal y pégala en el navegador |
| `Project ... is not registered` o `Caller does not have required permission` | El identificador del proyecto no es el correcto o no está registrado en Earth Engine (paso 1) |
| Claude Desktop avisa de un error en la configuración al abrirse | Al fichero le falta o le sobra una coma, unas comillas o una llave. Compáralo con el ejemplo |
| **monitoreo** no aparece en Connectors, o sale con un error | La ruta de `command` no es exactamente la del paso 6.1, o Claude Desktop no se cerró del todo |

Si sigue sin funcionar, mira [Problemas frecuentes](Problemas-frecuentes) o abre un
[issue](https://github.com/monitoreo-obsnev/monitoreo/issues) con tu sistema (Windows o macOS), el paso en el que
falla y el mensaje de error (copiado como texto o como captura).

## Actualizar y desinstalar

- **Actualizar**: no hace falta. MonitorEO instala la última versión cada vez que se abre Claude Desktop.
- **Desinstalar**: borra el bloque `"monitoreo"` de `claude_desktop_config.json` y la carpeta `miniforge3` de tu
  usuario (en Windows también se puede desinstalar Miniforge desde **Configuración > Aplicaciones**).
