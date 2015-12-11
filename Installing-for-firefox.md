# Certificate Installation Instructions for Firefox browser

1. Open the Firefox browser.
    * In Windows, from the Tools menu, select Options.
    * In Mac, from the Firefox menu, select Preferences.
1. Go in the tab **Advanced**.
<center>
<img src='images/firefox_1.png' class='drop-shadow'>
</center>
1. Go in the sub-tab **Certificates**.
1. Click on the **View Certificates** button.
1. Go in the Certificate Manager's **Servers** tab.
<center>
<img src='images/firefox_2.png' class='drop-shadow'>
</center>
1. Click on the **Add Exception...** button.
1. Enter **https://localhost:9000** in Location (or replace 9000 with the value of the *TANK_PORT* environment variable).
<center>
<img src='images/firefox_3.png' class='drop-shadow'>
</center>
1. Click on the **Get Certificate** button (Make sure that the shotgun desktop is running for this operation to work).
<center>
<img src='images/firefox_4.png' class='drop-shadow'>
</center>
1. Click on the **Confirm Security Exception** button.
1. Click on the **Ok** button in the Certificate manager and exit preferences.
