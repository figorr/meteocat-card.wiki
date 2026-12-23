## Configuration

### Pick the card

   ![Meteocat Card custom cards](images/custom_card_menu.png)

### Using your Meteocat Weather Entity

   Use your Meteocat Weather entity to get full functionality including current conditions, hourly and daily forecasts.

   You can use **visual editor** and **code editor** to configure your card.

   #### (a) Visual editor setup

   The visual editor groups the options into collapsible cards — **Tarjeta**, **Cabecera e iconos**, **Alertas** and **Detalles actuales** (with **Sol**, **Luna** and **Otros** subgroups) — and shows a live preview next to the editor.

   <table>
     <tr>
       <td><img src="images/visual_editor.png" alt="Meteocat Card visual editor in light theme" width="260"></td>
       <td><img src="images/visual_editor_dark.png" alt="Meteocat Card visual editor in dark theme" width="260"></td>
     </tr>
     <tr>
       <td><img src="images/visual_editor_header.png" alt="Header and icon options in the visual editor" width="330"></td>
       <td><img src="images/visual_editor_details.png" alt="Alert options and current detail subgroups in the visual editor" width="330"></td>
     </tr>
   </table>

   And **save**

   Sometimes the alerts are not inmediately being shown so you need to perform a refresh at your lovelace or web browser, as explained above.

   #### (b) Code editor setup

   ```yaml
   type: custom:meteocat-card
   entity: weather.home
   default_forecast_view: daily
   option_static_icons: false   # set true for static icons
   icon_path_type: marketplace
   iconPath: /local/community/meteocat-card/icons/
   option_show_sun_info: true
   option_show_sun_times: true
   option_show_moon_info: true
   option_show_moon_times: true
   option_show_eto: true
   option_show_chart: true
   option_detail_tap_more_info: true
   option_show_alert_badges: true
   option_alert_details_collapsed: true
   debug: false
   fade_duration: 0.3
   ```

   - entity: Your Meteocat Weather entity (e.g., weather.meteocat_yourtown)
   - option_static_icons: true for static icons, false for animated icons

     The card automatically selects the correct icon based on the current condition and time of day.

   #### Example Lovelace Card

   ![Meteocat Card code editor](images/code_editor.png)

   ```yaml
   type: custom:meteocat-card
   entity: weather.home
   default_forecast_view: daily
   option_static_icons: false
   icon_path_type: marketplace
   iconPath: /local/community/meteocat-card/icons/
   option_show_sun_info: true
   option_show_sun_times: true
   option_show_moon_info: true
   option_show_moon_times: true
   option_show_eto: true
   option_show_chart: true
   option_detail_tap_more_info: true
   option_show_alert_badges: true
   option_alert_details_collapsed: true
   debug: false
   fade_duration: 0.3
   ```

   **The card shows:**

   - Current weather condition and icon
   - Temperature, humidity, pressure, wind speed, bearing, gust, precipitation, precipitation probability, uv index, sunset* and sunrise*
   - Daily forecast
   - Hourly forecast
   - Forecast trend chart (shown by default)
   - Full-width SMP alert rows with expiry and clickable details

## Configuration Options

