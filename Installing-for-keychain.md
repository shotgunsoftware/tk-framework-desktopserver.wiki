# Add a Certificate to Keychain Access
*Note: You only need to do this once for all browsers that needs a certificate added to Keychain Access.*

1. In **Launchpad** open **Keychain Access**
1. In the *Keychains* section (upper left), make sure you have the **login** section selected.
<center>
<img src='images/keychain_start.png' class='drop-shadow'>
</center>
1. In the *Category* section (bottom left), make sure you have the **Certificates** section selected.
1. Select the **File** menu's **Import Items**.
<center>
<img src='images/keychain_import.png' class='drop-shadow'>
</center>
1. Select the certificate file (the *server.crt* file generated in [[Generating a Certificate]]). Make sure the
destination is *login*.
1. Click the **Always Trust** button in the certificate validation window.
<center>
<img src='images/certificate_import.png' class='drop-shadow'>
</center>
1. **Double-click** on the newly generated certificate (possibly named "localhost" for self-signed certificates).
1. Make sure that in the **Trust** section, both **Secure Socket Layer (SSL)** and **X.509 Basic Policy** are
set to **Always Trust**.
<center>
<img src='images/certificate_trust.png' class='drop-shadow'>
</center>
1. Restart Browser
