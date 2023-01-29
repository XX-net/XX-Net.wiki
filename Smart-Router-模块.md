## 1. 智能路由模块功能：
 智能路由模块负责判断是否走代理，基本不需要设置即可使用，并达到最佳效果。  
 当然你也可以自定义规则。

- 自动识别 墙内/墙外网站
- 实现在本地的DNS服务，通过在服务器上远程解析DNS，**避免DNS污染**
- 自动尝试直连，失败再通过代理，并且记住最佳连接方式，提高下次连接的速度。
- 内置DNS解析服务，可为其他设备提供DNS解析
- 可以指定某些网站通过代理或不通过代理
- 可以开启广告过滤功能，可自定义需要过滤的ip或域名  
- 支持 http/socks4/socks5/Linux RED 协议  
![smartrouter_config](https://user-images.githubusercontent.com/19918787/209241520-7efdecd5-7675-41a5-acb4-a9ebb586381a.png)

## 2. 使用

- 代理监听于 8086  端口  
  DNS 端口默认开启在 53上，如果权限限制，会开启在8053上。  

- 配置SwitchyOmega或相应的代理设置使用8086端口

- 模块默认会优先尝试直连目标服务器，再尝试使用GAEProxy，最后再尝试X-Tunnel

## 3. 配置规则
+ 黑名单 -> GAEProxy
+ 黑名单 -> X-Tunnel
+ 全部 -> SmartRouter
+ 全部 -> X-Tunnel

黑名单是网上收集的被GFW列为黑名单的域名，这个列表对常用大的网站进行快速判断，但是更新不及时。   
GAEProxy 大部分用户不会用到。  
X-Tunnel 就是官方的代理通道。  
默认是全部走SmartRouter 智能路由。  
如果需要全局走代理，就选 “全部 -> X-Tunnel“


### 参考
  [手动修改监听端口](https://github.com/XX-net/XX-Net/wiki/Change-Smart-Router-Config)