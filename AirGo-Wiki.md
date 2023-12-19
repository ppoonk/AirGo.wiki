

<img width="200px" src="https://telegraph-image.pages.dev/file/c48a2f45ebf102dd66131.png" align="left"/>

# AirGo 前后端分离机场面板，简单易用

前端：vue-next-admin框架（vue，typescript，pinia，vite）

后端：golang，gin，gorm

![License](https://img.shields.io/badge/License-GPL_v3.0-red)
![Go](https://img.shields.io/badge/Golang-orange?logo=Go&logoColor=white)
![Gorm](https://img.shields.io/badge/Gorm-yellow&logo=gorm)
![Gin](https://img.shields.io/badge/Gin-green?logo=)
![Vue](https://img.shields.io/badge/Vue.js-00b6ff?logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-blue?logo=TypeScript&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-purple?logo=linux&logoColor=white)

<hr/>

# 1 面板部分功能展示

<table>
<tr>
    <td> <img src="https://telegraph-image.pages.dev/file/6c155e3649101c65c4c67.png">
    <td> <img src="https://telegraph-image.pages.dev/file/533bff998724b7bd87ef0.png">
<tr>
    <td> <img src="https://telegraph-image.pages.dev/file/1a8eb3c9bf615ea4c4cd0.png">
    <td> <img src="https://telegraph-image.pages.dev/file/149800a378b536600ab07.png">
</table>




# 2 安装教程
>前后分离开发，并且静态资源嵌入可执行文件中，所以部署非常灵活。下面仅列举常用的几种方式，更多部署方式请自行实践

## 2-1 直接部署

### 2-1-1 安装`AirGo`核心

使用debian，ununtu，centos系统，执行以下命令，根据提示安装AirGo核心

```
bash <(curl -Ls https://raw.githubusercontent.com/ppoonk/AirGo/main/server/scripts/install.sh)
```
### 2-1-2 配置文件

修改/usr/local/AirGo/config.yaml，根据自己的情况修改数据库、默认管理员等参数

### 2-1-3 启动
- 执行：`systemctl start AirGo`，浏览器访问：`http://ip:port`
- 或者终端输入：`AirGo`，根据提示启动

### 2-1-4 配置ssl

- 使用debian，ununtu，centos系统，执行以下命令，根据提示申请证书

```
bash <(curl -Ls https://raw.githubusercontent.com/ppoonk/AirGo/main/server/scripts/install.sh)
```
- 不需要前后分离的话，进行到这一步就可以了
- 如果使用自定义ssl，只需在安装目录（/usr/local/AirGo/）下，配置 `air.cer`，`air.key`
- 配置完ssl，需重启服务生效

### 2-1-5 前端部署到[Vercel](https://vercel.com)，实现前后分离

- fork本项目，修改`项目/web/.env`的`VITE_API_URL`字段为自己的后端地址（由于vercel的限制，请填https接口地址）
- 登录[Vercel](https://vercel.com)，Add New Project，参考下图配置，注意红圈内的设置！
![image](https://telegraph-image.pages.dev/file/afe97f45857b988ebd005.png)
- 部署成功后，自定义域名即可（域名解析到76.76.21.21)

## 2-2 使用[宝塔面板](https://www.bt.cn/)部署

### 2-2-1 安装`AirGo`核心

使用debian，ununtu，centos系统，执行以下命令，根据提示安装AirGo核心

```
bash <(curl -Ls https://raw.githubusercontent.com/ppoonk/AirGo/main/server/scripts/install.sh)
```

### 2-2-2 配置文件

- 修改/usr/local/AirGo/config.yaml，根据自己的情况修改数据库、默认管理员等参数，并且将**http端口设置为非80端口**，**https设置为非443端口**，避免和宝塔面板端口冲突

### 2-2-3 启动
- 执行：`systemctl start AirGo`，浏览器访问：`http://ip:port`
- 或者终端输入：`AirGo`，根据提示启动

### 2-2-4 配置ssl
- 使用本项目提供的脚本申请，或者自定义ssl，同2-1-4
- 使用[宝塔面板](https://www.bt.cn/)申请，先申请ssl，再开启反向代理，参考[宝塔网站开启反向代理时无法申请和自动续签SSL证书的解决办法](https://blog.csdn.net/qq_45576664/article/details/130171014)

### 2-2-5 前端部署到[Vercel](https://vercel.com)，实现前后分离
- fork本项目，修改`项目/web/.env`的`VITE_API_URL`字段为自己的后端地址（由于vercel的限制，请填https接口地址）
- 登录[Vercel](https://vercel.com)，Add New Project，参考下图配置，注意红圈内的设置！
![image](https://telegraph-image.pages.dev/file/afe97f45857b988ebd005.png)
- 部署成功后，自定义域名即可（域名解析到76.76.21.21)

## 2-4 Docker部署

- 在合适的目录新建配置文件，例如：/$PWD/air/config.yaml，配置文件内容如下：

```
system:
  admin-email: admin@oicq.com
  admin-password: adminadmin
  http-port: 80
  https-port: 443
  db-type: sqlite
mysql:
  address: mysql.sql.com
  port: 3306
  config: charset=utf8mb4&parseTime=True&loc=Local
  db-name: imdemo
  username: imdemo
  password: xxxxxx
  max-idle-conns: 10
  max-open-conns: 100
sqlite:
  path: ./air.db

```
- 根据自己的需求，修改配置文件，启动docker命令参考如下：

```
docker run -tid \
  -v $PWD/air/config.yaml:/air/config.yaml \
  -p 80:80 \
  -p 443:443 \
  --name airgo \
  --restart always \
  --privileged=true \
  ppoiuty/airgo:latest
```

docker compose参考如下：
```
version: '3'

services:
  airgo:
    container_name: airgo
    image: ppoiuty/airgo:latest
    ports:
      - "80:80"
      - "443:443"
    restart: "always"
    privileged: true
    volumes:
      - ./config.yaml:/air/config.yaml
```


## 2-5 手动安装
下载对应压缩包，解压后启动：`./AirGo -start`

## 数据库类型说明
支持mysql(mariadb)、sqlite3，在配置文件中的对应字段如下
* `db-type: mysql`
* `db-type: sqlite`

如果使用的是mysql(mariadb)，为了兼容性，请删掉my.cnf中的`ONLY_FULL_GROUP_BY`参数：
```
[mysqld]
********
********
sql_mode=NO_ENGINE_SUBSTITUTION,STRICT_TRANS_TABLES,ONLY_FULL_GROUP_BY
********
********
```


# 3 对接XrayR
```
搭配XrayR-for-AirGo使用
```
XrayR-for-AirGo项目地址：[https://github.com/ppoonk/XrayR-for-AirGo](https://github.com/ppoonk/XrayR-for-AirGo)
## 3.1 直接安装

```
bash <(curl -Ls https://raw.githubusercontent.com/ppoonk/XrayR-for-AirGo/main/scripts/manage.sh)
```

## 3.2 docker安装
- docker仓库：[https://hub.docker.com/repository/docker/ppoiuty/xrayr](https://hub.docker.com/repository/docker/ppoiuty/xrayr)
- 安装方式同XrayR官方
- 在合适的目录新建配置文件，例如：/$PWD/air/config.yaml，配置文件内容如下：

<details>
<summary>展开查看</summary>
<pre><code>
Log:
  Level: warning # Log level: none, error, warning, info, debug 
  AccessPath: # /etc/XrayR/access.Log
  ErrorPath: # /etc/XrayR/error.log
DnsConfigPath: # /etc/XrayR/dns.json # Path to dns config, check https://xtls.github.io/config/dns.html for help
RouteConfigPath: # /etc/XrayR/route.json # Path to route config, check https://xtls.github.io/config/routing.html for help
InboundConfigPath: # /etc/XrayR/custom_inbound.json # Path to custom inbound config, check https://xtls.github.io/config/inbound.html for help
OutboundConfigPath: # /etc/XrayR/custom_outbound.json # Path to custom outbound config, check https://xtls.github.io/config/outbound.html for help
ConnectionConfig:
  Handshake: 4 # Handshake time limit, Second
  ConnIdle: 30 # Connection idle time limit, Second
  UplinkOnly: 2 # Time limit when the connection downstream is closed, Second
  DownlinkOnly: 4 # Time limit when the connection is closed after the uplink is closed, Second
  BufferSize: 64 # The internal cache size of each connection, kB
Nodes:
  - PanelType: "AirGo" # Panel type: SSpanel, NewV2board, PMpanel, Proxypanel, V2RaySocks, GoV2Panel，AirGo
    ApiConfig:
      ApiHost: "http://127.0.0.1:8899"
      ApiKey: "airgo"
      NodeID: 1
      NodeType: V2ray # Node type: V2ray, Shadowsocks, Trojan, Shadowsocks-Plugin
      Timeout: 30 # Timeout for the api request
      EnableVless: false # Enable Vless for V2ray Type
      VlessFlow: "xtls-rprx-vision" # Only support vless
      SpeedLimit: 0 # Mbps, Local settings will replace remote settings, 0 means disable
      DeviceLimit: 0 # Local settings will replace remote settings, 0 means disable
      RuleListPath: # /etc/XrayR/rulelist Path to local rulelist file
      DisableCustomConfig: false # disable custom config for sspanel
    ControllerConfig:
      ListenIP: 0.0.0.0 # IP address you want to listen
      SendIP: 0.0.0.0 # IP address you want to send pacakage
      UpdatePeriodic: 60 # Time to update the nodeinfo, how many sec.
      EnableDNS: false # Use custom DNS config, Please ensure that you set the dns.json well
      DNSType: AsIs # AsIs, UseIP, UseIPv4, UseIPv6, DNS strategy
      EnableProxyProtocol: false # Only works for WebSocket and TCP
      AutoSpeedLimitConfig:
        Limit: 0 # Warned speed. Set to 0 to disable AutoSpeedLimit (mbps)
        WarnTimes: 0 # After (WarnTimes) consecutive warnings, the user will be limited. Set to 0 to punish overspeed user immediately.
        LimitSpeed: 0 # The speedlimit of a limited user (unit: mbps)
        LimitDuration: 0 # How many minutes will the limiting last (unit: minute)
      GlobalDeviceLimitConfig:
        Enable: false # Enable the global device limit of a user
        RedisAddr: 127.0.0.1:6379 # The redis server address
        RedisPassword: YOUR PASSWORD # Redis password
        RedisDB: 0 # Redis DB
        Timeout: 5 # Timeout for redis request
        Expiry: 60 # Expiry time (second)
      EnableFallback: false # Only support for Trojan and Vless
      FallBackConfigs:  # Support multiple fallbacks
        - SNI: # TLS SNI(Server Name Indication), Empty for any
          Alpn: # Alpn, Empty for any
          Path: # HTTP PATH, Empty for any
          Dest: 80 # Required, Destination of fallback, check https://xtls.github.io/config/features/fallback.html for details.
          ProxyProtocolVer: 0 # Send PROXY protocol version, 0 for disable
      DisableLocalREALITYConfig: true  # disable local reality config
      EnableREALITY: false # Enable REALITY
      REALITYConfigs:
        Show: true # Show REALITY debug
        Dest: www.amazon.com:443 # Required, Same as fallback
        ProxyProtocolVer: 0 # Send PROXY protocol version, 0 for disable
        ServerNames: # Required, list of available serverNames for the client, * wildcard is not supported at the moment.
          - www.amazon.com
        PrivateKey: YOUR_PRIVATE_KEY # Required, execute './XrayR x25519' to generate.
        MinClientVer: # Optional, minimum version of Xray client, format is x.y.z.
        MaxClientVer: # Optional, maximum version of Xray client, format is x.y.z.
        MaxTimeDiff: 0 # Optional, maximum allowed time difference, unit is in milliseconds.
        ShortIds: # Required, list of available shortIds for the client, can be used to differentiate between different clients.
          - ""
          - 0123456789abcdef
      CertConfig:
        CertMode: dns # Option about how to get certificate: none, file, http, tls, dns. Choose "none" will forcedly disable the tls config.
        CertDomain: "node1.test.com" # Domain to cert
        CertFile: /etc/XrayR/cert/node1.test.com.cert # Provided if the CertMode is file
        KeyFile: /etc/XrayR/cert/node1.test.com.key
        Provider: alidns # DNS cert provider, Get the full support list here: https://go-acme.github.io/lego/dns/
        Email: test@me.com
        DNSEnv: # DNS ENV option used by DNS provider
          ALICLOUD_ACCESS_KEY: aaa
          ALICLOUD_SECRET_KEY: bbb
#  - PanelType: "AirGo" # Panel type: SSpanel, NewV2board, PMpanel, Proxypanel, V2RaySocks, GoV2Panel，AirGo
#    ApiConfig:
#      ApiHost: "http://127.0.0.1:8899"
#      ApiKey: "airgo"
#      NodeID: 3
#      NodeType: V2ray # Node type: V2ray, Shadowsocks, Trojan, Shadowsocks-Plugin
#      Timeout: 30 # Timeout for the api request
#      EnableVless: false # Enable Vless for V2ray Type
#      VlessFlow: "xtls-rprx-vision" # Only support vless
#      SpeedLimit: 0 # Mbps, Local settings will replace remote settings, 0 means disable
#      DeviceLimit: 0 # Local settings will replace remote settings, 0 means disable
#      RuleListPath: # /etc/XrayR/rulelist Path to local rulelist file
#      DisableCustomConfig: false # disable custom config for sspanel
#    ControllerConfig:
#      ListenIP: 0.0.0.0 # IP address you want to listen
#      SendIP: 0.0.0.0 # IP address you want to send pacakage
#      UpdatePeriodic: 60 # Time to update the nodeinfo, how many sec.
#      EnableDNS: false # Use custom DNS config, Please ensure that you set the dns.json well
#      DNSType: AsIs # AsIs, UseIP, UseIPv4, UseIPv6, DNS strategy
#      EnableProxyProtocol: false # Only works for WebSocket and TCP
#      AutoSpeedLimitConfig:
#        Limit: 0 # Warned speed. Set to 0 to disable AutoSpeedLimit (mbps)
#        WarnTimes: 0 # After (WarnTimes) consecutive warnings, the user will be limited. Set to 0 to punish overspeed user immediately.
#        LimitSpeed: 0 # The speedlimit of a limited user (unit: mbps)
#        LimitDuration: 0 # How many minutes will the limiting last (unit: minute)
#      GlobalDeviceLimitConfig:
#        Enable: false # Enable the global device limit of a user
#        RedisAddr: 127.0.0.1:6379 # The redis server address
#        RedisPassword: YOUR PASSWORD # Redis password
#        RedisDB: 0 # Redis DB
#        Timeout: 5 # Timeout for redis request
#        Expiry: 60 # Expiry time (second)
#      EnableFallback: false # Only support for Trojan and Vless
#      FallBackConfigs:  # Support multiple fallbacks
#        - SNI: # TLS SNI(Server Name Indication), Empty for any
#          Alpn: # Alpn, Empty for any
#          Path: # HTTP PATH, Empty for any
#          Dest: 80 # Required, Destination of fallback, check https://xtls.github.io/config/features/fallback.html for details.
#          ProxyProtocolVer: 0 # Send PROXY protocol version, 0 for disable
#      DisableLocalREALITYConfig: true  # disable local reality config
#      EnableREALITY: false # Enable REALITY
#      REALITYConfigs:
#        Show: true # Show REALITY debug
#        Dest: www.amazon.com:443 # Required, Same as fallback
#        ProxyProtocolVer: 0 # Send PROXY protocol version, 0 for disable
#        ServerNames: # Required, list of available serverNames for the client, * wildcard is not supported at the moment.
#          - www.amazon.com
#        PrivateKey: YOUR_PRIVATE_KEY # Required, execute './XrayR x25519' to generate.
#        MinClientVer: # Optional, minimum version of Xray client, format is x.y.z.
#        MaxClientVer: # Optional, maximum version of Xray client, format is x.y.z.
#        MaxTimeDiff: 0 # Optional, maximum allowed time difference, unit is in milliseconds.
#        ShortIds: # Required, list of available shortIds for the client, can be used to differentiate between different clients.
#          - ""
#          - 0123456789abcdef
#      CertConfig:
#        CertMode: dns # Option about how to get certificate: none, file, http, tls, dns. Choose "none" will forcedly disable the tls config.
#        CertDomain: "node1.test.com" # Domain to cert
#        CertFile: /etc/XrayR/cert/node1.test.com.cert # Provided if the CertMode is file
#        KeyFile: /etc/XrayR/cert/node1.test.com.key
#        Provider: alidns # DNS cert provider, Get the full support list here: https://go-acme.github.io/lego/dns/
#        Email: test@me.com
#        DNSEnv: # DNS ENV option used by DNS provider
#          ALICLOUD_ACCESS_KEY: aaa
#          ALICLOUD_SECRET_KEY: bbb

</code></pre>
</details>

- docker启动命令参考如下
```
docker run -d \
-v /root/XrayR/config.yml:/etc/XrayR/config.yml \
--restart=always \
--name xrayr \
--network=host \
ppoiuty/xrayr:latest
```


## 3.3 XrayR配置文件说明
默认路径 /usr/local/XrayR/config.yml。以下字段需注意：
- `PanelType`为 AirGo
- `ApiHost`必填
- `ApiKey`必填
- `NodeID`必填
- `NodeType`必填
- `DisableLocalREALITYConfig`设为true，reality配置由远程下发
- `EnableVless`无需理会，配置由远程下发

# 4 对接hysteria2

shy (server of hysteria2)
一个基于hysteria2核心的多用户后端框架，项目地址：[https://github.com/ppoonk/shy](https://github.com/ppoonk/shy)

## 4.1 一键部署
```
bash <(curl -Ls https://raw.githubusercontent.com/ppoonk/shy/main/scripts/install.sh)
```
## 4.2 配置文件
路径`/usr/local/shy/`
```
panel:
  panelType: AirGo
  apiHost: http://127.0.0.1:8899
  nodeID: 4
  key: airgo
  duration: 60
tls:
  cert: xxx.crt
  key: xxx.key
udpIdleTimeout: 90s
ignoreClientBandwidth: true
```
- panelType：面板类型，目前仅对接了AirGo面板
- apiHost：面板地址
- nodeID：节点id
- key：前后端通信密钥
- duration：轮询时间间隔
- tls(cert,key)：ssl证书路径
- 更多配置参数同hysteria2官方：[hysteria2中文文档](https://v2.hysteria.network/zh/docs/getting-started/Installation/)

## 4.3 启动
`systemctl start shy`

# 5 更新核心
更新前请自行做好数据备份！
## 5.1 使用的是Mysql数据库
* 下载核心，在安装目录替换`AirGo`二进制文件为最新版
* 登录你的Mysql数据库
* `SET GLOBAL FOREIGN_KEY_CHECKS = 0; `  //全局外键约束检查关闭
* 安装目录执行 `./AirGo -update`，// 升级数据
* `SET GLOBAL FOREIGN_KEY_CHECKS = 1; ` // 全局外键约束检查开启
## 5.2 使用的是sqlite3
* 因为sqlite3外键默认是关闭的,所以直接使用一键脚本
`bash <(curl -Ls https://raw.githubusercontent.com/ppoonk/AirGo/main/server/scripts/install.sh)`
## 5.3 docker安装的AirGo, 参考上面的步骤，自行升级。


# 0 开发注意事项
- 手动编译，脚本在`项目/server/scripts/build.sh`
