# 更新记录

# 0.1.7

* 增加工单系统
* 增加tg socks5代理选项
* 修复注册邮箱验证码问题
* 修复读写锁问题
* 修复共享节点不解析reality参数问题
* 修复grpc gunservice问题
* 优化流量统计逻辑
* 优化前后端查询逻辑
* 优化消息推送逻辑
# 0.1.5

- 数据迁移增加对AirGo支持，跨版本升级时使用
- 修复部分客户端订阅不成功

# 0.1.4
**优化与改进**

* 重构订阅下发逻辑，支持更多客户端
* 修复其他一些问题

# 0.1.3
**优化与改进**

- 增加数据迁移，支持从v2board和sspanel迁移用户数据
- 增加若干tg bot通知
- 修复邮箱后缀显示问题
- 修复默认节点问题
- 修复定时任务问题

# 0.1.2
- 增加TG bot通知
- 修复中转不生效

# 0.1.1

**优化与改进**

- 支持hysteria2，hysteria2后端项目地址：[shy——server of hysteria2](https://github.com/ppoonk/shy)

# 0.1.0
**功能优化与改进**

- 优化部分前端效果
- 修改部分api
- 增加线程池
- 优化升级逻辑

**该版本与之前版本不兼容，请重新部署！并安装最新适配的[XrayR-for-AirGo](https://github.com/ppoonk/AirGo/wiki/AirGo-Wiki#3-%E5%AF%B9%E6%8E%A5xrayr%E7%AD%89%E5%90%8E%E7%AB%AF)，否则部分资源无法加载**

# 0.0.4
**功能优化与改进** 

- 用户管理页面优化
- 探针功能优化
- 主页显示优化
- 增加打卡签到
- 增加访问控制，默认禁止访问常见的`流量杀手`网站

**bug修复**

- 用订阅链接显示不全
- logo链接无法修改

**该版本请重新部署！并安装最新适配的[XrayR-for-AirGo](https://github.com/ppoonk/AirGo/wiki/AirGo-Wiki#3-%E5%AF%B9%E6%8E%A5xrayr%E7%AD%89%E5%90%8E%E7%AB%AF)，否则部分资源无法加载**



# 0.0.2
**bug修复**

- 电信卡无法查询套餐信息
- 联通卡无法登录
- 设备连接数限制无效

# 0.0.1
**bug修复与逻辑优化**

* 修复倍率不生效
* 修复用户订阅显示不全
* 优化部分页面显示逻辑
* 功能新增
* 增加邮件测试功能
* 增加首页自定义显示内容，可根据自己的情况个性化显示

**增加首页弹窗，可根据自己的情况个性化显示**
* 增加公告与知识库
* 添加节点页面移除对trojan的支持
* 适配Shadowsocks节点
* 适配reality参数
* 适配XrayR，面板类型选择AirGo [https://github.com/ppoonk/XrayR-for-AirGo](https://github.com/ppoonk/XrayR-for-AirGo)
