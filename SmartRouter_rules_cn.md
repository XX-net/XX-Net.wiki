
### 智能路由规则

+ 直连  
  `data/smart_router/direct_list.txt`  
  即不通过代理直接连接  
  
+ 走GAEProxy  
  `data/smart_router/gae_list.txt`  
  即通过GAE 代理连接。  
  用在需要翻墙，而且客户端支持导入证书的情况。  

+ 走X-tunnel  
  `data/smart_router/socks_list.txt`  
  需要翻墙，但是要求高兼容性。  
  比如APP不支持导入证书  
  比如GAE不支持的网站  

+ 重定向到HTTPS  
  `data/smart_router/redirect_https_list.txt`  
  某些网站因为http连接，会被GFW侦测到关键字。  
  如果换成https加密通讯就可以工作  
  
+ 广告黑名单  
  `data/smart_router/advertisement_list.txt`  
  如果你想阻止某些域名访问，可以把它们放入这里。  


### 如何编写规则
- 完整域名  
  比如： www.google.com
- 通配符  
  比如： *.fbcdn.com

每个规则一行。