| Option                   | Type    | Default                           | Description                                                |
|--------------------------|-------- |-----------------------------------|------------------------------------------------------------|
| `entity`                 | string  | —                                 | **Required.** Your Meteocat weather entity.                |
| `default_forecast_view`  | boolean | `daily`                           | Use daily view (`daily`) or hourly view (`hourly`).        |
| `option_static_icons`    | boolean | `false`                           | Use static icons (`true`) or animated icons (`false`). When `true`, the CSS weather effects also freeze in a representative still frame (precipitation, clouds and stars remain visible; storms show a static bolt). |
| `icon_pack`              | string  | `classic`                         | Icon set: `classic` (animated or static SVG, controlled by `option_static_icons`), `photoreal_header` (photoreal header, classic forecasts) or `photoreal` (all forecasts). YAML only; in the visual editor use **Cabecera**. |
| `option_weather_effects` | string  | `off`                             | CSS weather effects layer: `off`, `subtle` or `full`. The visual editor sets `off` with **Cabecera → Clásica** and `subtle` with **Cabecera → Clásica (con efectos)** or **Cabecera → Realista**; `full` is YAML only. Disabled automatically with `prefers-reduced-motion`. |
| `option_show_chart`      | boolean | `true`                            | Use `false` to hide the forecast trend chart.              |
| `option_show_astronomy`  | boolean | `false`                           | Use `true` to add the Astronomy tab with a sun hero, sun/moon arcs, and next events. |
| `option_detail_tap_more_info` | boolean | `true`                         | Use `false` to disable opening the entity more-info dialog from current metrics, temperature, and feels-like. |
| `option_show_alert_badges` | boolean | `true`                         | Use `false` to hide the colored SMP alert rows while keeping alert details available. |
| `option_alert_details_collapsed` | boolean | `true`                  | Use `false` to show alert details expanded by default. |
| `option_highlight_alert_details` | boolean | `true`                  | Use `false` to highlight only the selected alert instead of coloring every detail block. |
| `icon_path_type`         | string  | `marketplace`                     | Use `marketplace` or `manual` according to your installation. Legacy `hacs` is migrated automatically. |
| `iconPath`               | string  | `/local/community/meteocat-card/icons/` | Path to the folder containing the SVG icons.          |
| `option_show_sun_info`   | boolean | `true`                            | Use `false` to disable sun info sensors.                   |
| `option_show_sun_times`  | boolean | `true`                            | Use `false` to disable sunrise and sunset sensors.         |
| `option_show_moon_info`  | boolean | `true`                            | Use `false` to disable moon info sensors.                  |
| `option_show_moon_times` | boolean | `true`                            | Use `false` to disable moonrise and moonset sensors.       |
| `debug`                  | boolean | `false`                           | Use `true` to enable debug.                                |
| `fade_duration`          | float   | `0.3`                             | Value between `0.0` and `1.0` for transition daily/hourly. |

### Forecast trend chart

The forecast trend chart is shown by default. Hide it with `option_show_chart: false`:

```yaml
type: custom:meteocat-card
entity: weather.home
option_show_chart: false
```

The chart follows the selected daily or hourly forecast and moves together with the forecast cards. The daily view shows maximum and minimum temperatures; the hourly view shows the temperature line and precipitation columns in mm.

The legend entries are interactive. In the daily view, **Max** and **Min** scroll to the day with the highest maximum or lowest minimum temperature. In the hourly view, the temperature group exposes **Max** and **Min** actions, and the rain group exposes **Start** and **Max** actions. Only the circle for the highest maximum temperature and the circle for the lowest minimum temperature are enlarged; the rest keep their normal size, and the buttons only scroll to the relevant point. The peak rain badge and value are also enlarged. The actions inside the hourly legend are separated with a slash.

Click the forecast slider bar (or reach it with Tab) and use the arrow keys, Home/End and PageUp/PageDown. When it is moved from the first item, a highlighted **Start** button appears next to the forecast tabs to return to the first item.

![Meteocat Card daily forecast trend chart](images/chart_daily.png)

![Meteocat Card hourly forecast trend chart](images/chart_hourly.png)

### Astronomy tab

Set `option_show_astronomy: true` to add an **Astronomy** tab next to the daily and hourly forecasts. It is disabled by default.

The tab shows a sun hero and two panels:

- **Sun hero:** an interactive globe with continents, the day/night terminator, the subsolar point, and the observer location, plus the current local time and light phase, the sun altitude and direction, the shadow length for a 1.80 m person, a daylight slider that previews any time of day, a **Now** button, and clickable golden/blue hour ranges.
- **Sol / Luna toggles:** open and close the sun and moon panels below the hero. Both start collapsed.
- **Sun:** today's sunrise/sunset, solar arc with the current position when visible, daylight duration, next sunrise, next sunset, solar noon, elevation and azimuth.
- **Moon:** moonrise/moonset, lunar arc with the current position when visible, and two rows of cells: phase and illumination, visible time, distance and lunar day; then the next new moon, first quarter, full moon and last quarter ordered by date and shown as day plus abbreviated month.

The panels are side by side on wide cards and stacked on narrow layouts. Enabling this option requires a recent Meteocat integration version with the astronomy attributes; older installations only provide fallback values.

When the globe is dragged, a small centre button appears to return it to the observer position. Double-click and double-tap do the same. The daylight slider is keyboard accessible: click it or reach it with Tab, then use the arrow keys.

