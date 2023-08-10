

2. 安装必要的插件
### 具体步骤：
1. 下载 XX-Net general 版本，通过scp上传到OpenWrt

2. 登陆 OpenWrt，解压 XX-Net
  cd XX-Net
  ./start

4. 在「系统-启动项-本地启动脚本」的「exit 0」前面添加如下命令：

```
nohup /XX-Net/start >/dev/null 2>&1 &
```
然后 opkg install coreutils-nohup，以后 XX-net 就会跟随 OpenWrt/LEDE 一同启动。

5. 修改 /XX-Net/data/launcher/config.yaml：

```
modules:{
launcher:{ allow_remote_connect:1 }
```

6. 重启。


7. 在浏览器中打开：

```
http://[路由器 IP]:8085
```

8. 如果 XX-Net 未运行，可以通过 SSH 运行，输入命令：

```
/XX-Net/start
```

### 远程下载、导入证书
证书可以通过如下地址下载：

```
http://[路由器 IP]:8085/module/gae_proxy/control/download_cert
```

安装请见[这里](https://github.com/XX-net/XX-Net/wiki/GoAgent-Import-CA)。
