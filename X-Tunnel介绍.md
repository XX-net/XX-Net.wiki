### 原理
全网独有的算法，混淆流量，同时聚合多个网络通道的带宽，实现稳定高速的代理服务。  
所有流量模拟主流的用户浏览器行为，让GFW防火墙无法判断。  

### 优点：
+ 不怕服务器ip被封
+ 多重加密通讯，流量混淆，即使流量指纹也无法判断访问什么网站。
+ 支持全世界所有国家，除了朝鲜（没有网络实在没有办法）

### 性能：
  多个socks5通讯会合并到一起传输，提高通讯的效率  
  一个socks5通讯会分解到多个tcp传输，以提高下载/上传的性能  
  短时的网络中断，不会影响tcp的传输，更高的稳定性  
  大部分地区可流程看油管视频，个别地区网络不稳定也能尽量做到最好效果。

### 匿名性
+ 两跳
  第一跳是前端代理，第二跳才是出口节点，因此难以在一个点上追踪ip  
+ 通讯过程拆分、合并，消除数据指纹  
  到一个目标主机的通讯，会分解成多个ip的通讯  
  多条链路通讯，会混在多个链路中  
  因此难以通过对单个连接的传输指纹分析通讯的内容  
+ 外在特征
  没有类似Tor的通讯特征  
  和主流的上网行为一样  

### 数据传输过程
客户端的 socks5 请求，封装成 http 协议数据，通过前端代理 转发到 x_tunnel 服务器，然后 x_tunnel 服务器还原为 socks5 请求，连接目标网站，然后再把目标网站数据封装成 http 协议数据，通过前端传回客户端，再还原成 socks5 协议，返回给应用程序。

结构图如下：
![Xtunnel_GAE结构图](https://cloud.githubusercontent.com/assets/13867479/13545797/b4a18032-e2d2-11e5-8b30-a26e76d7dbce.JPG)

### 收费价格
+  季度套餐 每月5刀 
+  年度套餐 每月3刀  
+  2年套餐  每月2刀

  收费用户项目服务器购买和维护，请大家在能力所及下支持本项目。  
  推荐使用Paypal购买，注册简单，支持银联卡，支持7天不满意退款

### 如何购买
  登陆官网 https://xx-net.com, 支持信用卡、GPay、Paypal购买，官方推荐用Paypal,支持使用银联卡绑定，使用方便。  
  参考：[[如何用国内银联卡注册Paypal]]

### 支持的节点：
+ 美国
+ 日本
+ 新加坡
+ 香港
+ 法国
+ 德国
+ 韩国
+ 澳大利亚

### 支持的流媒体服务：
```
 Dazn:					No  
 HotStar:				Yes (Region: US)  
 Disney+:				Yes (Region: US)  
 Netflix:				Yes (Region: US)  
 YouTube Premium:			No   
 Amazon Prime Video:			Yes (Region: US)  
 TVBAnywhere+:				Yes  
 iQyi Oversea Region:			US  
 Viu.com:				Yes (Region: SG)  
 YouTube CDN:				Singapore   
 Netflix Preferred CDN:			Hong Kong   
 Spotify Registration:			No  
 Steam Currency:			SGD  
```