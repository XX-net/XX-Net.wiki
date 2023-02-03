"Certificate errors" here generally refer to various errors related to ca.crt certificates.

# Typical errors
## The browser reports an error when opening the https:// link
The browser blocks access to the URL, displaying a warning text. To the effect that the identity of the website owner cannot be verified, server certificates cannot be trusted, security credentials are not reliable, etc.
The title of the error message is similar to:<br>
"Your link is not private"<br>
"The site's security certificate is not trusted"<br>
"This link is not trusted"<br>
"There is a problem with this website's security certificate"<br>
...<br>
Graphic:<br>
![There is a problem with the security certificate of this website](https://cloud.githubusercontent.com/assets/6830787/9698574/8a0e1be0-53ef-11e5-86f1-fe4304bc3f7d.gif)<br>
![This link is not trusted](https://cloud.githubusercontent.com/assets/6830787/9698573/8a0d65ba-53ef-11e5-8c89-2f8c888ab2ea.png)<br>
![The site's security certificate is not trusted](https://cloud.githubusercontent.com/assets/6830787/9698576/8a372b20-53ef-11e5-87b3-259ee05a3229.png)<br>
![Your link is not a private link](https://cloud.githubusercontent.com/assets/6830787/9698575/8a1c69d4-53ef-11e5-9489-25cdaecd9fee.jpg)<br>

# General solution
1. Open the XX-Net/data/gae_proxy directory and find the ca.crt file. If you don't need to change the certificate, keep this file and delete the certs folder.
2. If you need to regenerate the certificate or replace the certificate, please delete the ca.crt file and the certs folder, and run XX-Net with administrator authority/root authority.
3. If the certificate problem still exists at this time, please refer to [[Import Certificate Tutorial|GoAgent Import CAEn]] to import manually. Restart your browser or operating system if necessary.
4. If none of the above works, try to manually delete the old certificates saved in the system.

For example: enter the settings page in chrome, at the bottom of the page -> "Show advanced settings..." -> "HTTPS/SSL" -> "Manage certificates"

![settings_page](https://cloud.githubusercontent.com/assets/14904657/14875824/44802a9e-0d41-11e6-9a73-3daa1700e810.PNG)

Select "Trusted Root Certification Authorities" -> Delete -> Reimport

![delete_cert](https://cloud.githubusercontent.com/assets/14904657/14875955/b68d0426-0d42-11e6-9185-9aed287fe27a.PNG)

## Detailed process (take chrome as an example)

First delete the goagent certificate, then delete Switchomega, then exit xxnet, export the available ip, delete the xxnet folder, restart the computer

Unzip xxnet Run the .bat file as an administrator to import the certificate Start chrome Import ip Install Switchomega

# Reference reading
[[Import Certificate Tutorial|GoAgent Import CA]]<br>