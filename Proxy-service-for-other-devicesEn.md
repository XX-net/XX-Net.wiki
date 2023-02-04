**Allow remote connection to the web console:**
Visit http://127.0.0.1:8085/?module=launcher&menu=config
Turn on "Allow Remote Access".

Or add parameters when starting from the command line:
```
./start -allow_remote
```

   Fill in any proxy address in the WLAN or browser/APP configuration of other devices
> The following PC-IP refers to the LAN IP of the computer where XX-Net is installed, check it in the local connection-detailed information, it is recommended to [set as a static address](https://technet.microsoft.com/zh-cn/library/cc732127(v=ws.11).aspx), generally in the form of 192.168.1.123)

|Module| Proxy Protocol | Proxy Port |
|-------|----------|----------|
|GAEPROXY|HTTP|8087|
|X-TUNNEL| HTTP/SOCKS5 | 1080|
|Smart Router|HTTP/SOCKS5|8086|

### To use GAEPROXY, you need to import the certificate first
     http://PC-IP:8085/module/gae_proxy/control/download_cert

* https://github.com/XX-net/XX-Net/wiki/GoAgent-Import-CAEn
* [IPAD/IPHONE manual import certificate](https://github.com/XX-net/XX-Net/wiki/GoAgent-Import-CA#ipadiphone%E6%89%8B%E5%8A%A8%E5%AF%BC%E5%85%A5%E8%AF%81%E4%B9%A6)