## 1. Download
  Log in to https://xx-net.com  
  Go to the download page and choose to download according to the operating system  
![download_windows](https://user-images.githubusercontent.com/19918787/209074849-3b9b340d-6d16-451e-a567-9100a5e57c67.png)  

## 2. Unzip  
  
![Unzip 1](https://user-images.githubusercontent.com/19918787/216794121-3aa44d77-bebc-4c97-8bd6-656f83c9ee9d.png)  
![Unzip 2](https://user-images.githubusercontent.com/19918787/216793899-6fc5fe79-2779-41bf-9048-5029bc2613fd.png)  
![Unzip 3](https://user-images.githubusercontent.com/19918787/216793900-736ab7ee-88d5-44ac-9a98-e8f27a2d9eda.png)  
![Unzip 4](https://user-images.githubusercontent.com/19918787/217100015-dfa3c22f-85a4-46a6-8922-69cd9978fd69.png)  
![Unzip 5](https://user-images.githubusercontent.com/19918787/217100598-2a221212-b7b9-4c49-a3d9-558b839209ef.png)  


## 3. Startup  
![3  Startup](https://user-images.githubusercontent.com/19918787/216792014-dbba5057-0618-46f0-b864-bf228fb96332.png)  

   Double-click start.vbs to start  



* If a request for administrator privileges (User Account Control) pops up, please allow it.  


* A firewall warning may pop up when running for the first time, please allow access.  


## 4. Login  
  Enter username and password to log in  
<img width="824" alt="Screenshot 2023-02-28 at 12 04 35 pm" src="https://user-images.githubusercontent.com/10395528/221709362-1cb27b5b-56d2-44f1-812b-7a4f62cf8fee.png">



## 5. Switch proxy  

After XX-Net is running, an icon will appear in the lower right corner.    
Left-clicking this icon will pop up the browser configuration interface, and right-clicking will pop up the common function menu.    
![Set Global PAC Proxy](https://user-images.githubusercontent.com/19918787/216794489-6276bf34-0423-4d39-ba98-bd1573a54ab9.png)  

* **Settings**: Open [[WebUI configuration interface | configuration page introduction]]  
* **Global** proxy through GAE_proxy**: After clicking, set the system global proxy to URL 127.0.0.1 port 8087, and all supported programs access the Internet through XX-Net by default, via the GAE server proxy. The domestic website speed is relatively slow. You may not be able to access the Internet normally after closing XX-Net.   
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
![Command Prompt](https://user-images.githubusercontent.com/19918787/216794754-eccf4a85-887e-48b9-84a1-d148c443f870.png)




  Enter cd `XX-Net directory`, switch directory
  Enter `start.bat` to start XX-Net
![CMD](https://user-images.githubusercontent.com/19918787/216794763-14e65621-9586-436d-ba67-3ab8c44f217e.png)


  Observe the log to see if there is any abnormality or red warning information.
![cmd 1](https://user-images.githubusercontent.com/19918787/216794767-c4613cbd-a69d-4c5b-a486-edd5de4b3fea.png)


## Win7 can not start the solution:
+ Install windows6.1-kb2533623-x64 patch, or install UpdatePack7R2

## 7. Use the Chrome browser extension to switch the proxy
   [[Install and use - SwitchyOmega]]