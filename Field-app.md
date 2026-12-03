*[Versión en español](App-de-campo)*

# Field app: MonitorEO Campo for Android and iPhone

MonitorEO Campo is the app of MonitorEO for field work. You keep points (by GPS, by touching the map, by coordinates or
imported) and compute the variables of MonitorEO at each of them: the value of the period, the time series, the trend
and the layer around the point. It computes in Google Earth Engine **with the same code as the
[Earth Engine app](Earth-Engine-app)** (`gee/core.js` and `gee/catalog.js`, unchanged), so it gives the same results as
the other tools. The results are kept on the phone and can be seen without coverage.

It is in English and Spanish: the button **EN/ES** of the header changes the language (by default, that of the phone),
and the points, the results and the settings are kept. The assistant answers in the language chosen.

It has a dark mode (since 0.5.1): **Settings → Appearance → Theme** is **Automatic (that of the phone)**, by default,
which follows the phone and changes when it does, or **Light** or **Dark**, whatever the phone says. The page, the
controls of the map, the charts and the bars of the system take its colours; the base map does not change.

## Install

The APK (Android) and the `.ipa` (iPhone) are attached to each
[release of MonitorEO](https://github.com/monitoreo-obsnev/monitoreo/releases) as `MonitorEO-Campo-<version>.apk` and
`MonitorEO-Campo-<version>.ipa`.

### Android (8.0 or later)

1. Download the `.apk` on the phone, or copy it by cable, Drive or Telegram, and open it.
2. Android will ask you to allow **installing unknown apps** for the app you open it from (the browser, Files…).
3. To update, install the new APK over it: the points and the results are kept.

With the cable and USB debugging on, it can also be installed from the computer:
`adb install -r MonitorEO-Campo-<version>.apk`.

### iPhone

**For now, the iPhone version is installed only from a computer, with [Sideloadly](https://sideloadly.io) or
[AltStore](https://altstore.io), and it is for testing.** It is not in the App Store nor in TestFlight. The `.ipa` has
no signature: those tools sign it with your Apple ID when they install it. Opening the `.ipa` on the iPhone itself does
not install it.

With Sideloadly, from Windows or a Mac:

1. On Windows, install iTunes (from apple.com, not from the Microsoft Store). Then install [Sideloadly](https://sideloadly.io).
2. Connect the iPhone by cable, drag the `.ipa` onto Sideloadly, type your Apple ID and press **Start**.
3. On the iPhone, go to **Settings › General › VPN & Device Management** and trust your Apple ID.
4. In **Settings › Privacy & Security**, turn on **Developer Mode** and restart the phone.

With AltStore the steps are similar. Install AltServer on the computer and AltStore on the iPhone, then open the `.ipa`
from AltStore. AltStore renews the signature by itself, over Wi-Fi, while the computer is on with AltServer.

What to know:

- **It expires after 7 days.** With a free Apple ID the signature lasts 7 days, and then the app does not open.
  Install it again the same way (or let AltStore renew it): the points and the results are kept.
- **At most 3 apps.** A free Apple ID has at most 3 apps installed this way at the same time.
- **A secondary Apple ID.** Sideloadly and AltStore are not made by Apple, and you give them your Apple ID: better use
  a secondary one, not your main one.
- **With a Mac and Xcode** it can also be installed from the code (`campo/ios`, see
  [Development](Development#field-app)), with the same expiry of 7 days.

For it to last a year, or to install it without a computer (TestFlight or the App Store), an Apple developer account
(Apple Developer Program) is needed, which MonitorEO does not have yet.

### Update

Once a day, with a connection, the app checks on GitHub whether there is a new version and says so. **Settings →
Versions** shows the version installed and, if there is a newer one, the button **Download the new version**. **Check
for a new version** checks at once. The notice says how to install it:

- if the APK is signed with the key of the app, Android installs it over this one and the points and the results are
  kept;
- if it is signed with a test key, first export the points (**Points → Export**), uninstall the app and import the
  points afterwards; the saved results are lost;
- on the iPhone, install it with Sideloadly or AltStore as the first time, and the data are kept.

## Earth Engine account

In **Settings → Earth Engine account**:

- **The shared account of MonitorEO** (by default): free and with nothing to set up, with 25 EECU-hours a month per
  installation, like the other tools without a project (see [Earth Engine account](Earth-Engine-account)).
- **My service account**: copy to the phone the JSON of a service account registered for Earth Engine, press **Choose the
  service account JSON** and then delete the copy in Downloads. The key stays only in the private storage of the app (on
  the iPhone, in the keychain) and is not backed up. The project is the `project_id` of the JSON, unless you type
  another.

**Test connection** checks the account.

## Use in the field

- **Before leaving**, with wifi: add the points and press **Points → Precompute the sheet of all points**. Also make the series or trends you want to see. Each result is kept with its date.
- **In the field**: ◎ on the map (or **+ My location**) and then save it or **Analyse**. With
  coverage it is computed at once.
- **Analysis** of a point:
  - **Quick sheet**: NDVI, EVI, NDWI and NDSI of Sentinel-2 of the last 60 days, LST of Landsat of 90 days,
    precipitation of ERA5-Land of the last year, elevation and slope.
  - **Value of the period**, **time series** (monthly, 16 days or yearly) and **yearly trend** (Mann-Kendall, Hamed-Rao
    or TFPW, with the slope of Sen and the optional season), as in the other tools (see [Concepts](Concepts)).
  - **Layer on the map**: the variable in a circle of 3 km, kept as an image. It can be seen without coverage too, and
    its legend changes its opacity or hides it.
- **Radius**: the pixel of the point or a circle of 30 to 500 m. If the pixel of the variable is larger than the circle
  (MODIS, climate), the pixel of the point is used. Each result says the pixel size it was computed with, the data it
  used and, with ?, the section of the manual of its variable. Its warnings come under it (⚠), as in the other tools:
  the days of the period without data, or the values of a Landsat variable that is not harmonized from Landsat 5 or 7
  and from Landsat 8 or 9 (e.g. the NDSI across 2013: part of a change may come from the change of sensor, see
  [Concepts](Concepts)). The results kept before version 0.5.2 of the app have none.
- **Quality options** of MonitorEO: the SCS+C topographic correction of the reflectance of Landsat (Sentinel-2 comes
  corrected) and snow also by its NDSI ≥ 0.4.
- **Offline maps**: ⤓ on the map. Frame the area, choose the highest detail and the base map (satellite and/or
  topographic). Before downloading it says the size of the area, the tiles and the approximate MB. The areas downloaded
  are seen or deleted in **Settings → Offline maps**. Download only what you will visit (personal use).
- **Points** are imported and exported as GeoJSON or CSV.

Without coverage there are no new computations, as Earth Engine is in the cloud. The points, the GPS, the results and
layers kept and the base map of the areas downloaded still work.

## Ask (assistant)

The tab **Ask** answers questions about your points, such as "is the summer NDVI increasing here since
2017?". It uses the results kept or computes what it needs with the same functions as the buttons of the analysis.
Before a long computation it asks for confirmation, and each result is kept with the point. The point in the header is
a button to choose the point to ask about: the current location, one of the points kept or a new one, by touching the
map or typing its coordinates.

**Settings → Assistant (Ask)** chooses the model: that of MonitorEO (free, with a daily limit, like the
[assistant](Assistant)) or your own key of Claude, Gemini or GLM. It needs a connection.

Unlike the desktop assistant, here the model **receives the aggregated values** of each result (the mean of the point,
the series, the trend with its p) and its warnings, so that it can explain them. Every number comes from a computation,
a trend is significant only with p < 0.05 and every answer ends with the source of the data. The conversation and those
values go to the provider of the model chosen.

## Cite

The results of the app are cited as those of MonitorEO and Google Earth Engine (see [Home](English#how-to-cite)), with
the references and credits of the data of each variable.

## Suggest a change or report an error

At the end of **Settings**: on GitHub or with the anonymous form, as in the other tools.

## For developers

The code is in the folder `campo` of the repository. How it is built, tested and synchronised with its repository of
development: see [Development](Development#field-app).
