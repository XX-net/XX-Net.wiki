## 1. 下载
 登陆 https://xx-net.com 
 进入下载页面，根据操作系统选择下载  
<img width="292" alt="Screenshot 2022-12-22 at 10 37 25 pm" src="https://user-images.githubusercontent.com/10395528/209104762-bc1333d9-5d01-456b-9305-ea7b898f3b12.png">

## 2. 解压
  可以直接双击解压。
  解压后建议移动到Documents文档目录。  

## 3. 启动
  双击 start 启动  
<img width="379" alt="Screenshot 2022-12-22 at 10 40 18 pm" src="https://user-images.githubusercontent.com/10395528/209105308-3dcff2bc-55af-4cfb-a3d5-385790bfcdfe.png">

* 如果弹出管理员权限请求（用户账户控制），请允许。
<img width="261" alt="Screenshot 2022-12-22 at 10 41 39 pm" src="https://user-images.githubusercontent.com/10395528/209105589-33f85548-56af-4665-8bab-7fc8073c6bbd.png">

* 新版的Mac没有允许按钮, 这时请打开苹果系统的设置  
![mac_setting](https://github.com/user-attachments/assets/0d62bdda-ed82-4ca9-a435-14c7e2c903ca)

  在"隐私与安全性" 里, 打开允许 "AppStore和已知开发者"   
![mac_privacy](https://github.com/user-attachments/assets/b2914b63-cfa7-4603-a8b6-0ee9fb642915)

 再次双击 start 启动, 弹出窗口点"完成"  
![fb7da75df75a9d21912109b758e5f679](https://github.com/user-attachments/assets/c165f4ba-f171-4433-a0b2-a69ba5221af5)

然后在"隐私与安全性"里,找到被拒绝的 start, 点右边的按钮 "仍要打开" 
![open_anyway](https://github.com/user-attachments/assets/1ab0307d-0e8c-40ad-9467-951df7815d83)

再次双击 start 启动就可以了

## 4. 登陆  
 输入用户名、密码登陆  
![Screenshot](https://user-images.githubusercontent.com/19918787/209077773-60685fc0-8d8b-4f84-a086-f5c6c7a61418.png)


## 5. 切换代理
XX-Net运行后，会在上面的菜单栏出现一个图标。  
左键单击这个图标会弹出浏览器配置界面，右键单击则会弹出常用功能菜单。<br>
<img width="201" alt="Screenshot 2022-12-22 at 11 37 36 pm" src="https://user-images.githubusercontent.com/10395528/209116274-b26ae8d7-f34a-4fcf-b601-24f3a8efc25b.png">



* **Config**：打开WebUI网页配置界面<br>
* **Enable Global X-Tunnel** ： 使用X-tunnel 代理，需要注册登陆，获得流量，兼容性好，全加密通信，安全性高。<br>
* **Enable Global Smart-Router**： 自动判断墙内的网站直连，墙外的黑名单通过代理，其他自动尝试连接。在没有[[安装代理切换插件|安装和使用-SwitchyOmega]]时，通常推荐勾选这个选项。<br>
* **Disable Proxy**：取消一切全局代理设置。所有程序默认直接连接互联网。
* **Reset Each Modules**：遇到一些状态，重新启动各模块可以解决，比重启整个XX-Net方便。
* **Quit**：退出程序，关闭XX-Net。

## 6. 故障排除
 如果遇上无法启动的情况，可以通过下面的方法找出问题，并报告给开发者 xxne.dev@gmail.com  
 打开Terminal，切换到XX-Net目录，执行 `./start -f` 启动，查看异常日志。

#### 常见问题：

- M1/M2 启动失败：
```
Start version:5.1.0
Darwin using embedded python.
assertion failed [header->version <= kProjectSourceVersion]: runtime library is newer than runtime
(Library.cpp:99 init)
 ./start: line 55: 14691 Abort trap: 6           ${PYTHON} code/${VERSION}/launcher/start.py $@
```
或者：
```
./start: line 56: python3/bin/python3: Bad CPU type in executable
```
解决方法：命令行执行下面的命令，重新安装Rosetta 2：
```
/usr/sbin/softwareupdate --install-rosetta --agree-to-license
```
安装完后重新启动 XX-Net即可。  

## 7. 使用Chrome浏览器插件方便切换代理
  [[安装和使用-SwitchyOmega]]

## 8. 强制命令行工具使用代理：
https://medium.com/@xiaoqinglin2018/mac-osx-%E4%BD%BF%E7%94%A8proxychains-ng-91ba61472fdf