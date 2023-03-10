### 配置文件路径：
`data/x_tunnel/client.json`


### 文件内容：
```
{
  "socks_host" : "127.0.0.1",
  "socks_port" : 1080,
  "server_host": "1234.xx-net.net",
  "server_port": 443,
  "login_account": "xxnet@github.org",
  "login_password": "MTIzNDU2Nzg5MA"
}
```

### 如果修改：
***socks_host***  
  绑定监听的ip，改为0.0.0.0 可向其他设备提供代理  

***socks_port***  
  这是绑定监听的端口，修改端口号可避免端口冲突（SOCKS5代理常用端口1080）  
  目前已经能够自动跳端口，一旦默认1080 端口被占用，会自动递增用1081端口，用户可查看X-Tunnel日志确认开启的端口。  

***server_host***  
  X-Tunnel服务器