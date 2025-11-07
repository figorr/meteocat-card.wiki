## Installation

### HACS (From the Store)

1. Open **HACS**.  
2. Search for **Meteocat Card** and install it.
3. Refresh the Lovelace

### Manual

1. Download the `meteocat-card.zip` file from the latest release. 

2. Unzip the file.

3. Copy the compiled file `meteocat-card.js` and `meteocat-card-editor.js` to your Home Assistant `www` folder, preferably in a subfolder for organization:
   
   ```text
   /config/www/meteocat-card/meteocat-card.js
   /config/www/meteocat-card/meteocat-card-editor.js
   ```

4. Place the icon SVGs that are located in /www/meteocat-card/icons into your Home Assistant setup at:

   ```text
   /config/www/meteocat-card/icons/
   ```

5. Add the resource to your Lovelace configuration:

   Go to **Settings > Dashboards > Resources > Add Resource**

   ```yaml
   url: /local/meteocat-card/meteocat-card.js
   type: module
   ```

   ![Meteocat Card resources menu](images/resources_menu.png)

   ![Meteocat Card add resource](images/resources_add.png)

   ![Meteocat Card add resource](images/resources.png)

6. Refresh or hard refresh your web browser.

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

  #### 6.2 Delete navigation data
  Sometimes a refresh is not enough and it is mandatory to delete the navigation data from the web browser.

  Check the troubleshooting guidelines to see how to delete navigation data at the web browser, [Troubleshooting](Troubleshooting)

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

#### Visual editor example

![Meteocat Card sun integration 01](images/icon_path_visual_editor.png)

#### Code editor example

![Meteocat Card sun integration 01](images/icon_path_code_editor.png)

## Icon Setup

Icons are delivered with the custom card. If you want to use different icons ... be aware of the following guidelines.

- a- prefix → animated icons (e.g., a-clear-day.svg)
- s- prefix → static icons (e.g., s-clear-day.svg)
- -day suffix → daytime icon
- -night suffix → nighttime icon
- clear-night ignores the day/night suffix

Example icons:
```css
a-clear-day.svg
a-clear-night.svg
s-rainy-day.svg
s-rainy-night.svg
```

---

📌 Next step: [Configuration](Configuration).

---

⬅️ [Home](Home) | ➡️ [Configuration](Configuration)