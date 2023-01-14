SwitchyOmega 是Chrome浏览器的代理切换插件。  

下面的安装步骤将告诉你，在你的网络还没有能力访问Chrome的网上运用商店的做法。

### 下载
* XX-Net 目录下会有一个SwitchyOmega，里面有SwitchyOmega.crx 文件
* 也可以从官方下载：[https://github.com/FelisCatus/SwitchyOmega/releases](https://yip.su/2OGky2)


### 安装
1. 打开Chrome；
2. 选择更多工具 ->拓展程序(在更老的chrome中，“设置”选项 -> 扩展程序)；
3. 将下载好的SwitchyOmega_Chromium.crx直接拖入到Chrome的页面内；

![installation](https://user-images.githubusercontent.com/14904657/31257672-624ac3da-aa6c-11e7-8318-795ad1e01707.jpg)

### 开发者模式安装
  如果上面的方式安装失败，可以按下面的步骤进行：
1. 把SwitchyOmega.crx 改名为SwitchyOmega.zip
2. 解压 SwitchyOmega.zip
3. 把里面的目录 _metadata 改名为 metadata
4. 打开Chrome，选择更多工具 -> 拓展程序
5. 点击右上角的开发者模式，切换到打开状态
6. 点击 “加载已解压扩展程序”，选择刚才解压后的目录  
![import_chrome_extension](https://user-images.githubusercontent.com/10395528/205853582-701f9321-eae4-4a2e-998d-f99e4c01cd00.gif)

### 配置
> 
1. 安装好SwitchyOmega了以后，在弹出的窗口中点击“**导入/导出**”；

2. 选择“从备份文件恢复”，将XX-net目录下 SwitchyOmega文件夹->SwitchyOptions.bak（OmegaOptions.bak）导入进去；
<img width="893" alt="Screenshot 2023-01-14 at 10 55 33 pm" src="https://user-images.githubusercontent.com/10395528/212466496-e955832d-18d7-4808-a5a4-ba40c02217c6.png">


### 使用

1. 在Chrome浏览器的工具栏中找到SwitchyOmega（一个圆环的图标）；

2. 点击下面的Smart-Rout 自动切换模式，或X-Tunnel强制代理，就可以使用了（一般选择自动切换模式）；
<img width="245" alt="Screen Shot 2022-10-18 at 11 59 12 am" src="https://user-images.githubusercontent.com/10395528/196299151-3cf7a159-acdb-4444-aaca-520a0a4ce6f8.png">

使用选项：
* 直接连接： 不使用任何代理。
* 系统代理： 使用操作系统设置的代理（不推荐使用）
* GAE-Proxy： 使用GAE代理模块，目前已经很少使用
* **Smart-Router**： 智能代理，推荐使用，基本不需要干预，墙外网站使用代理，墙内网站直连快速
* X-Tunnel：所有网站进过代理
* GAE-Proxy自动切换：根据黑白名单自动切换使用GAE作为代理，很少使用了
* X-Tunnel自动切换：根据黑白名单自动切换使用X-Tunnel


### 调试

Q：SwitchyOmega显示很多资源未加载？

A：有可能需要等一会，如果等待1分钟左右还没有反映，说明XX-net没有正常工作。

Q：X-Tunnel与X-Tunnel自动切换模式 有什么区别？

A：如果设置为X-Tunnel，表示全局代理，浏览器的所有的数据都通过X-Tunnel传输；X-Tunnel自动切换模式只会将在PAC黑名单中的域名通过X-Tunnel传输，其他流量自动选择直接连接

关于SwitchyOmega更详细的操作，可以参考官方文档：  
https://github.com/FelisCatus/SwitchyOmega/wiki/GFWList