<table>
  <tr>
    <td><img src="images/astronomy_tab.png" alt="Astronomy tab during the day" width="420"></td>
    <td><img src="images/astronomy_tab_night.png" alt="Astronomy tab during the night" width="420"></td>
  </tr>
  <tr>
    <td><img src="images/astronomy_sun_panel.png" alt="Sun panel during the day" width="420"></td>
    <td><img src="images/astronomy_moon_panel.png" alt="Moon panel" width="420"></td>
  </tr>
  <tr>
    <td><img src="images/astronomy_sun_panel_night.png" alt="Sun panel during the night" width="420"></td>
    <td><img src="images/astronomy_moon_panel_night.png" alt="Moon panel during the night" width="420"></td>
  </tr>
</table>

#### Legend actions

<table>
  <tr>
    <td><img src="images/daily_temp_max_button.png" alt="Daily maximum temperature action" width="300"></td>
    <td><img src="images/daily_temp_min_button.png" alt="Daily minimum temperature action" width="300"></td>
  </tr>
  <tr>
    <td><img src="images/hourly_temp_max_button.png" alt="Hourly maximum temperature action" width="300"></td>
    <td><img src="images/hourly_temp_min_button.png" alt="Hourly minimum temperature action" width="300"></td>
  </tr>
  <tr>
    <td><img src="images/hourly_first_rain_button.png" alt="First rain action" width="300"></td>
    <td><img src="images/hourly_max_rain_button.png" alt="Maximum rain action" width="300"></td>
  </tr>
</table>

### Clickable current details

With `option_detail_tap_more_info: true` (default), current metrics, temperature, and feels-like are clickable when they have a dedicated entity configured or discovered. Clicking, or pressing Enter/Space, opens Home Assistant's more-info dialog for that entity. Values read from weather attributes without their own entity are not marked as clickable.

![Meteocat Card current details hover](images/current_details_hover.png)

![Meteocat Card current details more info](images/current_details_more_info.png)

### Alert badges and details

When Meteocat reports alerts, the card displays one full-width row for each alert type. Each row uses a warm variation of the official SMP danger color based on the `peligro` attribute: moderate (`1-2`, yellow), high (`3-4`, orange), and very high (`5-6`, red). The row also shows the alert name, a text level, and the start and end times when available. Start and end times use the comarca-specific window when the integration exposes it, falling back to the global alert window. Future alerts show an **Upcoming** label and their start time, so they are not mistaken for currently active alerts; once an alert starts, the label changes to **Ends** and shows the end time. Rows are ordered by expiry time, soonest first; if two alerts expire at the same time, the higher danger level is shown first.

![Meteocat Card alert badges](images/alerts_badges.png)

Clicking or keyboard-activating a row opens the alert details section, scrolls to the matching alert, and highlights it with the same background color as its badge. Clicking the same badge again closes the details and clears the highlight. The detail header also shows the alert level as a colored pill. Each alert type has its own row and detail block.

The alert details also show whether the selected alert came from the official API or from the public SMP feed. The label is translated according to your Home Assistant language.

![Meteocat Card alert details with API source](images/alerts_details.png)

![Meteocat Card alert details with public feed source](images/alerts_details_public.png)

By default, every alert detail block is colored by its alert level. In that mode, clicking any badge while the details are open closes them without clearing the colors. Set `option_highlight_alert_details: false` to highlight only the selected alert.

![Meteocat Card alert details highlighted by level](images/alerts_highlighted.png)

The visual editor exposes the alert behavior in the **Alert options** section:

![Meteocat Card alert editor options](images/alerts_editor_options.png)

The same option is available in the code editor:

![Meteocat Card alert options in code editor](images/alerts_code_editor_options.png)

When there are no active alerts, the same row layout shows a green “No alerts” badge. Set `option_alert_details_collapsed: false` to show the details expanded by default. Set `option_show_alert_badges: false` to hide the colored rows while keeping the details section available. The expanded/collapsed state is kept while the card refreshes.

## Notes

- Make sure your Meteocat integration provides a Weather entity (not just individual sensors) to get full card functionality.
- The card dynamically determines day or night icons.
- For best results, keep your icons folder updated with the latest icons from the repo.

## Icon Path Setup

The card needs to know the path to its custom icons. The path depends on how you installed the card. The default is **Marketplace installation**.

In the visual editor, pick **Marketplace installation** or **Manual installation** and the card will set the proper icon path.

