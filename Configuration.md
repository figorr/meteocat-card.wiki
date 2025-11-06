## Configuration

### Pick the card

   ![Meteocat Card custom cards](images/custom_card_menu.png)

### Using your Meteocat Weather Entity

   Use your Meteocat Weather entity to get full functionality including current conditions, hourly and daily forecasts.

   You can use **visual editor** and **code editor** to configure your card.

   #### (a) Visual editor setup

   ![Meteocat Card visual editor 01](images/visual_editor_01.png)

   ![Meteocat Card visual editor 02](images/visual_editor_02.png)

   ![Meteocat Card visual editor 03](images/visual_editor_03.png)

   And **save**

   Sometimes the alerts are not inmediately being shown so you need to perform a refresh at your lovelace or web browser, as explained above.

   #### (b) Code editor setup

   ```yaml
   type: custom:meteocat-card
   entity: weather.home
   default_forecast_view: daily
   option_static_icons: false   # set true for static icons
   icon_path_type: hacs
   iconPath: /hacsfiles/meteocat-card/
   option_show_sun_info: true
   option_show_sun_times: true
   option_show_moon_info: true
   option_show_moon_times: true
   debug: false
   fade_duration: 0.3
   ```

   - entity: Your Meteocat Weather entity (e.g., weather.meteocat_yourtown)
   - option_static_icons: true for static icons, false for animated icons

     The card automatically selects the correct icon based on the current condition and time of day.

   #### Example Lovelace Card

   ![Meteocat Card code editor 01](images/code_editor_01.png)

   ![Meteocat Card code editor 01](images/code_editor_02.png)

   ![Meteocat Card code editor 01](images/code_editor_03.png)

   ```yaml
   type: custom:meteocat-card
   entity: weather.home
   default_forecast_view: daily
   option_static_icons: false
   icon_path_type: hacs
   iconPath: /hacsfiles/meteocat-card/
   option_show_sun_info: true
   option_show_sun_times: true
   option_show_moon_info: true
   option_show_moon_times: true
   debug: false
   fade_duration: 0.3
   ```

   **The card shows:**

   - Current weather condition and icon
   - Temperature, humidity, pressure, wind speed, bearing, gust, precipitation, precipitation probability, uv index, sunset* and sunrise*
   - Daily forecast
   - Hourly forecast

## Configuration Options

| Option                   | Type    | Default                           | Description                                                |
|--------------------------|-------- |-----------------------------------|------------------------------------------------------------|
| `entity`                 | string  | —                                 | **Required.** Your Meteocat weather entity.                |
| `default_forecast_view`  | boolean | `daily`                           | Use daily view (`daily`) or hourly view (`hourly`).        |
| `option_static_icons`    | boolean | `false`                           | Use static icons (`true`) or animated icons (`false`).     |
| `icon_path_type`         | string  | `hacs`                            | Use `hacs` or `manual` according to your installation.     |
| `iconPath`               | string  | `/hacsfiles/meteocat-card/`       | Path to the folder containing the SVG icons.               |
| `option_show_sun_info`   | boolean | `true`                            | Use `false` to disable sun info sensors.                   |
| `option_show_sun_times`  | boolean | `true`                            | Use `false` to disable sunrise and sunset sensors.         |
| `option_show_moon_info`  | boolean | `true`                            | Use `false` to disable moon info sensors.                  |
| `option_show_moon_times` | boolean | `true`                            | Use `false` to disable moonrise and moonset sensors.       |
| `debug`                  | boolean | `false`                           | Use `true` to enable debug.                                |
| `fade_duration`          | float   | `0.3`                             | Value between `0.0` and `1.0` for transition daily/hourly. |

## Notes

- Make sure your Meteocat integration provides a Weather entity (not just individual sensors) to get full card functionality.
- The card dynamically determines day or night icons.
- For best results, keep your icons folder updated with the latest icons from the repo.

## Icon Path Setup

The card needs to know the path to its custom icons. The path depends on how you installed the card, by default HACS installation.

So if you are using the visual editor you can pick **manual** or **HACS intallation**, the card will set the proper icon path.

In case you are using code editor, the **HACS installation icon path** is the option set by default.

You can edit the icons path if you placed the icons in a different place. You have to edit **iconPath**: `iconPath: /hacsfiles/meteocat-card/`

### Manual installation:

`/local/meteocat-card/icons/`

or which is the same:

`/config/www/meteocat-card/icons/`

### HACS installation:

`/hacsfiles/meteocat-card/`

## Examples

### Basic Usage

```yaml
type: custom:meteocat-card
entity: weather.meteocat_station_id_weather_town_name
default_forecast_view: daily
option_static_icons: false
icon_path_type: hacs
iconPath: /hacsfiles/meteocat-card/
option_show_sun_info: true
option_show_sun_times: true
option_show_moon_info: true
option_show_moon_times: true
debug: false
fade_duration: 0.3
```

### Using Animated Icons

```yaml
type: custom:meteocat-card
entity: weather.meteocat_station_id_weather_town_name
default_forecast_view: daily
option_static_icons: false
icon_path_type: hacs
iconPath: /hacsfiles/meteocat-card/
option_show_sun_info: true
option_show_sun_times: true
option_show_moon_info: true
option_show_moon_times: true
debug: false
fade_duration: 0.3
```

### Using Static Icons

```yaml
type: custom:meteocat-card
entity: weather.meteocat_station_id_weather_town_name
default_forecast_view: daily
option_static_icons: true
icon_path_type: hacs
iconPath: /hacsfiles/meteocat-card/
option_show_sun_info: true
option_show_sun_times: true
option_show_moon_info: true
option_show_moon_times: true
debug: false
fade_duration: 0.3
```

## Example Display

### Current Weather:

(a) No alerts

![Meteocat Card current weather no alerts](images/current_example_no_alerts.png)

(b) 1 alert

![Meteocat Card current weather no alerts](images/current_example_1_alert.png)

(c) 2 alerts

![Meteocat Card current weather no alerts](images/current_example_2_alerts.png)

### Daily Forecast:

![Meteocat Card current weather without alerts](images/daily_forecast_no_alerts.png)

### Hourly Forecast:

![Meteocat Card current weather without alerts](images/houryly_forecast_no_alerts.png)

## Features

- ✅ Display temperature, humidity, wind speed, and precipitation among other
- ✅ Shows a weather icon according to the condition and time of day
- ✅ Supports animated (a-) or static (s-) icons
- ✅ Displays hourly and daily forecasts when using a Weather entity
- 🚧 Lightweight and compatible with Home Assistant 2025+
- 🛠️ Early stage — more features will be added (styling, additional forecasts, etc.)

---

📌 Continue to [Uninstallation](Uninstallation).

---


⬅️ [Installation](Installation) | ➡️ [Uninstallation](Uninstallation)