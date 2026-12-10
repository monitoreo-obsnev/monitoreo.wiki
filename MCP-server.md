*[Versión en español](MCP)*

# MCP server: MonitorEO in Claude and other language models

The [Model Context Protocol](https://modelcontextprotocol.io) (MCP) lets an AI assistant use external tools. With the
MonitorEO MCP server, you ask Claude (or another compatible assistant) in plain language, for example *"Has the summer
NDVI of Doñana National Park changed in the last 20 years?"*, and the assistant looks for the area, chooses the
variable, starts the computation in Earth Engine (with the shared account of MonitorEO or with yours) and explains the
result to you, with the table, the chart and the files.

The functions are the same as those of [Python](Python-package): the assistant does not invent the data, it computes
them with MonitorEO. It is advisable to check which tool it called and with which options (the clients show it).

**Without Claude or another AI service?** The [AI assistant](Assistant) uses this server from a chat in its
own window, with an open language model on your computer (Ollama). It shows the results and the maps without
interpreting them and gathers them into a report to print or save as PDF.

## Installation

**Never used Python or a terminal?** Follow the [step-by-step installation](Step-by-step-installation), for
Windows and macOS, from the Earth Engine account to the first question to Claude.

1. Install the MonitorEO Python environment and, to use your Earth Engine account, authenticate
   ([Getting started](Getting-started)).
2. Find the path of the `monitoreo` command of the environment:

   ```bash
   conda activate monitoreo
   which monitoreo        # macOS and Linux: e.g. /Users/ana/miniforge3/envs/monitoreo/bin/monitoreo
   where monitoreo        # Windows: e.g. C:\Users\ana\miniforge3\envs\monitoreo\Scripts\monitoreo.exe
   ```

3. Add the server to your assistant (below).

### Claude Desktop

In Claude Desktop: **Settings > Developer > Edit Config**, from the menu of the application (macOS: **Claude** menu;
Windows: **☰** menu > **File**), which opens the folder of `claude_desktop_config.json`
(on macOS, `~/Library/Application Support/Claude/`; on Windows, `%APPDATA%\Claude\`). Add `monitoreo` inside
`mcpServers`, with your path and your project, without deleting what the file already has (e.g. `"preferences"`):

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

On Windows, the backslashes of the path are doubled: `"C:\\Users\\ana\\miniforge3\\envs\\monitoreo\\Scripts\\monitoreo.exe"`.

Close Claude Desktop completely (macOS: `Cmd+Q`; Windows: **☰ > File > Exit**, closing the window is not enough) and
open it again. MonitorEO appears under the **+** button of the text box > **Connectors**.

### Claude Code

```bash
claude mcp add monitoreo -e EE_PROJECT=mi-proyecto-ee -e PYTHONNOUSERSITE=1 -- /ruta/a/envs/monitoreo/bin/monitoreo mcp
```

### Other clients

Any MCP client that launches local servers (stdio) works, with the `monitoreo` command, the `mcp` argument and the
environment variables above.

### Environment variables

| Variable | What for |
|---|---|
| `EE_PROJECT` | Google Cloud project registered in Earth Engine, to compute with your account (the one of `earthengine authenticate`). Without it, the server computes with the shared account of MonitorEO, which does not export to Google Drive. It can also be given in the conversation ("connect to the project ..."), with the `connect` tool; the tool `own_projects` lists your projects ("which Earth Engine projects do I have?"). |
| `MONITOREO_OUTPUT` | Folder for the CSV, PNG and GeoTIFF files it generates (default `~/MonitorEO`) |
| `PYTHONNOUSERSITE` | `1` prevents packages installed with `pip install --user` from replacing those of the environment |

### Always the latest version

At start, `monitoreo mcp` checks whether there is a newer version on GitHub and, if there is, installs it in its
environment and starts with it. Without a connection, it starts with the installed one. `monitoreo mcp --no-update`
skips the check. A development copy (`pip install -e`) is not updated.

## Examples

Example requests. In square brackets, the tool the assistant uses and with which options. The data are
real MonitorEO results; the wording of the answers will vary with the assistant. The requests can be written in Spanish
too.

**Finding the area**

> Which protected areas are called Doñana?

[`find_protected_areas`, text `Doñana`] There are several designations with different boundaries: the SAC (WDPA
555588792, 1139 km²), the National Park (389012, 534 km²), the Natural Park (349268, 682 km²), the Ramsar site...

**Time series**

> Give me the monthly MODIS NDVI of 2023 in Doñana National Park, with the chart and the CSV.

[`time_series`, region `{"wdpa_id": 389012}`, NDVI, Modis, 2023-01-01 to 2023-12-31, monthly step] The mean NDVI falls
from 0.51 in January to 0.28 in July and August, and recovers to 0.48 in December. October has only one valid image.
The CSV and the chart are in `~/MonitorEO`.

**Trends**

> Has the land surface temperature of Doñana risen between 2005 and 2024?

[`trend_table`, LST, Modis, 2005-01-01 to 2024-12-31, annual step] The tool returns:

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

and the assistant summarizes it: the mean daytime land surface temperature rises by about 0.025 ºC per year (0.5 ºC in
20 years), but the trend is not significant (p = 0.70): with that variability between years, it cannot be said that it
has risen. It can go on: *"And by month?"* (monthly `step`) or *"Make me the map of the August trend"*
(`download_trend`).

**More requests that work well**

- *"Compare the NDVI of each month of 2020-2024 with that of 2005-2009 in Sierra Nevada National Park."*
  (`compare_series`)
- *"Download as GeoTIFF the median Sentinel-2 NDVI of summer 2023 in a 2 km circle around
  37.13, -3.42."* (`download_image`)
- *"Map the Landsat NBR of 2006 in Sierra Nevada National Park and, with it, the true colour of the same images, to see
  whether its lowest values are a burned area, bare soil or snow."* (`map_layer` and `rgb_map` with the same arguments;
  `download_rgb` for the GeoTIFF of the true colour: [Concepts](Concepts#true-colour-rgb-of-the-images))
- *"Statistics of the land surface temperature of July 2023 in the national parks of Sierra Nevada and
  Doñana."* (`region_stats`, region `{"wdpa_id": [389011, 389012]}`)
- *"Annual NDVI of MODIS since 2015 in Sierra Nevada National Park, only above 1,500 m and where it rains less
  than 600 mm a year."* (`time_series` with `where`: [Concepts](Concepts#filtering-the-study-area))
- *"The median of the years of the monthly NDSI and NDVI of Sentinel-2 from 2018 to 2024 in Sierra Nevada National
  Park, on two axes."* (`time_series` with `doy: true`, `interannual: "median"`, `other_variable: "NDVI"` and
  `quality: {"snow": "auto"}`; each axis from the minimum to the maximum of its variable:
  [Concepts](Concepts#seasonal-profile-of-one-or-two-variables))
- *"Annual NDVI of Sentinel-2 since 2018 in Sierra Nevada National Park, without the water bodies and the towns of
  CORINE 2018."* (`time_series` with a land cover mask in `where`, after `landcover_maps`:
  [Concepts](Concepts#land-cover-mask))
- *"Compute the burn severity of the August 2023 fire in Teide National Park with the Sentinel-2
  dNBR."* (`burn_severity`)
- *"Burn severity of that fire with the RdNBR and the classes of Miller and Thode, from May to August 2023 and one
  year later; and with MODIS Aqua."* (`burn_severity` with `index: "RdNBR"`; for Aqua, `sensor: "Modis"` and
  `collection: "MODIS/061/MYD09GA"`)
- *"Give me the perimeter of that fire to use it as a study area, and the series of the NDVI of the next two years
  inside it."* (`burn_severity` with `perimeter: true`, which writes a GeoPackage; then `time_series` with the region
  `{"file": <perimeter>, "name_field": "region"}`: [Concepts](Concepts#perimeter-of-the-burned-area))
- *"Topographic wetness index of Sierra Nevada National Park, and the MODIS NDVI only in its wet valley bottoms."*
  (`region_stats` with `variable: "TWI"`, `sensor: "MERIT Hydro"`, without dates; then `time_series` with `where`
  `[{"variable": "TWI", "sensor": "MERIT Hydro", "min": 10}]`: [Concepts](Concepts#twi-topographic-wetness-index))
- *"Map of the biomes of Andalusia."* (`map_layer` with `variable: "BIOME"`, `sensor: "RESOLVE"`, region
  `{"admin1": 3880}`: the legend of the classes of the region in `classes`, instead of a colour ramp:
  [Concepts](Concepts#ecoregion-and-biome-ecoregions-and-biomes))
- *"Hectares of each ecoregion of Sierra Nevada National Park."* (`area_by_class` with `variable: "ECOREGION"`,
  `sensor: "RESOLVE"`, without `breaks` or `trend`: each ecoregion with its biome, and in `by_group` the hectares of
  each biome)
- *"NDVI of each biome of Spain with MODIS in summer 2023."* (`region_stats` with `zones`
  `{"variable": "BIOME", "sensor": "RESOLVE"}`, without `breaks`)
- *"Annual NDVI of MODIS since 2015 only in the Mediterranean biome of Spain."* (`time_series` with the region
  `{"country": "ESP"}` and `where` `[{"variable": "BIOME", "sensor": "RESOLVE", "classes": [12]}]`; or, with the region
  `{"biome_id": 12, "within": {"country": "ESP"}}`, the outline of the biome within Spain: [Concepts](Concepts#biomes))
- *"Monthly chlorophyll of MODIS in the Alboran Sea in 2020."* (`find_seas` with `text` `Alboran`, then `time_series`
  with the region `{"sea": 3324}`, `variable: "Chl-a"` and `sensor: "Modis"`, the only one with data over the open sea;
  for the whole Mediterranean, the list of its sea areas: [oceans and seas](Concepts#oceans-and-seas))
- *"Export to my Drive the Sentinel-2 NDVI of 2023 of Sierra Nevada Natural Park at 10 m"* and then *"Has it
  finished?"* (`export_image_to_drive`, `task_status`)
- *"Prepare the input variables of a model: NDVI p5 and p95 of Sentinel-2 and annual maximum LST of MODIS from 2021 to
  2023 over Sierra Nevada National Park; first tell me how much space they would take."* (`download_variables`, with
  `dry_run`)

## Other Earth Engine data

Besides the variables of the catalog, the tools that compute take any image or collection of images of Earth Engine by
its ID, instead of `variable` and `sensor`: `collection` (images with dates) or `image` (a fixed image, or a collection
of tiles without dates), with `band` (one band, or several with `band_reducer`) and, if needed, `band_scale`,
`band_offset`, `unit` (in UDUNITS) and, with `image` and one band, `terrain` (see
[Concepts](Concepts#earth-engine-data-by-its-id)). The assistant first reads the ID with
`describe_asset`: whether it is an image or a collection, its bands with their unit and scale, its dates and how to cite
it. It finds the datasets of the [GEE Community Catalog](Concepts#gee-community-catalog) with `community_themes` and
`community_datasets`, from the copy of its index in MonitorEO (without Earth Engine). Give it the ID when you know it
(it is in the page of the dataset): the assistant must not invent one, and `describe_asset` says when it does not exist
or the account cannot read it.

> Annual precipitation of TerraClimate (IDAHO_EPSCOR/TERRACLIMATE, band pr) in Sierra Nevada National Park from 1991
> to 2020.

[`describe_asset`, `IDAHO_EPSCOR/TERRACLIMATE`: a collection with dates, whose band `pr` is the precipitation of each
month, in mm; then `time_series`, region `{"wdpa_id": 389011}`, `collection` `IDAHO_EPSCOR/TERRACLIMATE`, `band` `pr`,
`unit` `mm month-1`, 1991-01-01 to 2020-12-31, annual step, metric `sum`] The annual precipitation of each year, in
`mm`, with the CSV and the chart, and the references of TerraClimate (Abatzoglou et al., 2018).

> Mean annual temperature of WorldClim (WORLDCLIM/V1/BIO, band bio01) in Sierra Nevada National Park.

[`describe_asset`: an image, whose band `bio01` is stored in tenths of °C; then `region_stats` with `image`
`WORLDCLIM/V1/BIO`, `band` `bio01`, `band_scale` 0.1 and `unit` `degC`]

**Several bands into one value.** `band` is also a list of bands (or a text with commas, `"aet,def"`), with
`band_reducer` `"sum"` or `"mean"`, which combines them into one value on each pixel: their sum or their mean (see
[Concepts](Concepts#several-bands-their-sum-or-their-mean)). Each band is multiplied by `band_scale` and `band_offset`
is added to it, and then they are combined, only on the pixels with data in all of them and on the pixels of the first
one. `unit` is that of each band, and so that of their sum or mean: a sum of bands is not turned from a rate into a
total (the metric `sum` over time is). With two bands or more, `band_reducer` is required; with one, it is not taken,
and neither is `terrain` with several:

> The sum of the bands aet and def of IDAHO_EPSCOR/TERRACLIMATE in Sierra Nevada National Park, annual, from 1991 to
> 2020.

[`describe_asset`: `aet` (actual evapotranspiration) and `def` (climatic water deficit) in mm, stored in tenths; then
`time_series` with `collection` `IDAHO_EPSCOR/TERRACLIMATE`, `band` `["aet", "def"]`, `band_reducer` `sum`,
`band_scale` 0.1, `unit` `mm month-1`, annual step and metric `sum`] The potential evapotranspiration of each year, in
`mm`. The title names the reducer and the bands (*IDAHO_EPSCOR/TERRACLIMATE sum of aet, def*), the files too
(`TERRACLIMATE_sum_aet_def_...`; with more than three bands, the reducer, how many and the first and the last, as
`sum12_jan-dec`), and the README says *the sum of the bands aet and def on each pixel; values × 0.1 + 0 (each band,
before the sum)*.

> The mean of bio05 and bio06 of WORLDCLIM/V1/BIO in Sierra Nevada National Park.

[`region_stats` with `image` `WORLDCLIM/V1/BIO`, `band` `["bio05", "bio06"]`, `band_reducer` `mean`, `band_scale` 0.1
and `unit` `degC`: the mean of the maximum temperature of the warmest month and the minimum of the coldest one]

> Which elevation models does the GEE Community Catalog have? Download the slope of FABDEM in a 1.5 km circle around
> 37.13, -3.42.

[`community_themes`, then `community_datasets` with theme `Elevation and Bathymetry`; `describe_asset` of
`projects/sat-io/open-datasets/FABDEM`: a collection of tiles without dates, so `image`; `download_image` with `image`
`projects/sat-io/open-datasets/FABDEM`, `band` `b1` and `terrain` `slope`, without `unit`]

- The answers carry the references and credits of the data: those of the Earth Engine data catalog, from their record;
  those of the GEE Community Catalog, the dataset with its page and licence and the catalog itself (Roy et al., 2026);
  and the credit lines of the Copernicus Sentinel data, the Copernicus DEM and Landsat, also for their datasets outside
  the catalog of MonitorEO.
- The slope and the aspect (`terrain`) are in degrees, whatever the unit of the band: their unit is `degree`. Give no
  `unit`, or `degree`: the `m` of a DEM, which `describe_asset` gives in its `arguments`, is an error.
- An ID given as `variable`, also with a `sensor`, is an error that says to give it as `collection` or `image`, with
  `band`; `describe_variable` of an ID says to use `describe_asset`.
- Several bands without `band_reducer`, `band_reducer` with only one band, a band given twice or `terrain` with several
  are an error before Earth Engine, which says what to do ([Troubleshooting](Troubleshooting#earth-engine-data-by-its-id)).
- `community_datasets` gives all the datasets of a theme (some have more than 100), or at most `limit`: ask for those
  with some words (`text`) or of one kind (`kind`) to narrow them.
- An `image` has no time series, trends or comparisons, and none of these data has pixel filters (`quality`) or true
  colour. The conditions of `where` are still variables of the catalog.
- With the shared account, public data only: your own assets need your project (`EE_PROJECT` or the tool `connect`).

## The colours of the maps

The colour ramp of every map (`map_layer`, `trend_map`, `compare_map`, `timelapse`, `download_image`, `download_trend`,
`download_comparison`, `rgb_map`, `download_rgb`) is stretched between the percentiles 1 and 99 of its own values over
the region (in an animation, those of the map of the whole period, the same for every frame), and its answer says the
range and how it was computed (`stretch`; see [Concepts](Concepts#map-colours)). Ask for other limits and the model passes `percentiles` (two numbers, e.g. `[2, 98]`)
or `vmin` and `vmax` (with only one of them, the other end comes from its percentile); `timelapse` with `same_colours:
false` gives each frame its own ramp. The true colour (`rgb_map`, `download_rgb`) takes the percentiles 2 and 98 by
default, and `map_layer` and `trend_map`, `preview: false` (without the PNG preview). The maps of classes (land cover,
ecoregions, burn severity) keep the colour of each class.

- *"The map of the median Sentinel-2 NDVI of the summer of 2023 in the Sierra Nevada National Park, with the colours
  between the percentiles 2 and 98."* (`map_layer` with `percentiles: [2, 98]`)
- *"An animation of the annual MODIS NDVI from 2001 to 2024 in the park, each frame with its own colours."*
  (`timelapse` with `same_colours: false`)
- *"The snow cover frequency of the 2021-22 season on its whole scale, 0 to 100 %."* (`map_layer` with `vmin: 0` and
  `vmax: 100`)

## Recipes of the case studies (skills)

The MCP server serves the **recipes** of the case studies done with MonitorEO, to repeat or adapt them: the
disturbances of eight national parks of the EVEREST project (fires, a late frost, a dieback of mountain pine, an
avalanche), eleven case studies of applied management questions (borreguiles and peat bogs, the Spanish fir forest,
the retamar of the Teide, thinned pine plantations, the pine processionary moth, snow and thermal microrefugia,
ungulates and their pastures, snow and dust for the careo channels, the thermal buffering of vegetation and its effect
on the local climate) and the method they followed (`monitoreo-disturbance-case-study`: check the images, the affected area and its
control, severity, anomalies and trends, the recovery with a BACI, validation and citation). Each recipe has the exact
calls of the tools in order (with the newer equivalent where a tool now does a step that was done by hand), the
regions and periods, the results to expect with the file of each number, the pitfalls and the sources.

- They are **skills** of the [extension Skills of MCP](https://modelcontextprotocol.io/extensions/skills/overview)
  (`io.modelcontextprotocol/skills`, with mcp 2): `skills/list` lists them and each one is the resource
  `skill://monitoreo/<name>/SKILL.md`, which the clients with skills load when a task needs it.
- For the clients without the extension: the tool `recipes` (without a name, the list; with a name, its text), and
  also `monitoreo recipes [NAME]` in the command line and `mo_recipes()` in R.
- The [assistant](Assistant) finds them when it searches the manual (also for questions in Spanish).
- Each new case study done with MonitorEO adds its recipe.

## Tips

- The more specific the request, the better: variable, sensor, region (better with its WDPA ID), period and step.
- Long series over large areas take minutes: ask for a monthly or annual step, or for the export to Google Drive.
- Ask for the CSV to check the data and to use them in other programs.
- If a value stands out, ask how many valid images and pixels it has (`n_images`, `n_pixels`).
- The results say which data their values come from (`data_source`, e.g. *COPERNICUS/S2_SR_HARMONIZED (Harmonized
  Sentinel-2 MSI, Level-2A (SR))*, also under the charts) and, if the period begins before the first image of the data
  or ends after the last one of data that ended, `warnings`, which the model tells you (those of a condition of `where`
  begin with «where, the condition on ...»); a period that ends before the first image, falls between Landsat 5 and
  Landsat 8 or begins after today is an error with the dates of the data. `describe_variable` gives them (`data_dates`;
  see [Concepts](Concepts#the-dates-of-the-data)).
- The per-pixel filters are on by default. For the NDSI ask it not to remove snow, and for the NDWI, not to remove
  water (see [Concepts](Concepts#per-pixel-filters)).
- With the shared account you have your research EECUs (25 EECU-h a month, for research only): when they run out,
  you have to switch to your account and your project (the error says so). MonitorEO does not show the EECUs spent.
  When Earth Engine puts the project in restricted mode, the answers warn of it (`quota_warning`)
  ([Concepts](Concepts#eecus-and-research-eecus)).
- Ask "which Earth Engine projects do I have?" to see your Google Cloud projects registered in Earth Engine
  (`own_projects`, after `earthengine authenticate`) and connect with one. Google does not let MonitorEO list all your
  projects, so it gives those it finds (that of `EE_PROJECT` or `earthengine set_project`, those of the Google Cloud
  CLI, the `ee-<user>` project that the Earth Engine registration creates, those of BigQuery and, when one of them has
  the Resource Manager API enabled, all of them), each one checked in Earth Engine without computing: if yours is
  missing, give it anyway ([Earth Engine account](Earth-Engine-account#3-your-project-in-monitoreo)).

## Tools

| Tool | What it does |
|---|---|
| `about` | What MonitorEO-OBSNEV is and who funds it |
| `connect` | Connects to another Earth Engine project |
| `save_parameters` | Saves the parameters of an analysis as JSON, the same in every tool ([Concepts](Concepts#parameters-of-an-analysis)); the tools that write files already write them next to them (`parameters` in their answer) |
| `apply_parameters` | Reads such a JSON (text or file) and says which tool computes it, with which arguments and what cannot be applied, and why, without computing |
| `own_projects` | Your Google Cloud projects registered in Earth Engine (those it finds, without computing), to connect with one; `project`, one more to check |
| `list_variables`, `describe_variable` | Variables of the catalog and their details (`theme` also `terrain`, with the `TWI` of `MERIT Hydro`, and `ecosystems`) |
| `list_classes` | The classes of a categorical layer (`variable` `ECOREGION` or `BIOME`, `sensor` `RESOLVE` by default): their code (for `classes` or `exclude` of `where` and `classes` of `zones`), name, colour and, for the ecoregions, their biome; `text` finds them by their name, `limit` and `lang` (`es`: the biomes in Spanish). Without Earth Engine |
| `describe_asset` | What an image or collection of Earth Engine is, by its ID: image or collection (`collection` or `image`), its bands with their unit, scale and pixel, its dates, its licence and how to cite it |
| `find_datasets` | Search of the Earth Engine data catalog by words in English, dates and area (from the copy of its index: without Earth Engine) |
| `community_themes`, `community_datasets` | Themes and datasets of the GEE Community Catalog, with their ID (from the copy of its index: without Earth Engine) |
| `find_protected_areas` | WDPA protected areas by name, with their ID (`designation` `ramsar`: only Ramsar sites) |
| `find_admin_units` | Administrative units of FAO GAUL 2025 by name, with their code; level 3, the municipalities of Spain (IGN) |
| `find_seas` | [Oceans and seas](Concepts#oceans-and-seas) (the sea areas of the IHO, Marine Regions) by their English name, with their MRGID, area and bounds (without Earth Engine) |
| `find_burnt_areas` | Burnt areas of EFFIS (2000 to today) that touch a region or in a country, the largest first, with their date, hectares and place, and the region of the perimeter of each, `{"effis_id": ID}` ([official perimeters](Concepts#official-perimeters)) |
| `time_series` | Time series (table, CSV and chart); with `doy`, a line per year over the days of the year or, with `interannual` (the metric between the years) or `other_variable` (a second variable of the catalog on the right axis, with `other_sensor`), the seasonal profile of one or two variables; `ylim` and `other_ylim`, the y axes, e.g. `[-1, 1]` |
| `map_layer` | Map: tile URL and preview; with `figure: true`, instead of them, a figure for a report or a paper (PNG with grid, scale bar, north arrow, colour ramp and credits; its path in `file`). A categorical layer (`ECOREGION`, `BIOME`) has the colour of each class and, instead of the colour ramp, the legend of the classes of the region (`classes`), also in the figure |
| `region_stats` | Statistics of a map in each polygon (`stats`: mean, median, minimum, maximum, `std`, `cv` —coefficient of variation, %— and percentiles); of a categorical layer, the majority class (`mode`, the default, with `mode_label`, its code and name) and `count` |
| `download_image` | Map as GeoTIFF on the computer; `crs` `auto`: the UTM zone of the region, or EPSG:6933 if it spans more than 40° of longitude ([Concepts](Concepts#projection-of-the-computations)). A categorical layer gives the codes of its classes, with the legend of those in the file (`classes`) and its README |
| `region_stats` with `zones`, `transect` | Gradients: the statistics of a map in each elevation band (`zones`: `{"variable": "ELEVATION", "sensor": "Copernicus", "breaks": [1500, 2000]}`; also of the `TWI`) or, without `breaks`, in each class of a categorical layer (`{"variable": "BIOME", "sensor": "RESOLVE"}`, and `classes` to keep some), and its profile along a line (`line`: `[[lon, lat], ...]`) with the elevation (not of a categorical layer); each with its chart |
| `area_by_class` | Hectares and % of each class over each feature: of a land cover map of a year (`landcover`, `year`), of the map of a variable cut at some values (`breaks`), of its trend on each pixel (`trend: true`) or of the classes of a categorical layer (`variable` `ECOREGION` or `BIOME` and `sensor` `RESOLVE`, without `breaks` or `trend`: the ecoregions with their biome, and `by_group`, the hectares of each biome), with a bar chart; with `other_year`, the changes of the land cover map between the two years and a Sankey diagram |
| `timelapse` | Animation (timelapse): a GIF (`video: true`, also an MP4) with a frame per year, month, 16 days or day with images, with its date and the same colours in every frame (those of the map of the period, `percentiles`; `same_colours: false`, each frame its own), and its last frame as a picture |
| `rgb_map`, `download_rgb` | True colour of the same images and pixels as a map (the arguments of `map_layer` and `download_image`): tile URL and preview, or GeoTIFF with the bands `red`, `green` and `blue`; only the variables with `rgb` in `list_variables` (Sentinel-2, Landsat and the cloud frequency of MODIS) |
| `download_variables` | Recipe of several variables as GeoTIFF (aligned grids) |
| `trend_table`, `trend_map`, `download_trend` | Seasonal trends: table, tile map and GeoTIFF |
| `anomalies` | [Standardized anomalies](Concepts#standardized-anomalies): the z of each step against the same part of the year in a reference period, and the episodes of consecutive anomalous steps; `compare_map` and `download_comparison` with `z` map them |
| `compare_series`, `compare_map`, `download_comparison` | Comparison of two periods: table, map and GeoTIFF |
| `burn_severity` | Burn severity of a fire: dNBR with the USGS classes, hectares per class and GeoTIFF; the RBR (`index: "RBR"`), continuous; or the RdNBR (`index: "RdNBR"`) with the classes of Miller and Thode (2007), the changed area and its statistics, also with MODIS (`sensor: "Modis"`, Terra, or Aqua with `collection: "MODIS/061/MYD09GA"`); with `perimeter: true`, also the polygons of the burned area in a GeoPackage, to use them as a region (`burned_min`, `min_ha`) |
| `image_count` | Images and valid observations of each step of a period, after the pixel filters, to choose a period ([Concepts](Concepts#per-pixel-filters)) |
| `recovery_metrics`, `recovery_map`, `control_ring` | Severity and recovery after a disturbance (Marcos et al., 2023) over the affected area, its control and their difference (`ring: true`: a control ring around the region), on each pixel (GeoTIFF), and the control ring in a vector file ([Concepts](Concepts#recovery-after-a-disturbance)) |
| `publish_report` | Publishes a report with the files of the results in the [results viewer](Results-viewer#from-the-assistant-mcp) |
| `export_image_to_drive`, `export_time_series_to_drive`, `task_status` | Exports to Google Drive and their status |

The options of each tool are those of the Python function of the same name ([Python](Python-package)), also
`percentiles`, `vmin` and `vmax` of those that make maps ([the colours of the maps](#the-colours-of-the-maps)); the
regions are JSON objects ([Concepts](Concepts#regions)), also a biome of RESOLVE (`{"biome_id": 12}`, or `{"biome_at":
[lon, lat]}`) and any region only within another (`{"biome_id": 12, "within": {"country": "ESP"}}`; see
[Concepts](Concepts#biomes) and [Concepts](Concepts#a-region-within-another-within)). A whole biome spans continents:
give it within a region, or compute with MODIS or the climate at an annual step. An ocean or sea, one of the 101 sea
areas of the IHO of Marine Regions ([oceans and seas](Concepts#oceans-and-seas)), is `{"sea": 3324}` (the MRGID of
`find_seas`) or `{"sea": "Alboran Sea"}` (its English name), or a list of them (the whole Mediterranean is several), and
`{"sea_at": [lon, lat]}` is the sea at a point; over the open sea only the chlorophyll-a of MODIS (`Chl-a`, `Modis`) has
data, and the results of the other variables over a sea carry a warning (`warnings`). A region of more than 100,000 km²
(a country, a biome, most seas) is a [large area](Concepts#large-areas): it is computed by default on pixels of 1 to 10
km, never finer than those of the data, unless `scale` or `resolution` is given. The titles of a list of ecoregions give
their names (*Iberian sclerophyllous and semi-deciduous forests (ecoregion 793 of RESOLVE Ecoregions 2017); ...*), not
*Ecoregion [793, 794]*. The tools that compute take, instead of `variable` and `sensor`, `collection` or `image` with
`band` (one or several), `band_reducer`, `band_scale`, `band_offset`, `unit` and `terrain` ([Other Earth Engine
data](#other-earth-engine-data)). So `variable` and `sensor` are optional, but the dates are not: `time_series`,
`export_time_series_to_drive`, `trend_table`, `trend_map` and `download_trend` require `start` and `end`, and
`compare_series`, `compare_map` and `download_comparison` also `other_start` and `other_end`.
