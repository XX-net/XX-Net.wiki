## 1. 下载
 登陆 https://xx-net.com 
 进入下载页面，根据操作系统选择下载  
![download_windows](https://user-images.githubusercontent.com/19918787/209074849-3b9b340d-6d16-451e-a567-9100a5e57c67.png)

## 2. 解压
  解压到你放软件的目录

## 3. 启动
  双击 start.vbs 启动  
![WINFILE](https://user-images.githubusercontent.com/19918787/209076967-aeb6892e-501d-4ed3-8617-0d0f2460d6ac.png)

* 如果弹出管理员权限请求（用户账户控制），请允许。

![管理员权限请求](https://cloud.githubusercontent.com/assets/6830787/10132435/079df852-6609-11e5-824d-06c8c4bb929b.PNG)

* 首次运行可能会弹出防火墙警告，请允许访问。

![防火墙警告](https://cloud.githubusercontent.com/assets/6830787/10131885/feb9afa4-6605-11e5-82c5-b2f15eb2ebd2.PNG)
## 4. 登陆  
 输入用户名、密码登陆  
![Screenshot](https://user-images.githubusercontent.com/19918787/209077773-60685fc0-8d8b-4f84-a086-f5c6c7a61418.png)


## 5. 切换代理
XX-Net运行后，会在右下角出现一个图标。  
左键单击这个图标会弹出浏览器配置界面，右键单击则会弹出常用功能菜单。<br>
![托盘右键菜单](https://user-images.githubusercontent.com/10395528/40096200-6aae0fec-5902-11e8-8284-4912989f4cd2.png)<br>
* **设置**：打开[[Smart-Router-模块]]<br>
* **全局通过GAE_proxy代理**：单击后设置系统全局代理为 网址127.0.0.1 端口8087，所有支持的程序都默认通过XX-Net上网，经由GAE服务器代理。上国内的网站速度较慢。关闭XX-Net后可能无法正常上网。<br>
* **全局通过X-Tunnel代理** ： 使用X-tunnel 代理，需要注册登陆，获得流量，兼容性好，全加密通信，安全性高。<br>
* **全局通过智能路由代理**： 自动判断墙内的网站直连，墙外的黑名单通过代理，其他自动尝试连接。在没有[[安装代理切换插件|安装和使用-SwitchyOmega]]时，通常推荐勾选这个选项。<br>
* **全局PAC智能代理**：单击后设定系统全局代理为 代理自动切换脚本[[http://127.0.0.1:8086/proxy.pac]]。设置后，所有支持的程序都默认通过XX-Net上网，由XX-Net的脚本自动判断，国内网站直接连接，被屏蔽的网站走代理。判断基于黑白名单，大部分情况可用，没有智能路由适应性强。<br>
* **取消全局代理**：取消一切全局代理设置。所有程序默认直接连接互联网。
* **重启各模块**：遇到一些状态，重新启动各模块可以解决，比重启整个XX-Net方便。
* **Quit**：退出程序，关闭XX-Net。

## 6. 故障排除
 如果遇上无法启动的情况，可以通过下面的方法找出问题，并报告给开发者 xxne.dev@gmail.com  
 按“开始”按钮，输入cmd,回车打开命令行窗口  
![cmd1](https://user-images.githubusercontent.com/19918787/209080818-034c5e88-ed3a-4dd0-99d3-048f649a1044.png)

 输入 cd `XX-Net所在目录`，切换目录  
 输入 `start.bat` 启动XX-Net  
![cmd2](https://user-images.githubusercontent.com/19918787/209080833-d0a4f438-aca6-43d0-a0a7-d5db68eb5109.png)

 观察日志，看有没有异常或红色的告警信息。  
![cmd3](https://user-images.githubusercontent.com/19918787/209083043-c532e76a-e5a1-4afd-b099-246c2cb7ceb1.png)

## Win7无法启动的解决办法：
+ 安装[[windows6.1-kb2533623-x64|https://support.microsoft.com/en-us/topic/microsoft-security-advisory-insecure-library-loading-could-allow-remote-code-execution-486ea436-2d47-27e5-6cb9-26ab7230c704]]补丁，或者安装UpdatePack7R2
+ 遇到 “丢失 api-ms-win-core-path-l1-1-0.dll" 错误，请另外下载Win7版本，Win10 版本无法在win7下运行。

## 7. 使用Chrome浏览器插件切换代理
  [[安装和使用-SwitchyOmega]]

## 8. Firefox 代理设置：
  [[Firefox 手动设置代理]]

## 9. 强制命令行工具使用代理：  
  除了常用的浏览器之外，很多应用程序联网是不支持系统的代理设置，甚至应用内部也无法设置代理。  
  如果需要强制某个应用程序使用代理，可以使用这个工具： [proxychains-windows](https://github.com/shunf4/proxychains-windows/blob/master/README_zh-Hans.md)  
  