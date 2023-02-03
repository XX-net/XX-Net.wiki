## Login to Google account
https://www.google.com/ncr

If you do not have an account, you need to register. If the registration fails, you may need to change the registration environment (using a different proxy/VPN, different terminal/browser)

## Create AppID
1. Open https://console.cloud.google.com/start, click `Select Project`, then click `Create Project`
![Create_My_Project_1](https://cloud.githubusercontent.com/assets/19320102/26750556/af503ee2-4858-11e7-811b-30367691d912.png)
![Create_My_Project_2](https://cloud.githubusercontent.com/assets/19320102/26750550/6abaaed4-4858-11e7-8386-e07f0391325f.png)
2. After entering the project name, it will automatically match the available IDs for you, then left-click `Create` (please read the [Description](#Description) at the bottom of this tutorial carefully) (Note: Do not use names with personal information)
![](https://user-images.githubusercontent.com/31188782/31053682-abce8a2c-a6d5-11e7-919c-c6f57fa9d06e.JPG)


![](https://user-images.githubusercontent.com/55967504/77245837-a0df4800-6c5c-11ea-9ba9-1ee494ee6b92.png)

Just click Cancel/Cancel, or use a domestic bank card/credit card, as long as the card with the VISA/Master logo is registered.
From April 30, 2020, all appids need to be bound with a card, otherwise the service will be suspended.

## Set the App Engine for the AppID
**Note**: If the graphical interface still cannot be displayed correctly, you can try to use Cloud Shell to complete the settings, refer to [Old Wiki](https://github.com/XX-net/XX-Net/wiki/how-to -create-my-appids/b7e7d1ea13f5d8c578fbe7b1a16240bc4494eb45).
1. Visit APP Engine Information Center, https://console.cloud.google.com/appengine/start?project=your project id

     ![](https://user-images.githubusercontent.com/31188782/31053684-abff5224-a6d5-11e7-9fa2-8ec6f785e6eb.JPG)

2. Choose a language - Python

     ![](https://user-images.githubusercontent.com/31188782/31053685-ac0ee2fc-a6d5-11e7-9fe1-512ce35ae0ed.JPG)

3. Select the region, the default is us-central (you can click the Japanese server in some regions, if you can’t see the map, please choose the global agent or change the ladder)

     ![](https://user-images.githubusercontent.com/31188782/31053686-ac15ad6c-a6d5-11e7-868b-b04f76fabf76.JPG)

4. Wait for the initialization configuration to be completed in the background, and then [open XX-Net](http://127.0.0.1:8085/?module=gae_proxy&menu=deploy) to start the [deployment server operation](https://github.com/XX -net/XX-Net/wiki/how-to-create-my-appids#%E9%83%A8%E7%BD%B2%E6%9C%8D%E5%8A%A1%E7%AB%AF)
     ![](https://user-images.githubusercontent.com/31188782/31053687-ac1721d8-a6d5-11e7-9d44-74c9797d6ae7.JPG)
![https://raw.githubusercontent.com/Alvin9999/PAC/master/appid6.png](https://user-images.githubusercontent.com/31188782/31576639-79cd52a4-b131-11e7-94c3-b2620103c79b.png )
## Deploy the server
### XX-net update does not need to redeploy the server, unless the XX-Net upgrade instructions mention "upgrade server function code"
Currently GAE requires gcloud to be deployed, please refer to [[How to deploy GAE-APPID]]


## Configure AppID
1. After the deployment is complete, switch to `Configuration`, enter the deployed AppID, and then left-click `Save`
![5-Config.png](https://cloud.githubusercontent.com/assets/5118705/19356467/884aaba8-91a0-11e6-9f45-4d4648510d64.png)
1. Switch to `Status` to confirm the status
[](https://cloud.githubusercontent.com/assets/5118705/19358167/87d799a4-91a7-11e6-8e1c-ee29c53ae18e.png)
![6-status.jpg](https://user-images.githubusercontent.com/31188782/30781783-f4d55a6c-a157-11e7-911a-617353c002fd.jpg)

## How to judge the success of appid deployment:
Assuming your appid is myid

Use a browser to access myid.appspot.com through the GAE_Proxy proxy, if it appears
```
The GoAgent server has been upgraded to version 3.3.1 on xxxxxxx, please update your client.
```
Such a word means that the deployment is successful, otherwise it needs to be redeployed.

# illustrate #
1. Each AppID has 1G traffic per day, and generally each Google account has a maximum of 12 AppIDs
1. AppID is deployed once and can be used on multiple terminals. You can also share the appid with friends who cannot register for gmail.
1. The number of AppIDs only affects traffic, not speed
1. Do not include personal information in the AppID name, because the target website can see your AppID when using GAE proxy
1. The AppID can be deleted. After confirming the deletion, you need to stop accessing and using the AppID. After a period of time (usually a week), the AppID will be actually deleted and the amount it occupies will be vacated.