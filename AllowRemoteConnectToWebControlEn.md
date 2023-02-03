## Method 1: Open via the web console:
Open [Web Console](http://127.0.0.1:8085/?module=launcher&menu=config), turn on the "Allow remote access" switch



* Allow remote connection to the web console (On)
> Terminals other than this machine **can** connect to the web control terminal of XX-Net

* Allow remote connection to the web console (Off)
> Terminals other than this machine **cannot** connect to the web control terminal of XX-Net

Refer to [[Basic Setting Functions]]

After allowing remote access, you can access from other machines on the LAN:
```
http://running xx-net ip:8085/
```

If not, first check with the command line:
```
netstat -napt
  ```
See if port 8085 is listening on 0.0.0.0
```
tcp 0 0 *:8085 0.0.0.0:* LISTEN
```


If this happens:
```
tcp 0 0 127.0.0.1:8085 0.0.0.0:* LISTEN
```
In this way, it is still listening on 127.0.0.1, and it still cannot be accessed remotely

## Method 2: Linux/Mac/router command line to enable remote access:
Some Linux devices do not have a display, which can be turned on in the following way:
`./start -allow_remote`


## Method 3: Manually modify the configuration file:
### Configuration file path:
`data/launcher/config.json`

### content:
```
{
   "control_ip": "127.0.0.1",
   "control_port": 8085
}
```

Manually modify the bound ip and port. If the ip is 0.0.0.0, it can be accessed remotely. If the modified port conflicts with other software.