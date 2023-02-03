This page will demonstrate in detail how to set up a Firefox+XXnet Internet access channel on a brand new Windows7 computer. (Chinese-English bilingual)


# [Download and install Firefox browser](https://support.mozilla.org/zh-CN/products/firefox/install-and-update-firefox)

## download
   Open the Firefox official website to download the browser: [[https://www.mozilla.org/zh-CN/firefox/new/]].

   Find all supported languages and operating systems on the "[All Systems and Languages](https://www.mozilla.org/en-US/firefox/all/)" page.

## Install

* The full installation package is downloaded from the "[All systems and languages](https://www.mozilla.org/zh-CN/firefox/all/)" page. A warning may pop up when running the installation package, just click "Run".

![WARNING](https://cloud.githubusercontent.com/assets/6830787/10131402/a4363082-6602-11e5-84a1-81b8de5f50f5.PNG)

* If you don't want to install "Silent Update Service", please select "Custom Installation", otherwise you can go to the next step.

![Custom installation](https://cloud.githubusercontent.com/assets/6830787/10131437/d57f59d4-6602-11e5-8e79-00c5fc3bf51b.PNG)

* After the installation is complete, the program will ask you if you want to import data from other browsers. You can decide whether to import or not.

![Import data](https://cloud.githubusercontent.com/assets/6830787/10131375/7330f5a8-6602-11e5-831d-e7c92213f80a.PNG)

# Get and run XX-Net
* Open [[https://github.com/XX-net/XX-Net#download link]], pay attention to see if there is a green certificate verification successful display before the URL.
![Download link](https://cloud.githubusercontent.com/assets/6830787/10131883/fe7b78ba-6605-11e5-9bff-75dd7e24a42b.PNG)
* Choose to download the stable version and unzip it after downloading. Run the start.bat in the folder to generate a desktop shortcut (later started through the shortcut)
[](https://cloud.githubusercontent.com/assets/6830787/10131884/fea44a56-6605-11e5-95e0-9c8b301f45bf.PNG)
* If a request for administrator privileges (User Account Control) pops up, please allow it.

![Administrator permission request](https://cloud.githubusercontent.com/assets/6830787/10132435/079df852-6609-11e5-824d-06c8c4bb929b.PNG)

* A firewall warning may pop up when running for the first time, please allow access.

![Firewall warning](https://cloud.githubusercontent.com/assets/6830787/10131885/feb9afa4-6605-11e5-82c5-b2f15eb2ebd2.PNG)

# set proxy
## Option 1: Simple way
* After starting XX-Net, [[tray icon|tray right-click menu]] will appear in the lower right corner. Right-click the tray icon and click "Global PAC Smart Agent".
![Tray right-click menu](https://cloud.githubusercontent.com/assets/6830787/10132436/07a149f8-6609-11e5-8e1b-1dbe9336b226.PNG)
* Firefox menu - Options - Advanced - Network - Settings, check the automatic proxy settings, enter: http://127.0.0.1:8086/proxy.pac, complete.
* Of course, the last step is to manually import the certificate, and then you can enjoy the Internet.


## Solution 2: Install and use proxy switching plugin
Addons available for firefox57+:
* https://addons.mozilla.org/zh-CN/firefox/addon/simpleproxy/
* https://addons.mozilla.org/zh-CN/firefox/addon/switchyomega/
* https://addons.mozilla.org/zh-CN/firefox/addon/foxyproxy-basic/
  
* 56 and long-term support version, can install pan proxy plugin
   - https://addons.mozilla.org/en-US/firefox/addon/pan/?src=search
![Install pan](https://raw.githubusercontent.com/yeahwu/wu/master/pan1.png)
* Add filter rules, right click on the pan plugin, and then click "Filter Rules Preferences"
![Filter rules](https://raw.githubusercontent.com/yeahwu/wu/master/pan2.jpg)
* To add a filter rule subscription group, first click "Add filter rule subscription group", and then click "Add" to complete. Be sure to add a subscription to the "GFWList Main" rule group.
![Add filter rule subscription group](https://raw.githubusercontent.com/yeahwu/recycle-bin/master/pan4.jpg)
* Select the default agent, right-click the pan, select the default agent, and then click the goagent agent.
![Default Proxy](https://raw.githubusercontent.com/yeahwu/wu/master/pan5.jpg)
* After this step, the browser plug-in settings are complete. Remember to click on the pan plug-in. The default blue icon means "automatic proxy", green - "global proxy", gray - "disable proxy". The following is the xx-net side, please click "Cancel Global Proxy"
![Cancel global proxy](https://raw.githubusercontent.com/yeahwu/wu/master/pan8.jpg)
* The pan plug-in agent is set up here, and finally manually import the certificate, and you can enjoy the network.

## Manually set the system proxy
When using the tray menu to set the proxy fails, you can manually set the system proxy. For details, please see: [[Set proxy]]

# Manually import the certificate
1. Click the menu button in the upper right corner and select "Preferences" of the browser
![Firefox menu](https://cloud.githubusercontent.com/assets/6830787/10130653/d84bdc38-65fc-11e5-8748-9ac1847fed21.PNG)
2. Select "Certificate" in "Advanced", select "View Certificate", select "Certificate Authority" in the certificate manager, and click "Import".
![Firefox import certificate](https://cloud.githubusercontent.com/assets/6830787/10130719/518f32a2-65fd-11e5-987e-52c834581a77.PNG)
3. In the XX-Net folder, find the "CA.crt" certificate in the data\gae_proxy directory and import it.
![Firefox Import Certificate 2](https://cloud.githubusercontent.com/assets/6830787/10130747/8c5d95ea-65fd-11e5-905e-ab329dc4201e.PNG)
4. In the pop-up "Download Certificate" window, select "Trust websites identified by this CA" and confirm.
!["Download Certificate" window](https://cloud.githubusercontent.com/assets/6830787/10130813/02a7f06a-65fe-11e5-907b-e4b8b998e947.PNG)
5. Try to access [[https://www.google.com/]] or [[https://www.facebook.com/]] to check whether the certificate is imported successfully.
![Check whether the certificate is imported successfully](https://cloud.githubusercontent.com/assets/6830787/10130827/1aeb0b9e-65fe-11e5-9815-5f95a3a44be5.PNG)

### Note (Every time you update xx-net, keep the data folder, no need to re-import the certificate)