When using the code editor, **Marketplace installation** is the default option.

You can edit the icon path if you placed the icons somewhere else. Change **iconPath** in the card YAML.

### Marketplace installation:

`/local/community/meteocat-card/icons/`

Marketplace installs the icons in the `icons` subfolder next to the card files. The card checks that folder first and falls back to the legacy layout (icons next to the JS), so older HACS installations keep working. Existing configurations using `icon_path_type: hacs` or an `/hacsfiles/...` path are migrated automatically to the equivalent `/local/...` path.

### Manual installation:

`/local/meteocat-card/icons/`

or which is the same:

`/config/www/meteocat-card/icons/`

### Header style (visual editor)

In the visual editor, the **Cabecera** selector offers three options:

- **Clásica** (default): classic icons in the header and no CSS weather effects (`icon_pack: classic`, `option_weather_effects: off`).
- **Clásica (con efectos)**: classic icons in the header (and forecasts) plus subtle vector weather effects (`icon_pack: classic`, `option_weather_effects: subtle`).
- **Realista**: photoreal picture in the current-condition header plus photorealistic weather effects (cloud, fog, rain texture and lightning sprites from `icons/photoreal/effects/` combined with soft particles); the forecasts keep the classic icons (`icon_pack: photoreal_header`, `option_weather_effects: subtle`). Recommended when you want the realistic header: at forecast size the realistic pictures make rain, snow or hail harder to tell apart.

### Realistic headers and effects

<table>
  <tr>
    <td><img src="images/header_realistic_partly_cloudy_light.jpg" alt="Realistic partly cloudy header in light theme" width="260"></td>
    <td><img src="images/header_realistic_partly_cloudy_dark.jpg" alt="Realistic partly cloudy header in dark theme" width="260"></td>
  </tr>
  <tr>
    <td><img src="images/header_realistic_clear_day.jpg" alt="Realistic clear day header with warm glow and floating motes" width="260"></td>
    <td><img src="images/header_realistic_clear_night.png" alt="Realistic clear night header with moon and stars" width="260"></td>
  </tr>
</table>

### Installing the photoreal icons

- **Manual installation**: copy the `icons` folder (classic `.svg` files plus the `photoreal` subfolder with the `.webp` files and the `photoreal/effects/` sprites) to `/config/www/meteocat-card/icons/`, served as `/local/meteocat-card/icons/`. The photoreal files live in `/config/www/meteocat-card/icons/photoreal/`.
- **Marketplace / HACS installation**: the card looks for them in `/local/community/meteocat-card/icons/photoreal/`, inside the installed `meteocat-card/icons/photoreal/` folder. The release archive includes the whole `icons/` tree.
- If `icons/photoreal/` is missing, the card falls back to the classic icons automatically.

### Advanced options (YAML only)

The visual editor hides the photoreal forecast icons and the `full` effects level. Both are still available in YAML for advanced users and future use:

- `icon_pack`:
  - `classic` (default): animated or static SVG icons, selected with `option_static_icons`.
  - `photoreal_header`: photoreal picture in the current-condition header, classic icons in the daily and hourly forecasts.
  - `photoreal`: photoreal pictures also in the daily and hourly forecasts. Photoreal icons are static WebP pictures with transparent backgrounds and day/night variants (included in `icons/photoreal/`); `option_static_icons` does not affect them.
- `option_weather_effects`: decorative CSS animation layer on top of the card:
  - `off` (default): no effects.
  - `subtle`: about half the particles and clouds of `full`, a softer ambient tint (50 % opacity), no sun rays and no lightning bolt (only a faint flash in storms).
  - `full`: double the particles and clouds, full-strength ambient tint, rotating sun rays on clear and partly cloudy days, and a visible lightning bolt with brighter flashes in storms.

