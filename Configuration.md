## Configuration

### Before setting up the Metocat Card for the first time

   You need to have some **sun** sensors, timestamp sensors, that provide sunrise and sunset data.

   The easy way is to install the **sun** integration provided by Home Assistant.

   But you can use your own `device_class` **`timestamp`** sensors.

   ![Meteocat Card sun integration 01](images/sun_integration_01.png)

   ![Meteocat Card sun integration 02](images/sun_integration_02.png)

### Pick the card

   ![Meteocat Card custom cards](images/custom_card_menu.png)

### Using your Meteocat Weather Entity

   Use your Meteocat Weather entity to get full functionality including current conditions, hourly and daily forecasts.

   You can use **visual editor** and **code editor** to configure your card.

   #### (a) Visual editor setup

   - ![Meteocat Card visual editor 01](images/visual_editor_01.png)

   - ![Meteocat Card visual editor 02](images/visual_editor_02.png)

   - ![Meteocat Card visual editor 03](images/visual_editor_03.png)

      And **save**

      Sometimes the alerts are not inmediately being shown so you need to perform a refresh at your lovelace or web browser, as explained above.

   #### (b) Code editor setup

   ```yaml
   type: custom:meteocat-card
   entity: weather.meteocat_station_id_weather_town_name
   sunrise_entity: sensor.sun_next_rising
   sunset_entity: sensor.sun_next_setting
   option_static_icons: false  # set true for static icons
   ```

   - entity: Your Meteocat Weather entity (e.g., weather.meteocat_yourtown)
   - option_static_icons: true for static icons, false for animated icons

     The card automatically selects the correct icon based on the current condition and time of day.

      #### Example Lovelace Card

- ![Meteocat Card code editor 01](images/code_editor_01.png)

- ![Meteocat Card code editor 01](images/code_editor_02.png)

- ![Meteocat Card code editor 01](images/code_editor_03.png)

   ```yaml
   type: custom:meteocat-card
   entity: weather.meteocat_station_id_weather_town_name
   sunrise_entity: sensor.sun_next_rising
   sunset_entity: sensor.sun_next_setting
   option_static_icons: false
   ```

   **The card shows:**

   - Current weather condition and icon
   - Temperature, humidity, pressure, wind speed, bearing, gust, precipitation, precipitation probability, uv index, sunset* and sunrise*
   - Daily forecast
   - Hourly forecast

   Note: For sunset and sunrise you must setup the **Sun integration** and choice your `sunrise_entity: sensor.sun_next_rising` and your `sunset_entity: sensor.sun_next_setting`

## Configuration Options

| Option               | Type    | Default                  | Description                                            |
|----------------------|--------|---------------------------|--------------------------------------------------------|
| `entity`             | string | —                         | **Required.** Your Meteocat weather entity.            |
| `sunrise_entity`     | string | `sensor.sun_next_rising`  | **Required.** From Sun integration.                    |
| `sunset_entity`      | string | `sensor.sun_next_setting` | **Required.** From Sun integration.                    |
| `option_static_icons`| boolean| `false`                   | Use static icons (`true`) or animated icons (`false`). |
| `icons`              | string | `/local/icons/`           | Path to the folder containing the SVG icons.           |

## Notes

- Make sure your Meteocat integration provides a Weather entity (not just individual sensors) to get full card functionality.
- The card dynamically determines day or night icons.
- For best results, keep your /config/www/meteocat-card/icons/ folder updated with the latest icons from the repo.

## Examples

### Basic Usage

```yaml
type: custom:meteocat-card
entity: weather.meteocat_station_id_weather_town_name
sunrise_entity: sensor.sun_next_rising
sunset_entity: sensor.sun_next_setting
option_static_icons: false
```

### Using Animated Icons

```yaml
type: custom:meteocat-card
entity: weather.meteocat_station_id_weather_town_name
sunrise_entity: sensor.sun_next_rising
sunset_entity: sensor.sun_next_setting
option_static_icons: false
```

### Using Static Icons

```yaml
type: custom:meteocat-card
entity: weather.meteocat_station_id_weather_town_name
sunrise_entity: sensor.sun_next_rising
sunset_entity: sensor.sun_next_setting
option_static_icons: true
```

### Example Display

#### Current Weather:

(a) No alerts

![Meteocat Card current weather no alerts](images/current_example_no_alerts.png)

(b) 1 alert

![Meteocat Card current weather no alerts](images/current_example_1_alert.png)

(c) 2 alerts

![Meteocat Card current weather no alerts](images/current_example_2_alerts.png)

#### Daily Forecast:

![Meteocat Card current weather with alerts](images/daily_forecast_2_alerts.png)

#### Hourly Forecast:

![Meteocat Card current weather with alerts](images/houryly_forecast_2_alerts.png)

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