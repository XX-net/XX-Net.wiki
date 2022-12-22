本页面将详细演示如何安装Chrome并设置代理插件SwitchyOmega:  

本文包含以下部分：

1. [[下载和安装Chrome浏览器|使用Chrome浏览器#下载和安装Chrome浏览器]]
3. [[设置代理|使用Chrome浏览器#设置代理]]

# 下载和安装Chrome浏览器
## 下载
* Chrome官网下载地址：https://www.google.cn/intl/zh-CN/chrome/browser/desktop/index.html
* 虽然是CN网站，但是挂了"google"这个敏感词，所以会经常抽风。那么下面就多提供几个下载地址。
  https://pc.qq.com/  
  https://chrome.softonic.cn/  


上面几个网站搜索或者点击chrome浏览器下载，建议用“Stable（稳定版）”

## 安装
* 为了不侮辱大家的智商，安装Chrome就不详解了，一路“确定”就ok了

## 安装SwitchyOmega插件  
* 打开XX-Net/SwitchyOmega文件夹，可以看到SwitchyOmega.crx文件；
  如果文件还没有出现，可以等待几分钟。  

* 打开浏览器的扩展程序页面 chrome://extensions， 。
![Enable-dev-mode](https://user-images.githubusercontent.com/10395528/81797144-67002480-94dc-11ea-909f-f0e370330401.png)
* 把SwitchyOmega.crx文件拖放到浏览器扩展程序页面安装。
* 点击“添加扩展程序”
* 点“跳过教程”
* 导入配置文件： 
* 点击从备份文件中恢复后，找到XX-Net/SwitchyOmega/OmegaOptions.bak文件，点击打开

* 点击情景模式中的 GAE-Proxy自动切换 ,跳过教程

* 下拉点击“立即更新情景模式”
![更新情景模式](https://user-images.githubusercontent.com/31188782/31662044-7c88c902-b36f-11e7-890b-2e10dddadac1.png)

* 点击SwitchyOmega，切换成“GAE-Proxy自动切换”，如果使用的是X-Tunnel或SS，请点击“X-Tunnel自动切换”。
![切换代理](https://user-images.githubusercontent.com/31188782/31662260-33c95e42-b370-11e7-87b9-d9a6985cb1c9.png)
* 到此，浏览器端设置代理也就完成了，还需最后一步，把XX-Net切换为“取消全局代理”，就可以畅游网络了。


# 手动导入证书（备选）
* 正常情况下，Chrome的证书都是自动导入的。手动导入证书，只是非正常情况下才会用到，比如遇到“您打开的链接不是私密连接”，这个时候就需要手动导入证书了。
* 点击浏览器 菜单-设置-下翻点击“显示高级设置”-点击“管理证书”
* 选择“受信任的根证书颁发机构”这一栏，然后点击导入
* 点击浏览，然后定位到xx-net/data/gae_proxy文件夹，点击CA.crt文件，打开
* 将证书存放在“受信任的根证书颁发机构”，点击下一步，完成
* 到此手动导入证书也就完成了。
