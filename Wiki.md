
<!-- TOC -->
* [1 菜单&角色](#1-菜单角色)
* [2 订阅](#2-订阅)
* [3 节点](#3-节点)
* [4 设置相关](#4-设置相关)
  * [4-1 网站](#4-1-网站)
  * [4-2 订阅](#4-2-订阅)
* [5 开发](#5-开发)
<!-- TOC -->

# 1 菜单&角色
编辑菜单或者角色时，立即生效需重启后端，否则1分钟缓存过期时才会生效

# 2 订阅
订阅格式：`http://192.168.0.61:8899/api/public/sub/f347004b3b0645e18dc7da07ea5c6f92/subscribe-name`

其中 subscribe-name 默认情况下对应 面板-设置-订阅-订阅名称，可以自行修改。主要是为了某些客户端一键导入时显示订阅名称。

支持 UserAgent 自动判断客户端，也可以在订阅链接后面追加参数`?type=xxx`手动指定客户端类型：
- NekoBox：`?type=NekoBox`
- v2rayNG：`?type=v2rayNG`
- v2rayN：`?type=v2rayN`
- Clash：`?type=Clash`
- Shadowrocket：`?type=Shadowrocket`
- Surge：`?type=Surge`
- Quantumult：`?type=Quantumult`
- V2rayU：`?type=V2rayU`
- V2Box：`?type=V2Box`

# 3 节点
添加节点后，需要在 商品管理-编辑，在关联节点那里勾选上节点才会生效

# 4 设置相关

## 4-1 网站
- 在先后端分离时，如果不想`AirGo核心`提供访问静态资源api的能力，可关闭 `assets api`按钮
- 启用`swagger api`，为了方便调试注册时的api，可以先关闭`base64验证码`按钮，然后开启 `swagger api`按钮。访问地址：http://xxxxx:8899/api/swagger/index.html
- 目前`swagger api`文档难免存在疏漏，有问题欢迎即时在交流群讨论

## 4-2 订阅

- 订阅域名可是设置多个，一行一个
- 如果打开`订阅域名绑定请求`按钮，则上面设置的域名，只能用来更新订阅，其他的请求会被拒绝

# 5 开发
开发时，如果 `菜单` 和 `api接口`有变化，可执行 ./AirGo update 快速更新相关数据到数据库