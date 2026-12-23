## Installation

Starting with Home Assistant 2026.11, [HACS is built into Home Assistant as the Marketplace](https://www.home-assistant.io/integrations/marketplace/). On Home Assistant 2026.10 or older, use the HACS instructions below.

### Marketplace (Home Assistant 2026.11 or newer)

#### From the catalog

1. Go to **Settings > Marketplace**.
2. Search for **Meteocat Card** and open its repository page.
3. Select **Install**.
4. Refresh Lovelace and your browser.

#### Using a custom repository

Use this only if **Meteocat Card** is not available in the Marketplace catalog.

1. Go to **Settings > Marketplace**.
2. Select **Add from link** and enter `https://github.com/figorr/meteocat-card`.
3. Select **Add**. A GitHub connection is required for custom repositories.
4. Open the **Meteocat Card** repository and select **Install**.
5. Refresh Lovelace and your browser.

### HACS (Home Assistant 2026.10 or older)

1. Open **HACS**.
2. Search for **Meteocat Card** and install it.
3. Refresh Lovelace and your browser.

### Manual

1. Download the `meteocat-card.zip` file from the latest release. 

2. Unzip the file.

3. Copy the compiled file `meteocat-card.js` and `meteocat-card-editor.js` to your Home Assistant `www` folder, preferably in a subfolder for organization:
   
   ```text
   /config/www/meteocat-card/meteocat-card.js
   /config/www/meteocat-card/meteocat-card-editor.js
   ```

4. Copy the `icons` folder included in the release to your Home Assistant setup at:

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

The card needs to know the path to its custom icons. The path depends on how you installed the card. The default is **Marketplace installation**.

In the visual editor, pick **Marketplace installation** or **Manual installation** and the card will set the proper icon path.

When using the code editor, **Marketplace installation** is the default option.

You can edit the icon path if you placed the icons somewhere else. Change **iconPath** in the card YAML.

### Marketplace installation:

`/local/community/meteocat-card/`

Marketplace installs the icons in the same folder as the card. Existing configurations using `icon_path_type: hacs` or an `/hacsfiles/...` path are migrated automatically to the equivalent `/local/...` path.

### Manual installation:

`/local/meteocat-card/icons/`

or which is the same:

`/config/www/meteocat-card/icons/`

#### Visual editor example

![Meteocat Card icon path in the visual editor](images/icon_path_visual_editor.png)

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