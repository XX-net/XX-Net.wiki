## 1. Download
  Log in to https://xx-net.com,
  Go to the download page and choose to download according to the operating system

<img width="292" alt="Screenshot 2022-12-22 at 10 37 25 pm" src="https://user-images.githubusercontent.com/10395528/209104762-bc1333d9-5d01-456b-9305-ea7b898f3b12.png">


## 2. Unzip
   You can double-click to unzip directly.
   It is recommended to move to the Documents directory after decompression.

## 3. Startup
   Double-click start to start

<img width="379" alt="Screenshot 2022-12-22 at 10 40 18 pm" src="https://user-images.githubusercontent.com/10395528/209105308-3dcff2bc-55af-4cfb-a3d5-385790bfcdfe.png">



* If a request for administrator privileges (User Account Control) pops up, please allow it.
<img width="261" alt="Screenshot 2022-12-22 at 10 41 39 pm" src="https://user-images.githubusercontent.com/10395528/209105589-33f85548-56af-4665-8bab-7fc8073c6bbd.png">

## 4. Login
  Enter username and password to log in
<img width="824" alt="Screenshot 2023-02-28 at 12 04 35 pm" src="https://user-images.githubusercontent.com/10395528/221709362-1cb27b5b-56d2-44f1-812b-7a4f62cf8fee.png">




## 5. Switch proxy
After XX-Net is running, an icon will appear in the lower right corner.
Left-clicking this icon will pop up the browser configuration interface, and right-clicking will pop up the common function menu. <br>
<img width="201" alt="Screenshot 2022-12-22 at 11 37 36 pm" src="https://user-images.githubusercontent.com/10395528/209116274-b26ae8d7-f34a-4fcf-b601-24f3a8efc25b.png">





* **Config**: Open the WebUI configuration interface<br>
* **Enable Global X-Tunnel**: To use X-tunnel proxy, you need to register and log in to obtain traffic, good compatibility, fully encrypted communication, and high security. <br>
* **Enable Global Smart-Router**: Automatically determine the direct connection of the website inside the wall, the blacklist outside the wall through the proxy, and automatically try to connect to others. It is usually recommended to check this option when [[Install Proxy Switching Plugin|Install and use -SwitchyOmega]]]. <br>
* **Disable Proxy**: Cancel all global proxy settings. All programs connect directly to the Internet by default.
* **Reset Each Modules**: When encountering some statuses, restarting each module can solve the problem, which is more convenient than restarting the entire XX-Net.
* **Quit**: Exit the program and close XX-Net.

## 6. Troubleshooting


If Mac block you from running the start like this:   
![image](https://user-images.githubusercontent.com/10395528/230346735-7e49a064-7a87-46ef-b4f7-7073f5a38abe.png)

You can open System Preferences, Go to Security & Privacy. Click the Open Anyway button in the General pane to confirm your intent to open the app.   
<img width="606" alt="Screenshot 2023-04-06 at 10 12 59 PM" src="https://user-images.githubusercontent.com/10395528/230347572-299f08a0-e584-479f-8511-7fe2557fff26.png">


  If you encounter a situation that cannot be started, you can find out the problem through the following methods and report it to the developer xxne.dev@gmail.com:  
  Open Terminal, switch to the XX-Net directory, execute `./start -f` to start, and check the exception log

## 7. Use the Chrome browser extension to switch the proxy
  Optional you can use Chrome and install SwitchyOmega to switch proxy easily.
   [[Install and use - SwitchyOmega]]