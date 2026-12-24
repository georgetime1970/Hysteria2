<div align="center">

# 🌍 Hysteria2 极速+隐私 一键部署 🚀

[![hysteria2](https://img.shields.io/badge/hysteria2-orange)](https://v2.hysteria.network/zh/)
[![Clash Verge](https://img.shields.io/badge/Clash%20Verge-cb7fff)](https://www.clashverge.dev/)
![Debian](https://img.shields.io/badge/Debian-A81D33?logo=debian&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?logo=ubuntu&logoColor=white)

**🐯 本项目设计初衷: 追求极致的速度和严格的隐私加密保护**

💯 本项目是俺正在使用的方案,会一直维护更新

如果安装部署遇到问题,请加入 [![Static Badge](https://img.shields.io/badge/Telegram-blue%3Flogo%3Dtelegram?logo=telegram&color=blue)](https://t.me/Amazing_George) https://t.me/Amazing_George

请直接将问题发送到群里,看到会及时回复

</div>

---

本项目适合不想折腾技术只想忙里偷闲的官人，只要有台 _`垃圾 VPS`_ 服务器，就能一键安装！

使用本项目脚本前,请详细阅读以下内容,了解基本流程和注意事项,再进行安装部署.

**📌 Hysteria2 是什么？**
点击 👉 [官方介绍](https://v2.hysteria.network/zh/) 了解详细内容。

1. 📇 本教程主要适用于客户端是 `windows` 系统的官人使用, `macOS/Linux` 系统也可以使用,俺在`Ubuntu24`的桌面版也能正常使用客户端,只是需要下载对应的客户端软件,服务端客户端的配置文件都是一样的

2. 📄 脚本文件为本项目中的 [h2.sh](https://github.com/georgetime1970/h2/blob/main/h2.sh) 和 [h2_domain.sh](https://github.com/georgetime1970/h2/blob/main/h2_domain.sh) 文件,已开源,请放心食用

3. 📦 本项目脚本文件核心是调用的 hysteria2 [官方安装脚本](https://v2.hysteria.network/zh/docs/getting-started/Installation/)

4. 🛡️ 俺给小白提供了 [fail2ban.sh](https://github.com/georgetime1970/h2/blob/main/fail2ban.sh) 脚本用于保护服务器免受 SSH 暴力破解攻击,可选择性安装

5. 🧑‍💻 目前给服务端增加了更安全的 [obfs 混淆算法配置](https://v2.hysteria.network/docs/advanced/Full-Server-Config/#obfuscation)、常驻 [信息面板](#️-信息面板)(订阅链接 / 二维码 / 流量),以及本机 [流量统计 API](https://v2.hysteria.network/docs/advanced/Traffic-Stats-API/)

---

## 💡 脚本说明

💖 本项目有 **2** 种模式, `域名模式` 和 `非域名模式`,选一种安装即可。两边流量都是加密的,差别在证书、伪装和客户端要不要额外折腾。

### 域名模式

**用域名 + Let's Encrypt 自动证书**

- 需要先注册域名,并把域名解析到服务器(A 记录建议灰云,不要小橙云)
- 使用 [Cloudflare](https://dash.cloudflare.com/) 解析时,脚本会自动申请证书并续期;其他解析商请看官方支持的 ACME DNS:👉[这里](https://v2.hysteria.network/zh/docs/advanced/ACME-DNS-Config/),再改 [h2_domain.sh](https://github.com/georgetime1970/h2/blob/main/h2_domain.sh) 第 5 步的 `acme` 部分
- 证书由 Let's Encrypt 签发,电脑和手机都信任,客户端保持 `skip-cert-verify: false`,不用手动装证书
- 对外看起来像在访问一个正常 HTTPS 网站,伪装比直连 IP 好

### 非域名模式

**用 IP + 自签证书,上手更快**

- 不需要域名,安装后用公网 IP 连接,适合先体验速度,或审查不严的环境
- 数据同样加密,但流量直接打向 IP,伪装不如域名
- 订阅默认 `skip-cert-verify: true`(不校验证书),手机导入即可用;电脑若已安装脚本给出的自签证书,把该项改成 `false` 才能识别假服务器
- 自签证书大约一年过期,过期后要重新生成;跳过校验时有人伪造你的服务器,客户端发现不了

### 🟢 为什么推荐域名模式

- 证书自动签发、自动续期,各设备不用装证书,订阅打开就能用
- 默认校验证书,能发现假服务器;非域名要在每台设备装证书才有同等效果,手机上很难操作
- 伪装更好,长期使用更省心。域名配置如果暂时搞不定,可以先装非域名模式体验,确认速度和稳定性后再换域名模式

> ⚠️ **温馨提示**：
>
> 1️⃣ 注册域名可使用 [DigitalPlat Domain](https://domain.digitalplat.org/),免费的域名注册服务,可获得至少一个免费二级域名
>
> 2️⃣ 你需要一台能访问外网的服务器,俺使用的 [vultr](https://www.vultr.com/),喜欢他的不限宽带,5$每月2T流量(带宽大,流量也根本用不完),支持支付宝付款(大陆地区实测选择日本,洛杉矶这2个地区(俺长期使用洛杉矶),体验感几乎和直接使用国内网络一致)
>
> 3️⃣ 两种模式不要同时装。审查不严时非域名也够用,脚本默认开了 obfs 混淆,对抗 DPI(深度包检测)也不错
>
> 4️⃣ 安装时需设置服务器 `端口`, `443`、`8443`、`4433`、`8080`、`8888` 都可以,推荐使用`443`端口

---

## 🖥️ 服务端部署教程

### ✅ 推荐服务器系统环境

建议使用干净的 Linux VPS，系统推荐：

- Ubuntu 20.04 / 22.04 及以上
- Debian 12 x64 及以上
- 或其他稳定版本

---

### ⚡ 域名模式 一键部署

⚠️⚠️⚠️ **此模式部署前请提前将域名解析指向你的 VPS 服务器,否则会失败**

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/georgetime1970/h2/main/h2_domain.sh)
```

### ⚡ 非域名模式 一键部署

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/georgetime1970/h2/main/h2.sh)
```

---

### 🛡️ `fail2ban` 一键部署

- 安装成功后可选择安装 `fail2ban` 保护服务器,封禁恶意 IP, 防止 SSH 端口被恶意爆破
- 脚本来源于本项目的[fail2ban.sh](https://github.com/georgetime1970/h2/blob/main/fail2ban.sh) 文件,已开源,请放心食用

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/georgetime1970/h2/main/fail2ban.sh)
```

---

### 🗑️ 一键卸载

会停止信息面板和 Hysteria,删除 `/etc/hysteria/` 等本项目写入的配置,并解锁 `resolv.conf`。

- **默认保留** fail2ban、ACME 证书目录(`/var/lib/hysteria`),以及 443 等可能被其他服务使用的防火墙规则
- 脚本会再问你要不要删 ufw 端口规则、要不要卸 fail2ban、要不要删证书(删证书后 7 天内重装可能申请失败)
- **不会**卸载 python3
- 云厂商安全组请到控制台自行关掉对应端口

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/georgetime1970/h2/main/uninstall.sh)
```

---

## 🖥️ 信息面板

安装完成后会自动启动常驻面板,默认端口 `18080`(开机自启)。

- 域名模式打开: `https://你的域名:18080/`
- 非域名模式打开: `http://服务器IP:18080/`
- 浏览器弹出登录框时,**用户名随意**,密码填安装时设置的**连接密码**
- 面板可查看: 运行状态、上行/下行流量(单位 MiB)、服务器地址、端口、密码、fail2ban SSH 黑名单
- 提供 **Clash 订阅链接** 和 **二维码**,手机扫码或把链接填进 Clash Verge / ClashMeta 即可
- 面板可直接下载官方最新客户端(Windows / 安卓 / Linux deb),由服务器代为从 GitHub 获取,**无需 VPN 即可安装**,解决没有节点时下不了客户端的问题;首次点击可能需等待
- 订阅路径含随机 token,不要发到群里;云厂商安全组需要放行 `18080/tcp`

<!-- 将面板截图保存为 docs/panel.png -->

![信息面板截图](docs/panel.png)

常用命令:

```bash
sudo systemctl status h2-panel.service            # 查看面板运行状态
sudo systemctl restart h2-panel.service           # 重启面板
sudo journalctl --no-pager -e -u h2-panel.service # 查看面板日志
```

---

### 服务器常用命令

#### 放开端口并检查防火墙

```bash
sudo ufw allow OpenSSH    # SSH,防止启用防火墙后失联
sudo ufw allow 22/tcp     # 若 SSH 不在 22,改成你的端口
sudo ufw allow 443/udp    # Hysteria 连接端口(务必开 UDP)
sudo ufw allow 443/tcp    # 域名模式伪装 HTTPS
sudo ufw allow 18080/tcp  # 信息面板
sudo ufw status           # 查看防火墙状态
```

#### 启动 hysteria2 服务

首次启动执行

```bash
sudo systemctl start hysteria-server.service
```

#### 重启 hysteria2 服务

修改配置文件后执行

```bash
sudo systemctl restart hysteria-server.service
```

#### 设置 hysteria2 开机自启

```bash
sudo systemctl enable hysteria-server.service
```

#### 查看 hysteria2 服务状态

```bash
sudo systemctl status hysteria-server.service
```

#### 查询 hysteria2 服务端日志

如果 hysteria2 启动失败可查看原因,看不懂问AI,如果还是解决不了,请加入群里寻求帮助

```bash
sudo journalctl --no-pager -e -u hysteria-server.service
```

#### 查询 fail2ban IP 封禁情况

```bash
sudo fail2ban-client status sshd
```

#### 查询流量统计 API

流量已显示在 [信息面板](#️-信息面板) 中(单位 MiB)。接口只监听本机,不再对公网开放:

```bash
curl -H "Authorization: secret" http://127.0.0.1:9999/traffic
```

> - `secret` 替换为你设置的连接密码
> - 这个统计的是 **Hysteria 客户端 ↔ 本机** 这一段的代理流量,不是网卡上的全部流量,也不是 VPS 账单流量
> - 你访问网站时,服务器还要再和网站传一份数据,账单大约会是面板数字的 **2 倍**;协议开销也不会算进去
> - 不要用它判断套餐有没有用超,要对齐账单请看云厂商后台
> - 重启 Hysteria 后计数会从 0 开始

返回示例:

```json
{ "user": { "tx": 24279564, "rx": 22961165 } }
```

- `tx` 表示客户端上传到服务器的流量,单位是字节(Byte)
- `rx` 表示客户端从服务器下载的流量,单位是字节(Byte)
- 计算: 24279564 字节(Byte) / 1024 / 1024 = 23.16 MiB (兆字节)

---

## 📱 客户端软件下载

没有代理、打不开 GitHub 时,请用 [信息面板](#️-信息面板) 上的「客户端下载」,由服务器代为获取官方最新安装包。

- 🤖 **安卓端**：[ClashMeta for Android](https://github.com/MetaCubeX/ClashMetaForAndroid/releases)
- 💻 **电脑端**：[Clash Verge](https://github.com/clash-verge-rev/clash-verge-rev/releases) ,有 linux 版本

---

## 📄 客户端 YAML 配置文件示例

- 将以下内容复制保存为 `h2.yaml`,
- 或安装完成后打开信息面板,把订阅链接填入 Clash Verge / ClashMeta,也可扫描二维码;
- 或服务器端安装完成后,按下回车键会获得对应的完整配置,直接复制使用即可;
- 或直接下载本项目的 [h2.yaml](https://github.com/georgetime1970/h2/blob/main/h2.yaml) 文件进行修改
- 将 `server` 字段改为你自己的 `服务器IP`或`域名`
- 将 `port` 字段改为你自己的 `端口号`
- 将 `password` 字段改为你自己的 `密码`
- 将 `sni` 字段改为你自己的 `服务器IP`或`域名`,必须与`server` 字段一致
- 将 `obfs-password` 字段改为你自己的 `密码`
- 然后就可以发送给 `Clash Verge` 电脑客户端或者 `ClashMeta for Android` 手机客户端使用了
- `Clash Verge` 客户端本地导入配置教程, 请点击 👉 [教程](https://www.clashverge.dev/guide/profile.html#_4)

```yaml
proxies:
  - name: Hysteria2-Server
    type: hysteria2
    server: 1.1.1.1 <你的服务器ip 或 域名>
    port: 443 <你设置的端口>
    password: your_password_here <你的密码>
    sni: 1.1.1.1 <你的服务器ip 或 域名 必须与 server字段 一致>
    # obfs 混淆算法配置,可以增加连接的隐蔽性,对抗 DPI(深度包检测)
    obfs: salamander
    obfs-password: your_password_here <你的密码>
    # 非域名默认 true(不校验,手机可直接订阅);电脑装了自签证书后改为 false 开启校验
    # 域名模式请保持 false
    skip-cert-verify: true

proxy-groups:
  - name: H2
    type: select
    proxies:
      - Hysteria2-Server

rules:
  - DOMAIN-SUFFIX,cn,DIRECT
  - DOMAIN-SUFFIX,baidu.com,DIRECT
  - DOMAIN-SUFFIX,qq.com,DIRECT
  - DOMAIN-SUFFIX,weibo.com,DIRECT
  - DOMAIN-SUFFIX,alibaba.com,DIRECT
  - DOMAIN-SUFFIX,tmall.com,DIRECT
  - DOMAIN-SUFFIX,taobao.com,DIRECT
  - DOMAIN-SUFFIX,163.com,DIRECT
  - DOMAIN-SUFFIX,360.cn,DIRECT
  - DOMAIN-SUFFIX,gov.cn,DIRECT
  - DOMAIN-SUFFIX,edu.cn,DIRECT
  - GEOIP,CN,DIRECT
  - MATCH,H2
```

---

## 常见问题

这里会列出常见的安装问题,新的问题会整理在这里,不断完善中

### 1. 为什么需要 cloudflare_api_token? 如何获取?

域名模式要用 Let's Encrypt **自动签发并续期证书**。本脚本走的是 DNS 验证(不占用 80 端口):证书机构会检查你域名下是否存在 `_acme-challenge` 这条 TXT 记录。脚本拿这个 Token 去 Cloudflare **临时创建/删除这条 DNS 记录**,以此证明域名是你的,然后才能拿到证书。

所以 Token 必须有该域名的 **DNS 编辑**权限。没有它,域名模式会申请证书失败,Hysteria 起不来。非域名模式不需要这个 Token。

获取步骤: 登录 [Cloudflare](https://dash.cloudflare.com/) → 管理帐户 → 帐户 API 令牌 → 创建令牌 → 使用模板「编辑区域 DNS」→ 区域选中你的域名 → 继续创建。得到的一串字符就是 `cloudflare_api_token`,不要发给别人。

### 2.安装之后 SSH 连不上 / 服务器失联?

脚本会启用 ufw,默认入站策略是 **拒绝**。旧版本只放行了 Hysteria 端口,没有放行 SSH:

- **Ubuntu 云镜像**(Vultr 等)通常已经预置了 `OpenSSH` 规则,启用 ufw 后 SSH 仍然通,所以不容易踩坑
- **Debian 以及部分干净镜像**没有这条规则。安装时当前 SSH 会话还能用(已建立的连接不会立刻断),**一旦断开就再也连不上**

当前脚本会在启用 ufw **之前**放行 22、当前 SSH 会话端口,以及 `sshd_config` 里写的 Port。

若已经失联:用云厂商的 VNC / 网页控制台登录,执行:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 22/tcp
sudo ufw reload
```

SSH 不在 22 端口时,把 `22` 换成你的端口。

### 3.安装成功后建议手动检查hysteria2 服务状态

```bash
sudo systemctl status hysteria-server.service
```

- 如果失败了,先重试重启命令`sudo systemctl restart hysteria-server.service`
- 如果还是无法启动,请查看日志`sudo journalctl --no-pager -e -u hysteria-server.service` ,根据提示解决问题(丢给AI),如果无法解决请加入群里寻求帮助

### 4.客户端连接不上服务器?

1. 端口被封 / 只开了 TCP 没开 UDP: 这是针对服务器的
   - Hysteria 使用 **UDP**。云厂商安全组(和 ufw 是两套)必须放行 **UDP 你设置的端口**(推荐 443)
   - 可以尝试更换一个端口重新安装,或换一台服务器试试
   - 域名模式客户端的 `server` 和 `sni` 必须填**域名**,不要填 IP,否则证书对不上

2. 运营商阻断了UDP访问: 这是针对家庭网络的
   - 我实际遇到过,在下载了100G左右的模型几天后,就突然无法正常连接到代理服务器,这是针对的家庭网络ip的阻断,换服务器无法解决问题,重启光猫就可以了(原因是:重启后你的ip地址变了,封锁就无效了)

### 5. 卸载后重装提示 too many certificates / HTTP 429?

Let's Encrypt 对同一域名 **7 天内最多签发 5 张** 证书。卸载时如果删掉了 `/var/lib/hysteria`(证书私钥也在里面),重装只能再申请一张新的,次数用尽就会失败。

- 日志里的 `retry after ... UTC` 就是最早能再申请的时间,等到点后执行: `sudo systemctl restart hysteria-server.service`
- **不要反复卸载重装**
- 卸载脚本默认保留 ACME 证书,只有你确认才删除

## 🔐 VPN 安全性检测指南

### ✅ 1.IP 地址泄露检测

🔍 工具：[IP 检测](https://browserleaks.com/ip)

👀 应看到的是 VPS 的公网 IP，而非本地真实 IP。

---

### ✅ 2.WebRTC 泄露检测

🔍 工具：[WebRTC 检测](https://browserleaks.com/webrtc)

`WebRTC Leak Test`字段显示为`✔No Leak`,代表没有泄露.

🔧 解决方案：

- 已过时 ~~Chrome 安装 [WebRTC Network Limiter](https://chromewebstore.google.com/detail/webrtc-network-limiter/npeicpdbkakmehahjeeohfdhnlpdklia)，在 `扩展程序选项` 中选择 `Use my proxy server`。~~
- 不开 TUN 模式时，Chrome 可安装 [VPN Leak Guard](https://chromewebstore.google.com/detail/dlpikagegmmcphbaalmcedldgpnononn)（Manifest V3，核心功能免费），打开 `Block WebRTC leaks` 开关，即把 `webRTCIPHandlingPolicy` 设为 `disable_non_proxied_udp`，与上面 `Use my proxy server` 是同一策略。
- 在 `Clash Verge` 电脑端打开 `TUN模式` , 并开启 `严格路由` 模式 , 这样当你使用 `规则模式` 或 `全局模式` 时, 就不会出现 `WebRTC 泄露` 了

---

### ✅ 3. DNS 泄露检测

🔍 工具：[DNS 检测](https://browserleaks.com/dns)

如果出现很多中国的 DNS 服务器, 不一定是出现了 `DNS 泄露`,但也有可能这些DNS服务器是运营商提供的,他们会知道你访问了哪些网站,甚至可能会被用来进行流量分析和监控.

如果你追求极致的隐私保护,请按照下面的解决方案进行设置,以防止 DNS 泄露.其原理是将 DNS 请求也通过 VPN 进行转发,而不是直接发送到 ISP 的 DNS 服务器.

**🔧 解决方案：**

- 启用「`禁用智能多宿主名称解析`」：`Win + R` → `gpedit.msc` → `计算机配置` → `管理模板` → `网络` → `DNS 客户端` → 双击「`禁用智能多宿主名称解析`」→ 选择「`已禁用`」→ 点击「`应用`」和「`确定`」
- 在 `Clash Verge` 电脑端打开 `TUN模式` , 并开启 `严格路由` 模式 , 这样当你使用 **`全局模式`** 时,就不会出现 `DNS` 泄露了

---

### ✅ 4. IPv6 泄露检测

🔍 工具：[IP 检测](https://browserleaks.com/ip)
查看`IPv6 Address`字段,显示 为`n/a`即表示没有检测到 IPv6,这意味着只有 IPv4 流量可用，并且您的真实位置不能通过 IPv6 泄漏.

**🔧 解决方案：** 电脑端禁用 IPv6：

控制面板 → 网络和 Internet → 网络和共享中心 → 更改适配器设置 → 选中网卡,右键`属性` → 取消勾选「`Internet 协议版本 6（TCP/IPv6）`」

---

## 🧭 `Clash Verge` 中「系统代理」和「TUN 模式」的区别与适用场景

| 模式名称     | 本质作用                                 | 覆盖范围                                             | 推荐使用场景                         |
| ------------ | ---------------------------------------- | ---------------------------------------------------- | ------------------------------------ |
| **系统代理** | 设置浏览器/应用的 HTTP/HTTPS/SOCKS5 代理 | ❗️**只作用于支持代理的软件**（如浏览器）             | 网页浏览、开发调试、轻量使用         |
| **TUN 模式** | 创建虚拟网卡，拦截系统层所有流量         | ✅ **拦截所有程序/服务的流量**，包括不支持代理的软件 | 游戏、音乐软件、系统级加速、全局代理 |

- **TUN 模式**现在也叫**虚拟网卡模式**
- 简单理解就是 **`系统代理`** 只会代理一部分软件, **`TUN 模式`** 会接管电脑的所有流量出入
- **追求极致隐私**, 就使用 **`TUN 模式`** 并设置 `严格路由`和`全局模式`, 但是会使访问变慢一点
- 如果不追求极致隐私, 又想访问快一点,就使用 **`系统代理`** 并设置 `规则模式`
- **兼顾隐私和速度**,使用 **`TUN 模式`** 并设置 `规则模式`, 这样就可以通过规则来选择哪些域名/IP走代理,哪些不走代理了
