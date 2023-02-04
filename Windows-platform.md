## 1. Download
  Log in to https://xx-net.com
  Go to the download page and choose to download according to the operating system
![download_windows](https://user-images.githubusercontent.com/19918787/209074849-3b9b340d-6d16-451e-a567-9100a5e57c67.png)

## 2. Unzip
  
![Unzip 1](https://user-images.githubusercontent.com/19918787/216793898-9d3825a6-f664-468c-87f3-75ecc446ca7d.png)
![Unzip 2](https://user-images.githubusercontent.com/19918787/216793899-6fc5fe79-2779-41bf-9048-5029bc2613fd.png)
![Unzip 3](https://user-images.githubusercontent.com/19918787/216793900-736ab7ee-88d5-44ac-9a98-e8f27a2d9eda.png)
![Unzip 4](https://user-images.githubusercontent.com/19918787/216793902-d2a36668-e9ca-41a9-8e85-b92d44a6a71a.png)
![Unzip 5](https://user-images.githubusercontent.com/19918787/216793906-d8b1dc1d-86b9-4b17-bc16-90faa4baeb96.png)













## 3. Startup
![3  Startup](https://user-images.githubusercontent.com/19918787/216792014-dbba5057-0618-46f0-b864-bf228fb96332.png)

   Double-click start.vbs to start



* If a request for administrator privileges (User Account Control) pops up, please allow it.

![Administrator permission request](https://cloud.githubusercontent.com/assets/6830787/10132435/079df852-6609-11e5-824d-06c8c4bb929b.PNG)

* A firewall warning may pop up when running for the first time, please allow access.

![Firewall warning](https://cloud.githubusercontent.com/assets/6830787/10131885/feb9afa4-6605-11e5-82c5-b2f15eb2ebd2.PNG)
## 4. Login
  Enter username and password to log in
![Screenshot](https://user-images.githubusercontent.com/19918787/209077773-60685fc0-8d8b-4f84-a086-f5c6c7a61418.png)


## 5. Switch proxy
After XX-Net is running, an icon will appear in the lower right corner.
Left-clicking this icon will pop up the browser configuration interface, and right-clicking will pop up the common function menu. <br>
![Tray right-click menu](https://user-images.githubusercontent.com/10395528/40096200-6aae0fec-5902-11e8-8284-4912989f4cd2.png)<br>
* **Settings**: Open [[WebUI configuration interface | configuration page introduction]]<br>
* **Global proxy through GAE_proxy**: After clicking, set the system global proxy to URL 127.0.0.1 port 8087, and all supported programs access the Internet through XX-Net by default, via the GAE server proxy. The domestic website speed is relatively slow. You may not be able to access the Internet normally after closing XX-Net. <br>
* **Globally through X-Tunnel proxy**: To use X-tunnel proxy, you need to register and log in to obtain traffic, good compatibility, fully encrypted communication, and high security. <br>
* **Globally through intelligent routing proxy**: Automatically determine the direct connection of the website inside the wall, the blacklist outside the wall through the proxy, and automatically try to connect to others. It is usually recommended to check this option when 
[[Install Proxy Switching Plugin|Install-and-use--SwitchyOmega]]. <br>
* **Global PAC Smart Proxy**: After clicking, set the system global proxy as the proxy automatic switching script [[http://127.0.0.1:8086/proxy.pac]]. After setting, all supported programs will access the Internet through XX-Net by default, and the script of XX-Net will automatically judge, domestic websites will be directly connected, and blocked websites will go through a proxy. The judgment is based on the black and white lists, which are available in most cases and are not as adaptable as intelligent routing. <br>
* **Cancel Global Proxy**: Cancel all global proxy settings. All programs connect directly to the Internet by default.
* **Restart each module**: In case of some status, restarting each module can solve it, which is more convenient than restarting the entire XX-Net.
* **Quit**: Exit the program and close XX-Net.

## 6. Troubleshooting
  If you encounter a situation that cannot be started, you can find out the problem through the following methods and report it to the developer xxne.dev@gmail.com
  Press the "Start" button, enter cmd, and press Enter to open the command line window
![cmd1](https://user-images.githubusercontent.com/19918787/209080818-034c5e88-ed3a-4dd0-99d3-048f649a1044.png)

  Enter cd `XX-Net directory`, switch directory
  Enter `start.bat` to start XX-Net
![cmd2](https://user-images.githubusercontent.com/19918787/209080833-d0a4f438-aca6-43d0-a0a7-d5db68eb5109.png)

  Observe the log to see if there is any abnormality or red warning information.
![cmd3](https://user-images.githubusercontent.com/19918787/209083043-c532e76a-e5a1-4afd-b099-246c2cb7ceb1.png)

## Win7 can not start the solution:
+ Install windows6.1-kb2533623-x64 patch, or install UpdatePack7R2

## 7. Use the Chrome browser extension to switch the proxy
   [[Install and use - SwitchyOmega]]