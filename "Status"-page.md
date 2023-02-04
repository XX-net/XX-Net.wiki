### described as follows:

![](https://cloud.githubusercontent.com/assets/17795455/13872209/b112be30-ed23-11e5-9d27-a5369c489daf.JPG)

* In this example, **"The connection has not been established"** is the running status of XX-net, such as **"XX-Net version (version number), everything is normal, you can access the real Internet"**, namely URLs blocked by GFW can be accessed.

* **Local Network Status**<br>
———Local LAN connection status, OK means there is no problem with the connection

* **Number of IPs**<br>
————The total number of available IPs scanned by XX, the highest value is 3000

* **IP Delay**<br>
———IP delay time, unit ms

* **Connection Pool**<br>
———When the numbers are all zero, you cannot bypass the wall. For details, see ["Connection Pool Help"](GoAgent Connection status)

* **Browser proxy settings**<br>
————Whether the browser listens to the GAE proxy port, the default port is 127.0.0.1:8087, the value is "OK" if it is detected, otherwise it is "Fail"

* **CA Certificate Status**<br>
————Check whether the GAE certificate is installed in the browser, the detected value is "OK", otherwise it is "Fail", if Fail, you can manually [download and install](http://127.0.0.1:8085/module/gae_proxy/control/download_cert) or re-run start.bat under XX-net

* **Number of scan IP threads**<br>
————XX background scanning threads, the default is 50 threads, you can [set](http://127.0.0.1:8085/?module=gae_proxy&menu=advanced#scan_ip) according to the specific situation 

* **Block Status**<br>
————The status of the connection with the GAE server. When the value is OK, you can access the Internet. You need to wait for the Block countdown. For details, see [Help](GoAgent-BlockedEn)

![](https://cloud.githubusercontent.com/assets/17795455/13872210/b14b4142-ed23-11e5-8a53-c147dd834883.jpg)

* **Listening Proxy**<br>
———— This machine listens to the proxy port, the default port is 127.0.0.1:8087, which can be modified to 0.0.0.0:8087, and it is used as a proxy for other devices to bypass the wall. For the configuration method, see [Providing proxy services for other devices] (for other devices) The device provides proxy service)

* **PAC automatic proxy address**<br>
————The location of the proxy auto-configuration list

* **IPv6**<br>
———Disabled by default, used in special cases such as education network. On the [Configuration](http://127.0.0.1:8085/?module=gae_proxy&menu=config) page, set the switch in "Advanced Options"

* **Current Work AppID**<br>
———— APPID in use, it is best to use your own application to watch unlimited traffic on youtube, and relatively guarantee privacy, public APPID can only browse the web.

     Own and use your own AppID steps: 1. [Registration] (how-to-create-my-appids) 2. [Deployment] ("Deployment Server" page) 3. [Configuration] ("Goagent Configuration" page)

* **XX-Net Version**<br>
———XX version number

* **Python Version**<br>
———Python version number

* **System Platform**<br>
----System platform

![](https://cloud.githubusercontent.com/assets/17795455/13872212/b18c770c-ed23-11e5-8605-a21dd6224180.jpg)

* **OS System**<br>
———OS type

* **OS Version**<br>
———OS version

* **OS Release**<br>
———OS release version

* **OS Detail**<br>
———— Operating System Detailed Description

* **Language**<br>
———OS language

* **Architecture**<br>
----system structure

* **Browser**<br>
———Browser version

* **Diagnostic Information**<br>
————Main information, if you encounter problems, you can copy and paste them to [github](https://github.com/XX-net/XX-Net/issues) or [google](https://groups.google.com/forum/#!forum/xx-net) discussion group, let everyone help solve

* **Show details**<br>
————Show detailed information **(On)**
**(show)** all status information above<br>
————Show detailed information **(Off)**
**(do not display)** all status information above