The effects automatically use one of two visual styles depending on the header: classic vector effects for classic icons, and photorealistic effects for the photoreal header (photoreal cloud, fog, rain texture and lightning sprites from `icons/photoreal/effects/` combined with soft CSS particles). If the `icons/photoreal/effects/` folder is missing, the realistic header automatically falls back to the soft CSS effects. The effects follow the current condition and day/night state: sun rays and floating motes for clear days, twinkling stars for clear nights (spread across the sky behind the clouds and content, so clouds hide them naturally while texts stay above), drifting clouds kept in the header area: backdrop clouds behind the title/town/timestamp and behind the temperature/feels-like block (the latter may pass over the condition text when it is long), while the remaining clouds avoid the current-condition icon and text; clouds never cover the details grid, rain, heavy rain, snow, sleet, hail, fog, wind gusts, dust haze, lightning flashes and thunderstorm rain. `unknown` conditions show no effects. The layer is decorative (`aria-hidden`), is drawn behind the card texts and controls (animated and static), in light theme gives the title, town, timestamp, temperature and feels-like white text with a dark shadow whenever the header has clouds (the current-condition text keeps its normal colour), and in dark theme adds a text shadow and white secondary text for every condition, so clouds do not hurt readability, never blocks clicks, does not restart on every entity update, and is hidden when printing. With `option_static_icons: true` the effects are frozen in a representative still frame: precipitation, motes, fog and stars remain visible but still, clouds stop drifting and storms show a static bolt with a soft flash. With `prefers-reduced-motion: reduce` the particles and flashes are removed and only the static tint remains. If an older installation lacks `icons/photoreal/`, the card falls back to classic icons automatically.

## Examples

### Basic Usage

```yaml
type: custom:meteocat-card
entity: weather.meteocat_station_id_weather_town_name
default_forecast_view: daily
option_static_icons: false
icon_path_type: marketplace
iconPath: /local/community/meteocat-card/icons/
option_show_sun_info: true
option_show_sun_times: true
option_show_moon_info: true
option_show_moon_times: true
option_show_eto: true
option_show_chart: true
option_detail_tap_more_info: true
option_show_alert_badges: true
option_alert_details_collapsed: true
debug: false
fade_duration: 0.3
```

### Using Animated Icons

```yaml
type: custom:meteocat-card
entity: weather.meteocat_station_id_weather_town_name
default_forecast_view: daily
option_static_icons: false
icon_path_type: marketplace
iconPath: /local/community/meteocat-card/icons/
option_show_sun_info: true
option_show_sun_times: true
option_show_moon_info: true
option_show_moon_times: true
option_show_eto: true
option_show_chart: true
option_detail_tap_more_info: true
option_show_alert_badges: true
option_alert_details_collapsed: true
debug: false
fade_duration: 0.3
```

### Using Static Icons

```yaml
type: custom:meteocat-card
entity: weather.meteocat_station_id_weather_town_name
default_forecast_view: daily
option_static_icons: true
icon_path_type: marketplace
iconPath: /local/community/meteocat-card/icons/
option_show_sun_info: true
option_show_sun_times: true
option_show_moon_info: true
option_show_moon_times: true
option_show_eto: true
option_show_chart: true
option_detail_tap_more_info: true
option_show_alert_badges: true
option_alert_details_collapsed: true
debug: false
fade_duration: 0.3
```

## Example Display

### Current Weather:

(a) No alerts

![Meteocat Card current weather no alerts](images/current_example_no_alerts.png)

(b) 1 alert

![Meteocat Card current weather with one alert](images/current_example_1_alert.png)

(c) Multiple alerts

![Meteocat Card current weather with multiple alerts](images/current_example_2_alerts.png)

### Daily Forecast:

![Meteocat Card daily forecast without alerts](images/daily_forecast_no_alerts.png)

![Meteocat Card daily forecast with one alert](images/daily_forecast_1_alert.png)

![Meteocat Card daily forecast with three alerts](images/daily_forecast_3_alerts.png)

### Hourly Forecast:

![Meteocat Card hourly forecast without alerts](images/houryly_forecast_no_alerts.png)

## Features

- ✅ Display temperature, humidity, wind speed, and precipitation among other
- ✅ Shows a weather icon according to the condition and time of day
- ✅ Supports animated (a-) or static (s-) icons
- ✅ Displays hourly and daily forecasts when using a Weather entity
- ✅ Shows full-width SMP alert rows with start/end times, upcoming status, sorting, and click-to-details highlighting
- ✅ Shows whether each alert comes from the official API or the public SMP feed
- 🚧 Lightweight and compatible with Home Assistant 2025+
- 🛠️ Early stage — more features will be added (styling, additional forecasts, etc.)

---

📌 Continue to [Uninstallation](Uninstallation).

---


⬅️ [Installation](Installation) | ➡️ [Uninstallation](Uninstallation)
