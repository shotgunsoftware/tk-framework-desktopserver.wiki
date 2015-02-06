# A. Certificate Installation Instructions for Firebox browser

1. Open the Firefox browser.
    * In Windows, from the Tools menu, select Options.
    * In Mac, from the Firefox menu, select Preferences.
2. Go in the tab **Advanced**.
<center>
<img src='firefox_1.png' class='drop-shadow'>
</center>
3. Go in the sub-tab **Certificate**.
4. Go in the Certificate Manager's **Servers** tab.
<center>
<img src='firefox_2.png' class='drop-shadow'>
</center>
5. Click on the **Add Exception...** button.
6. Enter **https://localhost:9000** in Location (or replace 9000 with the value of the *TANK_PORT* environment variable).
<center>
<img src='firefox_3.png' class='drop-shadow'>
</center>
7. Click on the **Get Certificate** button.
<center>
<img src='firefox_4.png' class='drop-shadow'>
</center>
8. Click on the **Confirm Security Exception** button.
9. Click on the **Ok** button in the Certificate manager and exit preferences.
