# Troubleshooting (FAQ)

## First time setup

### ICONS ARE MISSING

When icons looks broken, probably is due to a wrong icon path.

You can see which is the path where the broken icons are pointing to.

1. Right click in the broken icon image 
2. Copy the URL link of the image. 
3. Paste the URL link in a text editor. You should see something like this `http://XXX.XXX.X.XX:8123/local/meteocat-card/icons/a-rainy-2-night.svg` 
4. `/local/meteocat-card/icons/a-rainy-2-night.svg`. This means the card is searching for the icons at `/local/meteocat-card/icons/`
5. So if you have the icons located in a diferent path. You can edit the icons path using the card code editor.
6. Open the card switch from visual editor to code editor.
7. Edit the **iconPath** to point to the correct path, for example to point to **hacsfiles**

```yaml
type: custom:meteocat-card
entity: weather.meteocat_station_id_weather_town_name
option_static_icons: false
icon_path_type: hacs
iconPath: /hacsfiles/meteocat-card/icons/
```

![Meteocat Card edit icons path](images/code_editor_01.png)

### ALERTS ARE MISSING

Sometimes after the firs setup of the card, alerts are not being shown.

A refresh of your lovelace or web browser is needed.

![Meteocat Card no alerts loaded](images/alerts_not_loaded.png)

   #### To perform a refresh
   ##### - On Windows and Linux
   - Ctrl + F5
     : This is the universal shortcut for a hard refresh in most browsers. 
   - Ctrl + Shift + R
     : This is another common shortcut for a hard refresh. 
   - Ctrl + Click the Reload Button
     : You can hold the Ctrl key and click the browser's reload icon to achieve the same result.

   ##### - On Mac
   - Command + Shift + R
     : For Chrome, Firefox, and Edge, use this shortcut to force a refresh. 
   - Shift + Click the Reload Button
     : In Safari, you can hold the Shift key and click the reload icon to bypass the cache. 
   - Command + Option + E then Reload
     : For a hard refresh in Safari, first press Command + Option + E to empty the cache, then click the Reload button in the toolbar.

After the refresh, the alerts are coming back.

![Meteocat Card alerts loaded](images/alerts_loaded.png)

---

📌 Continue to [Contributing](Contributing).

---

⬅️ [Uninstallation](Uninstallation) | ➡️ [Contributing](Contributing)