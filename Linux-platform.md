## 1. Download
  Log in to https://xx-net.com
  Go to the download page and choose to download the Linux version

![Screenshot(1)](https://user-images.githubusercontent.com/19918787/209234133-e37710f2-4cd2-4776-ad93-a251e14b6ee2.png)


## 2. Unzip
   Command Line:  
`unzip XX-Net-linux-5.0.3.zip`

## 3. Startup
`cd XX-Net`  
`./start`


## 4. Login
  Enter username and password to log in
<img width="824" alt="Screenshot 2023-02-28 at 12 04 35 pm" src="https://user-images.githubusercontent.com/10395528/221709362-1cb27b5b-56d2-44f1-812b-7a4f62cf8fee.png">

## 5. Firefox settings proxy plugin
   [[Firefox Settings Proxy Plugin]]

## 6. Use the Chrome browser extension to switch the proxy
   [[Install and use - SwitchyOmega]]

## 7. Other proxy tools
- tsocks
   Advantages: support ipv6
   Disadvantages: Do not proxy domain name resolution requests
- proxy chains
   Advantages: can proxy domain name resolution
   Disadvantages: does not support ipv6

Under normal circumstances, it is enough to use proxychains, and then use tsocks when ipv6 is required

## 8. [[How to start XX-Net as a background service under Linux]]