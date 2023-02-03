SwitchyOmega is a proxy switch plugin for Chrome browser.

The installation steps below will show you what to do if your network doesn't yet have the ability to access Chrome's Web App Store.

### download
* There will be a SwitchyOmega in the XX-Net directory, which contains the SwitchyOmega.crx file
* It can also be downloaded from the official website: [https://github.com/FelisCatus/SwitchyOmega/releases](https://yip.su/2OGky2)


### Install
1. Open Chrome;
2. Select More Tools -> Extensions (in older chrome, "Settings" option -> Extensions);
3. Drag the downloaded SwitchyOmega_Chromium.crx directly into the Chrome page;

![installation](https://user-images.githubusercontent.com/14904657/31257672-624ac3da-aa6c-11e7-8318-795ad1e01707.jpg)

### Developer mode installation
   If the above installation fails, you can follow the steps below:
1. Rename SwitchyOmega.crx to SwitchyOmega.zip
2. Unzip SwitchyOmega.zip
3. Rename the directory _metadata inside to metadata
4. Open Chrome, select More Tools -> Extensions
5. Click the developer mode in the upper right corner to switch to the open state
6. Click "Load unzipped extension" and select the directory you just unzipped
![import_chrome_extension](https://user-images.githubusercontent.com/10395528/205853582-701f9321-eae4-4a2e-998d-f99e4c01cd00.gif)

### configuration
>
1. After installing SwitchyOmega, click "**Import/Export**" in the pop-up window;

2. Select "Restore from backup file" and import the SwitchyOmega folder -> SwitchyOptions.bak (OmegaOptions.bak) in the XX-net directory;
<img width="893" alt="Screenshot 2023-01-14 at 10 55 33 pm" src="https://user-images.githubusercontent.com/10395528/212466496-e955832d-18d7-4808-a5a4-ba40c02217c6 .png">


### use

1. Find SwitchyOmega (an icon of a circle) in the toolbar of the Chrome browser;

2. Click the Smart-Rout automatic switching mode below, or X-Tunnel forced proxy, and you can use it (generally choose the automatic switching mode);
<img width="245" alt="Screen Shot 2022-10-18 at 11 59 12 am" src="https://user-images.githubusercontent.com/10395528/196299151-3cf7a159-acdb-4444-aaca- 520a0a4ce6f8.png">

Use options:
* Direct connection: No proxy is used.
* System Proxy: Use the proxy set by the operating system (deprecated)
* GAE-Proxy: Use the GAE proxy module, which is rarely used at present
* **Smart-Router**: Intelligent proxy, recommended, basically no intervention is required, websites outside the wall use proxy, and websites inside the wall can be directly connected quickly
* X-Tunnel: All websites have been proxied
* GAE-Proxy automatic switching: automatically switch to use GAE as a proxy according to the black and white list, which is rarely used
* X-Tunnel automatic switching: automatically switch to use X-Tunnel according to the black and white list


### Debugging

Q: SwitchyOmega shows that many resources are not loaded?

A: It may take a while. If there is no response after waiting for about 1 minute, it means that XX-net is not working normally.

Q: What is the difference between X-Tunnel and X-Tunnel automatic switching mode?

A: If it is set to X-Tunnel, it means a global proxy, and all data of the browser is transmitted through X-Tunnel; X-Tunnel automatic switching mode will only transmit domain names in the PAC blacklist through X-Tunnel, other traffic Automatically select direct connection

For more detailed operations on SwitchyOmega, you can refer to the official documentation:
https://github.com/FelisCatus/SwitchyOmega/wiki/GFWList