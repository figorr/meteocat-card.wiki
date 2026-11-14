# Troubleshooting (FAQ)

## First time setup

### ICONS ARE MISSING

When icons looks broken, probably is due to a wrong icon path.

You can see which is the path where the broken icons are pointing to.

1. Right click in the broken icon image 
2. Copy the URL link of the image. 
3. Paste the URL link in a text editor. You should see something like this `http://XXX.XXX.X.XXX:8123/local/community/meteocat-card/a-cloudy-3-night.svg`
4. The path `/local/community/meteocat-card/` means the card is looking for the icons in the Marketplace installation folder.
5. If you have the icons in a different path, edit the icon path using the card code editor.
6. Open the card and switch from the visual editor to the code editor.
7. Edit **iconPath** to point to the correct path. For a manual installation, use **/local/meteocat-card/icons/** (or **/config/www/meteocat-card/icons/**).

```yaml
type: custom:meteocat-card
entity: weather.meteocat_station_id_weather_town_name
option_static_icons: false
icon_path_type: manual
iconPath: /config/www/meteocat-card/icons/
debug: false
```

Existing configurations that still use `icon_path_type: hacs` or an `/hacsfiles/meteocat-card/...` path are migrated automatically to `/local/community/meteocat-card/...`.

![Meteocat Card edit icons path](images/code_editor_01.png)

### ALERTS ARE MISSING

Sometimes after the firs setup of the card, alerts are not being shown.

A refresh of your lovelace or web browser is needed.

![Meteocat Card no alerts loaded](images/alerts_not_loaded.png)

   #### 6.1 To perform a refresh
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
  
  #### 6.2 Delete navigation data
  Sometimes a refresh is not enough and it is mandatory to delete the navigation data from the web browser.

  ##### 6.2.a Chrome
  ![Delete navigation data Chrome 01](images/delete_navigation_data_chrome_01.png)

  ![Delete navigation data Chrome 02](images/delete_navigation_data_chrome_02.png)

  ##### 6.2.b Firefox
  ![Delete navigation data Firefox 01](images/delete_navigation_data_firefox_01.png)

  ![Delete navigation data Firefox 02](images/delete_navigation_data_firefox_02.png)

After the refresh, the alerts are coming back.

![Meteocat Card alerts loaded](images/daily_forecast_no_alerts.png)

## After first time setup

### NEW CARD FEATURES ARE NOT BEING SHOWN
Sometimes after a new card update, the new features are not being shown. This requires to perform a web browser refresh or even to delete the navigation data from the web browser. Please follow the guidelines described above for the missing alerts.

### DEBUG

You can enable debug at the code editor, setting `debug: true`. By default is set to `false`.

Then you can see the logs in the browser console.

```yaml
type: custom:meteocat-card
entity: weather.meteocat_station_id_weather_town_name
option_static_icons: false
icon_path_type: marketplace
iconPath: /local/community/meteocat-card/
debug: true
```

---

📌 Continue to [Contributing](Contributing).

---

⬅️ [Uninstallation](Uninstallation) | ➡️ [Contributing](Contributing)