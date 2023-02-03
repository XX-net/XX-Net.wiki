Frequently asked questions or wikis that frequently occur during use, the format is:

```
xxx question:
reason:
solution:
Related issues:
```

### `Please check browser proxy settings` Problem:
Reason: browser cache or XX-Net certificate problem
solution:  
    - Status page execution:
     Chrome: Ctrl + F5;
     Other browsers: [Bypass browser cache](https://zh.wikipedia.org/wiki/Help:%E7%BB%95%E8%BF%87%E6%B5%8F%E8%A7%88 %E5%99%A8%E7%BC%93%E5%AD%98)
    - Browser certificate: Browser Settings --> Settings --> Show Advanced Settings --> HTTPS/SSL Management Certificate --> Trusted Root Certification Authorities --> Find and delete goAgent xx-net old or expired certificate.
    - XX-Net certificate: file under XX-Net project directory\data\gae_proxy

Related issue : | [#5311](https://github.com/XX-net/XX-Net/issues/5311) | [#5559](https://github.com/XX-net/XX-Net /issues/5559) | [#5560](https://github.com/XX-net/XX-Net/issues/5560 ) | [#6604](https://github.com/XX-net/XX -Net/issues/6604)

### [Google account registration and Appid language region setting problem solving](https://github.com/XX-net/XX-Net/issues/5602)
Related issues: | [#5397](https://github.com/XX-net/XX-Net/issues/5397) | [#5602](https://github.com/XX-net/XX-Net /issues/5602) | [Manually jump to appId language setting](https://console.cloud.google.com/appengine/start) |

### [Private connection issue](https://github.com/XX-net/XX-Net/issues/5322)
Related issues: | [#5322 Summary of chrome update 58 issues](https://github.com/XX-net/XX-Net/issues/5322) | [#5492](https://github.com/XX- net/XX-Net/issues/5492) |

### [XX-net Android version instructions](https://github.com/XX-net/XX-Net/issues/5142)
Related issue: | [#5142](https://github.com/XX-net/XX-Net/issues/5142) |

### The ISP blockade is serious, no available IPV4 can be found
- [Use X_Tunnel, not affected by GAE blockade](https://github.com/XX-net/XX-Net/wiki/x-tunnel%E4%BD%BF%E7%94%A8%E6%95% 99%E7%A8%8B)
- Temporary solution: Open teredo tunnel in IPV4 environment to get some IPV6 functions [#6918](https://github.com/XX-net/XX-Net/issues/6918)

  Related issue: [#6537](https://github.com/XX-net/XX-Net/issues/6537)|[#6589](https://github.com/XX-net/XX-Net/ issues/6589)

### Some websites use websocket, GAE proxy does not support it
Such as twitch chat, www.pscp.tv

[x-tunnel](https://github.com/XX-net/XX-Net/wiki/x-tunnel%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8% 8B)

[websocket](https://www.websocket.org/echo.html)