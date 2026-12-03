# 江湖聊天室 Go 版

江湖聊天室是一款可以自行开站的网页文字游戏。玩家从大厅进房聊天，靠存点和打工成长，也能拜师、加入门派，和同房玩家做买卖、打擂或点歌。登录、大厅、聊天室及玩法页延续了经典江湖的布局，手机也能操作。

[前往发行页下载](https://github.com/yuwenlong/jh-build/releases/latest) · [查看 v1.1.0 发布说明](https://github.com/yuwenlong/jh-build/releases/tag/v1.1.0)

- [怎么玩](#怎么玩)
- [下载与开站](#下载与开站)
- [经典 ASP 版与 Go 版江湖](#经典-asp-版与-go-版江湖)
- [服务器配置参考](#服务器配置参考)
- [授权与服务](#授权与服务)

## 怎么玩

1. 打开所搭站点的 `/register`，取一个名号。登录后从大厅 `/welcome` 进入聊天室 `/chat`。
2. 在房里发言、看名单或加好友。在线会积累泡点，点「存点」入账，离开时点功能区的「离开」结算。挂机可勾「泡」，由系统定时发言并存点，存点积分减半。
3. 到「打工」挣银两，到「银行」存钱，从「七门八派」申请入派。站内 `/guide` 可在登录前读，登录后可用 `/help` 查命令、费用和资格。

### 从大厅进入的玩法

| 玩法 | 入口与用法 |
| --- | --- |
| 聊天与房间 | 在 `/chat` 公聊、发悄悄话、用动作或贴图、选头像、看名片。房间可有不同的准入条件和动武、赌博、奇遇、保护、用卡规则。 |
| 社交与生活 | 在 `/social` 求婚、拜师或看家庭来访，在 `/sworn` 结拜。`/letter` 是飞鸽传书，`/icq` 是站内即时通讯。可以到 `/bbs` 看论坛、到 `/diary` 写日记，也可种花、养猪、参加江湖秀。 |
| 经济与房内交易 | 在 `/bank` 存取、转账、看股票，到 `/shop` 买道具。房内可拍卖、丢弃和拾取，另有金币、法力、轻功三库。`/bid` 是经营权竞标。 |
| 战斗与门派 | 在聊天室可发起单挑，房间允许动武时还可对同房目标发招、下毒或使用法器。在 `/faction` 入派、查看职位，还可参与门派挑战、门派大战和决战房。 |
| 养成与挑战 | `/dungeon` 有梦幻魔界副本，`/boss` 可在规定时段参与共享血量的 Boss 战。另有宠物、怀孕与孩子、魔法师、轩辕自创招式、水晶石和转生。 |
| 活动与娱乐 | 在允许事件的房间答题、遇奇遇。用 `/song` 听歌、在本房公点或定向送给同房玩家，点歌费用随方式而定。可去赛马、牌桌或双人对赌，参与条件在游戏内可查。 |
| 每日签到与排行 | 在大厅签到、到 `/reward` 领取符合条件的奖励，在 `/rank` 查战斗等级、财富和月积等排行。 |

聊天输入区会按角色资格提示可用命令。需要对方同意的邀约可在收件箱办理，交易等有回执的操作可按原单核对结果。

会员页 `/vip` 有「卡密兑换」和「会员金卡」。在「卡密兑换」输入已领取的充值卡密或礼包码，按卡种到账。「会员金卡」可查角色持卡数与流水，保持本人聊天室连接时可按每张 500 点法力兑换。

### 卡片、储物与房间玩法

- **卡片图鉴和卡片屋** · `/card-guide` 列出 63 张卡片，其中 58 张主动、5 张被动。`/card-house` 可用会员金卡购买上架卡片。普通玩家使用天眼卡后，当前窗口会显示本房随后发生的悄悄话，离开该页或重连即失效。官府管理天眼有独立开关和权限。
- **储物箱和交通驿站** · `/storage` 可免费存取符合条件的物品，基础容量 10 种，每级有效会员再加 5 种。在 `/vehicle` 可以查看座驾，购置时需保持聊天室窗口在线。
- **神兽与僵尸库** · `/beast` 提供神兽管理，转生 3 次可建立神兽槽，最多 3 个。满足条件后可选同房目标使用「神兽攻击」。`/zombie` 按管理等级区分放出僵尸王和同房迎战的资格。
- **圣水、幽灵盾与掌门发放** · `/holy-water` 要求有效会员 4 级，`/ghost-shield` 要求转生 2 次，两项均需在聊天室在线。`/faction/grant` 供管理等级为 5 或在任掌门在当前房间发放离线 NPC 或妖怪。

## 下载与开站

从发行页下载压缩包并完整解压。公开的 `v1.1.0` 免费包允许 20 人同时在线，访问地址免绑定。包内提供以下四种程序，按机器系统和架构选择一个运行即可。[下载免费版](https://github.com/yuwenlong/jh-build/releases/tag/v1.1.0)

| 系统 | x64（amd64） | ARM64 |
| --- | --- | --- |
| Windows | `jh-windows-amd64.exe` | `jh-windows-arm64.exe` |
| Linux | `jh-linux-amd64` | `jh-linux-arm64` |

保留同包的 `conf/`、`templates/` 和 `static/`，从解压根目录启动。SQLite 数据库会在首次启动时创建。

### 首次启动

免费版可先在本机试运行。在 `conf/config.toml` 的 `[server]` 下把 `host` 改为 `"127.0.0.1"`，保留默认端口 `8080`。下面以 x64 程序为例，在解压目录运行。

Windows PowerShell

```powershell
.\jh-windows-amd64.exe
```

Linux

```bash
chmod +x ./jh-linux-amd64
./jh-linux-amd64
```

在同一台电脑打开 `http://127.0.0.1:8080/login`。绑定版先按下方「对外访问」配置监听或反代，再用约定的地址打开登录页，首次改密前限制访问来源。空数据库会建立正站长账号 `admin`，初始密码为 `admin123`。首次登录按页面提示改密，重新登录后打开 `/admin`，配置站点名称与对外地址，检查房间规则后再开放给玩家。

### 开机常驻

切换到后台运行前先停止手动启动的实例。运行账号应能读取配置、模板与静态资源，执行程序，并能写入数据库文件和所在目录。

**Linux** 可用 systemd。下例使用解压到 `/opt/jh` 的 x64 成品。在 ARM64 主机上，将 `ExecStart` 改成相应的 ARM64 程序路径。预先准备普通服务账号 `jh`，将以下内容保存到 `/etc/systemd/system/jh.service`。[systemd 服务配置](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html)

```ini
[Unit]
Description=江湖聊天室
Wants=network-online.target
After=network-online.target

[Service]
User=jh
WorkingDirectory=/opt/jh
ExecStart=/opt/jh/jh-linux-amd64
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now jh.service
sudo journalctl -u jh.service -f
```

**Windows** 可在任务计划程序中创建启动时运行的任务，选择专用普通账号及「不管用户是否登录都要运行」。在「启动程序」操作中填入成品程序的绝对路径，将「起始于」设置为解压目录。取消任务的最长运行时间限制。保存后在任务计划程序中运行一次，打开登录页确认启动。[微软任务计划工作目录说明](https://learn.microsoft.com/en-us/windows/win32/taskschd/execaction-workingdirectory)

### 站点配置与后台

| 位置 | 可办理的事项 |
| --- | --- |
| `conf/config.toml` | 在 `[server]` 设置监听地址、端口和可信代理，在 `[database]` 设置数据库路径，默认是 `./data/jh.db`。改动监听地址、端口、可信代理或数据库连接配置后重启服务。 |
| `/admin` 的日常管理 | 正站长和管理名单上的副站长可管理用户、房间、公告、道具、卡密、NPC、会员等级和月奖发放。房间管理可设人数、准入、玩法开关、话题和泡点系数。 |
| `/admin` 的正站长设置 | 设置站名、域名、站长联系方式、登录页简介，以及存点、操作等级、聊天室、注册和月奖规则。保存到后台的对应设置会在重启后恢复，并优先于同项文件配置。 |

官府的聊天执法按管理等级开放，例如哑穴、坐牢、监禁和通缉分别有资格要求。后台权限另按正站长身份和管理名单判断。

「搜索与分享」面板位于正站长设置。具备后台权限的账号均可调用该功能的查询、保存和重置接口。

### 对外访问

同机反代时可让程序继续监听 `127.0.0.1:8080`。以下示例放在 Nginx 的 `http` 块里，将 `jh.example.com` 换成对外域名。开 HTTPS 时，在 HTTPS 站点沿用相同的代理设置。`Host` 与原始协议头用于校验绑定的外部地址，`Upgrade` 与 `Connection` 用于聊天室 WebSocket 连接。[Nginx WebSocket 代理文档](https://nginx.org/en/docs/http/websocket.html)

```nginx
map $http_upgrade $jh_connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name jh.example.com;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $jh_connection_upgrade;
    }
}
```

Nginx 直接接收玩家连接时，`proxy_set_header X-Real-IP $remote_addr;` 会用玩家的来源地址覆盖请求中的同名头。江湖通过 `trusted_proxies` 核对实际连接到应用的代理地址，再采信它传来的玩家 IP，供登录记录、限流和封禁使用。同机代理可保留默认信任的 `127.0.0.1` 和 `::1`。

**异机反代。** 假设 Nginx 从 `10.0.0.5` 连接地址为 `10.0.0.10` 的应用服务器。在应用的 `conf/config.toml` 中调整已有的 `[server]` 段，把 Nginx 上游改为 `proxy_pass http://10.0.0.10:8080;`。在应用服务器的防火墙仅向该代理开放应用端口，重启江湖程序并重新加载 Nginx。

```toml
[server]
host = "10.0.0.10"
port = 8080
trusted_proxies = ["10.0.0.5"]
```

例如玩家 `203.0.113.8` 经这台 Nginx 入站，江湖按 `203.0.113.8` 记录登录和限流。若把代理列表设为空 `[]`，`X-Real-IP` 头仍随请求到达，江湖按 TCP 对端 `10.0.0.5` 记来路，经过该代理的玩家共用同一 IP 的限流额度。

**直接访问。** 将 `server.host` 改为对外可达的网卡地址，或用 `0.0.0.0` 监听所有 IPv4 网卡。可在 `[server]` 显式设置 `trusted_proxies = []`，让程序直接取 TCP 对端 IP。按需放行 `server.port` 并重启程序，再通过站点地址访问。

### 数据与备份

SQLite 默认启用 WAL。停服备份时，等使用该数据库的程序退出后复制完整的数据目录（默认 `data/`）。运行中可使用 SQLite CLI 的 `.backup` 生成独立快照，或由有后台权限的账号调用 `POST /api/admin/backup`，默认生成备份至 `data/backups/`。另行保存 `conf/config.toml` 及改过的模板、静态资源，定期在隔离实例上试恢复。[SQLite 在线备份说明](https://www.sqlite.org/backup.html)

后台「江湖数据初始化」会清理玩家等运营数据。需要开新服时优先用独立目录和数据库，保留原站数据备份。

## 经典 ASP 版与 Go 版江湖

旧版玩法以太阳光江湖 v10.0 和慧明江湖 v10.0 商业版这两份经典 ASP 样本为例。

| 比较项 | 经典 ASP 版江湖 | Go 版江湖 |
| --- | --- | --- |
| 运行环境 | 常见部署是在 Windows 的 IIS 中启用经典 ASP 模块。 | 用自带的 HTTP 服务接收请求，可在 Windows 或 Linux 上运行，可按需接 HTTPS 反向代理。 |
| 聊天消息 | 隐藏帧从应用消息缓冲读取数据，收到响应后约 6 秒发起下次轮询。 | 聊天窗口保持 WebSocket 长连接，普通公聊消息由服务端推送给同房连接。 |
| 程序设置与授权 | 两份随包配置的全站在线门槛均为 200 人，后台新增或编辑房间时可将单房人数上限设在 2–500 人。 | 房间可分别设置人数和准入条件。成品的全站准入额度见[授权与服务](#授权与服务)。 |

IIS 用 ASP 工作线程数量约束同时执行的请求，用请求队列长度约束等待处理的请求。在线玩家数、正在处理的请求数和应用准入额度各有自己的计量方式。[微软 IIS 经典 ASP 请求限制](https://learn.microsoft.com/en-us/iis/configuration/system.webserver/asp/limits)

**经典 ASP 没有 300 人或 1,000 人在线这样的通用上限。** 在足以放行该规模的应用配置下，能否稳定游玩要看服务器配置和实际负载，包括请求频率、处理耗时与存储压力。目前缺少相同硬件、相同操作模型的对照压测数据，旧样本的程序设置和 Go 版授权额度只能说明各自的准入条件。

### 服务器配置参考

下表以相同硬件作为两版的单机试配起点。经典 ASP 使用 Windows Server 并启用 IIS 的经典 ASP 模块，江湖 Go 版可使用 Windows 或 Linux。[微软 IIS 部署说明](https://learn.microsoft.com/en-us/iis/application-frameworks/running-classic-asp-applications-on-iis-7-and-iis-8/scenario-build-a-classic-asp-website-on-iis)

| 计划同时在线 | 经典 ASP 版江湖 | Go 版江湖 |
| --- | --- | --- |
| 20、50 或 100 人 | 2 vCPU、4 GB 内存、本地 SSD | 2 vCPU、4 GB 内存、本地 SSD |
| 300 人 | 4 vCPU、8 GB 内存、本地 SSD | 4 vCPU、8 GB 内存、本地 SSD |
| 1,000 人 | 8 vCPU、16 GB 内存、本地 SSD | 8 vCPU、16 GB 内存、本地 SSD |

按目标规模配好应用准入后再测。旧样本按后台可设的单房上限测试 1,000 人时需要分房，Go 版需要放行目标人数的成品。对照测试使用相同的房间分布和活跃率，模拟发言、在线旁听、存点和交易，逐档核查消息送达和操作的延迟、错误及断线，再按实测调整规格。

## 授权与服务

| 版本 | 授权人数 | 价格 |
| --- | ---: | ---: |
| 免费版 | 20 人 | ¥0 |
| 体验版 | 50 人 | ¥199 |
| 标准版 | 100 人 | ¥399 |
| 进阶版 | 200 人 | ¥699 |
| 专业版 | 500 人 | ¥1,299 |
| 旗舰版 | 无编译时人数上限 | ¥1,999 |

各版本提供相同的游戏玩法。人数档位表示成品的准入额度，选档时可结合自己的站点配置和实测结果。旗舰版的运行准入仍由 `cache.max_online` 配置控制。有地址绑定的成品按约定的域名或 IP 加外部端口授权。

各版本均提供使用文档、部署指导、首年免费问题修复及首年免费功能升级。需要远程协助上线时收取部署服务费。相邻档位可补差价升级，任意档位也可补差价升级至旗舰版。

| 次年起的服务 | 年费 |
| --- | ---: |
| 问题修复 | 版本售价的 30% |
| 功能版本升级 | 版本售价的 30% |
| 修复与升级套餐 | 版本售价的 50% |

续费可按需选择，到期后可以继续运行已交付版本。购买、换绑、部署协助与功能定制请联系项目作者。[作者公开资料](https://github.com/yuwenlong)

## 常见问题

- **端口被占用。** 更换 `conf/config.toml` 的 `server.port` 并重启。使用反代时同步更改上游地址。
- **访问返回 403。** 全站访问均失败且使用绑定版时，核对对外访问的域名或 IP、端口和反代传递的 `Host` 与协议。部分站内页面需要满足角色资格，按页面提示核对权限。
- **忘记站长密码。** 若设过第二密码，可在登录页点「取回密码」，输入用户名和第二密码，凭临时密码登录后按提示设置新密码。需要协助时联系项目作者。[作者公开资料](https://github.com/yuwenlong)
- **调整界面。** 样式、脚本和图片在 `static/` 中，改后刷新页面，若有缓存则强制刷新。修改 `templates/` 中的 HTML 后重启程序。
- **同一台机器开多个站。** 为每个进程准备独立工作目录、端口和数据库路径。
