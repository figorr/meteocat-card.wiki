# 🗑️ Uninstalling the Meteocat Card

If you no longer want to use Meteocat Card:

1. Go to **Settings > Dashboards > Resources**.  

   ![Meteocat Card resources menu](images/resources_menu.png)

2. Remove the Meteocat Card Resource.

   ![Meteocat Card remove resource](images/resources_remove.png)

3. Remove the card from the installer you used:

   **Marketplace (Home Assistant 2026.11 or newer):**
   - Go to **Settings > Marketplace**.
   - Search for **Meteocat Card** and open its repository page.
   - Select **Remove**.

   **HACS (Home Assistant 2026.10 or older):**
   - Go to **HACS**.
   - Search for **Meteocat Card** and click **Remove**.

   ![Remove plugin from HACS](images/remove_hacs.png)

   **Manual installation:**
   - Delete the card files and icons from `/config/www/meteocat-card/`.

   After this, **Refresh Lovelace and your web browser**.

4. Refresh or hard refresh your web browser.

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
     
5. **Restart Home Assistant** if the card or resource remains loaded.

---

📌 Continue to [Troubleshooting](Troubleshooting).

---

[◀️ Configuration](Configuration) | [Troubleshooting ▶️](Troubleshooting)