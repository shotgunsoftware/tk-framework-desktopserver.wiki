# Adding a Windows Certificate

1. From the windows *Certificates* window, click on the **Trusted Root Certification Authorities** tab
<center>
<img src='images/win_certificates_tab.png' class='drop-shadow'>
</center>
1. Click the **Import** button.
1. In the first page of the *Certificate Import Wizard*, click **Next**.
<center>
<img src='images/win_certificates_wiz_1.png' class='drop-shadow'>
</center>
1. Browse to the certificate file (the *server.crt* file generated in [[Generating a Certificate]]).
<center>
<img src='images/win_certificates_wiz_2.png' class='drop-shadow'>
</center>
1. Make sure that the **Place all Certificates in the follow store** radio button is selected and the *Certificate Store:*
value is **Trusted Root Certification Authorities**.
<center>
<img src='images/win_certificates_wiz_3.png' class='drop-shadow'>
</center>
1.Click the **Finish** button.
<center>
<img src='images/win_certificates_wiz_4.png' class='drop-shadow'>
</center>
1. Click the **Yes** button on the *Security Warning* window that will open.
<center>
<img src='images/win_certificates_confirm_prompt.png' class='drop-shadow'>
</center>
1. Click **Ok** on the confirmation prompt.
<center>
<img src='images/win_certificates_confirm_success.png' class='drop-shadow'>
</center>
1. Click the **Close** button of the *Certificates* window.
<center>
<img src='images/win_certificates_close.png' class='drop-shadow'>
</center>
