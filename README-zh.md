# 安全看板迁移指南

[English edition](README.md)

### 引言 

这是一个vibe coding项目，完全*黑盒开发*，助手是MuseAI和Codex。看板管两件事：网站安全（攻击、封禁）和主机安全（登录、密钥）。

#### 演示地址

[https://kkii.site/dashboard](https://kkii.site/dashboard)

#### Github仓库地址

[https://github.com/sunorz/security-dashboard](https://github.com/sunorz/security-dashboard)

### 新机部署

1. 这个仓库里有什么

```
security-dashboard/
├── README.md                          # 本指南（英文版），与 README-zh.md 内容相同
├── README-zh.md                       # 本指南
├── dashboard-init.py.template               # 生成器模板（看板的核心）→ dashboard-init.py
├── push-host-data.py.template               # host 2 推送脚本模板 → push-host-data.py
├── refresh-security-data.py.template  # 30 分钟刷新脚本模板 → refresh-security-data.py
├── dashboard.cron.template            # 两个定时任务模板 → 装进 cron
├── nginx-dashboard.conf.template      # nginx 配置模板：封禁名单 include + 看板站点 server 段
├── index.html.template                # 看板页面模板 → __BOARDDIR__ 里的 index.html
├── .dashboard-rules.json.template     # 规则文件模板 → __RULESFILE__ 的 .dashboard-rules.json
└── assets/                            # 看板图片（6 张：金鱼、空缸红叉、奖牌）→ __BOARDDIR__
    ├── fish-sprite.webp
    ├── fish-zero.webp
    ├── ie-redx.png
    ├── medal-gold.png
    ├── medal-silver.png
    └── medal-bronze.png
```

模板里的占位符按第 3 节的表填成新主机的真实值（可选的按表里说的留或删）。填完之前这些文件都不能直接跑。模板里没有任何真实密码和真实路径，可以放心放着。

状态文件（`.autoban-state.json`、`.autoban-7d.json`、`.dashboard-resolutions.json`）不在这个目录里：全新部署时它们会自动重建（见第 8 节）；从旧主机迁移时再从旧主机拷过来。看板页 `index.html`本身就是这个目录里的 `index.html.template`（见第 5 节第 3 步）。图片已在 `assets/` 里，不用从别处拷。

注意：`dashboard-init.py.template` 是旧主机 `dashboard-init.py` 在某一时刻的快照。如果生成器后来改了，要重新生成本模板（或直接拷新版 `dashboard-init.py`， 按第 3 节的表把路径常量改掉）。

2. 架构速览

```
nginx 访问日志（每站点一个 <site>.log）──┐
SSH 日志（/var/log/secure 或 auth.log）──┼─→ dashboard-init.py ─→ s-<key>.json ─→ index.html（静态页）
fail2ban 日志（可选）───────────────┘         │                 │
                                              ├─→ nginx blocklist.conf（autoban，改完自己 nginx -t 再 reload）
                                              └─→ 日报邮件（SMTP，07:00 全量时发）
```

- `index.html` 是纯静态页，凭 `?key=` 读 `s-<key>.json`。没有 key 或 key 不对时显示演示数据；`?key=0` 显示出错页。
- `dashboard-init.py` 是生成器，只用 Python 标准库（Python 3.6+ 都能跑）。直接跑它就是 07:00 全量：换 key、重新生成数据、发日报邮件。
- `refresh-security-data.py` 每 30 分钟跑一次，只刷新 `s-<key>.json`，不换 key、不发邮件。

3. 占位符表

填模板时按这个表换。占位符按所在文件分组。**必填**是程序必须有真实值。**可选**是可能没有——但留法看文件：Python 模板（`dashboard-init.py`、`push-host-data.py`）里直接留着不填，程序照样跑，那一项只是永远匹配不上（网段占位符不填会退到一个不承载真实流量的文档网段）；JSON 规则文件（`.dashboard-rules.json`）里要把那一条从列表里删掉——占位符留在 JSON 里会校验失败，看板变未知页。没有的值别凭空编一个。

#### 安全看板生成脚本

**dashboard-init.py.template**（此文件部署在要展示安全看板的主机`host1`上）

| 占位符 | 是什么 | 必填？ | 新主机填什么 |
|---|---|---|---|
| `__BOARDDIR__` | 看板目录（放 `index.html` 和 `s-<key>.json` 的地方） | 必填 | 如 `/www/wwwroot/example.com/dashboard` |
| `__LOGDIR__` | nginx 访问日志目录 | 必填 | 新主机放站点日志的目录；每个站点一个 `<site>.log`，不要 `.error.log` |
| `__RULESFILE__` | 判定规则文件 | 必填 | 规则文件的实际路径（建议放 root 家目录或同级位置） |
| `__BLOCKLIST__` | nginx 封禁名单（生成器这边看到的） | 必填 | blocklist.conf 的路径（下面 nginx 配置里是同一个占位符，填一次就行） |
| `__HOST2FILE__` | 另一台主机的推送数据 | 可选 | 还监控第二台主机时才填：推送文件在本机的路径，如 `/home/<接收账号>/host-host2.json`。只监控本机时，按第 3 节“可选与可扩展的项”里主机那一条把 host 2 的行注释掉 |
| `__RECEIVER__` | host 1 上接收账号的用户名 | 可选 | host 2 推送数据时用的 SSH 用户（接收账号）。只在多主机推送时需要；只监控一台主机时留着 |
| `__HOSTSTATE__` | 主机安全状态 | 必填 | 实际路径（建议跟生成器放一起）；全新部署时会重建（见第 8 节） |
| `__IPBASELINE__` | 主机 IP 基线 | 必填 | 同上（全新部署时会重建，见第 8 节） |
| `__KEYBASELINE__` | 常用密钥归属地基线 | 必填 | 同上（全新部署时会重建，见第 8 节） |
| `__RESOLUTIONS__` | 已处理事件登记 | 必填 | 实际路径（建议跟生成器放一起） |
| `__BANSTATE__` | 封禁记录 | 必填 | 实际路径（建议跟生成器放一起） |
| `__BAN7D__` | 7 天封禁计数 | 必填 | 同上 |
| `__MAILHOST__` | 邮件服务器地址 | 必填 | 日报邮件的 SMTP 服务器（模板默认465，换别的邮箱服务商时改这里） |
| `__MAILFROM__` | 发件邮箱 | 必填 | 新主机发日报邮件用的邮箱（SMTP 账号） |
| `__MAILTO__` | 收件邮箱 | 必填 | 接收日报邮件的邮箱 |
| `__MAILPASS__` | 发件邮箱密码 | 必填 | 发件邮箱的密码，不要外泄 |
| `__IMAPHOST__` | IMAP 服务器地址 | 可选 | 你的邮箱服务商的 IMAP 地址；生成器用它把已发的日报存进“已发送”。不用这功能时留着 |
| `__SENTFOLDER__` | 已发送文件夹名 | 可选 | 你的邮箱“已发送”文件夹的 IMAP 名（如 `Sent`；中文名填 UTF-7 编码）。不用这功能时留着 |
| `__OWNER__` | 所有者名字 | 必填 | 你的名字；看板页脚 © 署名用它，生成器也用它认出你自己的 SSH 钥匙（钥匙注释里带这个词的归到所有者）。 |
| `__TAG_A__` | 行李牌代码 a | 必填 | 所有者牌子的简称（2–3 个大写字母）；浅色黄 `#ffcc00`。 |
| `__TAG_B__` | 行李牌代码 b | 可选 | 第二个人牌子的简称（2–3 个大写字母）；浅色蓝 `#0071eb`。只有别人用自己的钥匙登录时才需要；没有这种来源时这个牌子不会出现，留着或随便填个代码都行。 |
| `__TAG_C__` | 行李牌代码 c | 可选 | 第三个人牌子的简称（2–3 个大写字母）；浅色品红 `#eb002f`。同上。 |
| `__TAG_D__` | 行李牌代码 d | 可选 | 自动拉取/备份账号牌子的简称（2–3 个大写字母）；浅色薄荷 `#00c7be`。只有这种账号登录时才需要；没有时这个牌子不会出现。 |
| `__TAG_E__` | 行李牌代码 e | 可选 | 局域网牌子的简称（2–3 个大写字母）；浅色绿 `#34c759`。只有局域网登录时才需要；没有时这个牌子不会出现。 |
| `__TAG_F__` | 行李牌代码 f | 必填 | 无法归属的登录牌子的简称（2–3 个大写字母）；浅色红 `#eb1000`。 |
| `__PUBLICIP__` | 本机公网 IP | 必填 | 本机自己的公网 IP（单个地址）；面板/SSH 有时会记下本机自己从公网 IP 登录，那不是陌生人 |
| `__EGRESS1__` | 助手出口网段 1 | 可选 | 助手工具出口的网段（CIDR）；有多个按顺序填，`__EGRESS2__` 同理。没有助手工具连这台主机时两个都留着 |
| `__EGRESS2__` | 助手出口网段 2 | 可选 | 同上 |
| `__LANNET__` | 局域网网段 | 可选 | 你的局域网网段（CIDR），永不封禁的安全底线。这台主机没有局域网时留着 |
| `__LANPREFIX__` | 局域网 IP 前缀 | 可选 | 你的局域网 IP 前缀（如 `10.20.`），生成器用它识别内网 IP、不做归属地查询。这台主机没有局域网时留着 |
| `__MESH1__` | 组网 1 的网段 | 可选 | 组网 1 的网段（CIDR）。不用组网时留着 |
| `__MESH2__` | 组网 2 的网段 | 可选 | 组网 2 的网段（CIDR）。不用组网时留着 |
| `__AGENTIP1__` | 助手 A 的组网 IP | 可选 | 助手 A 节点的组网 IP；把它发来的 SSH 登录归到 "agent_a" 密钥标记。没有这个节点时留着 |
| `__AGENTIP2__` | 助手 B 的组网 IP | 可选 | 助手 B 节点的组网 IP；把它发来的 SSH 登录归到 "agent_b" 密钥标记。没有这个节点时留着 |

#### 其他机器主机安全推送脚本

**push-host-data.py.template**（放置在`host2`）

| 占位符 | 是什么 | 必填？ | 新主机填什么 |
|---|---|---|---|
| `__PUSHKEY__` | 推送主机数据的 SSH 密钥 | 必填 | host 2 上能 scp 到看板主机（host 1）的私钥；对应的公钥放到 host 1 的接收账号里 |
| `__SSHPORT__` | SSH 端口 | 必填 | 看板主机（host 1）的 SSH 端口 |
| `__PUSHDEST__` | 推送目的地 | 必填 | host 2 推送数据的位置：`user@host1主机:文件名`（scp 到 host 1 的接收账号家目录） |
| `__RECEIVER__` | host 1 上接收账号的用户名 | 可选 | 同上；只监控一台主机时留着 |
| `__LANNET__` | 局域网网段 | 可选 | 同上；host 2 没有局域网时留着 |
| `__LANPREFIX__` | 局域网 IP 前缀 | 可选 | 同上 |
| `__MESH1__` | 组网 1 的网段 | 可选 | 不用组网时留着 |
| `__MESH2__` | 组网 2 的网段 | 可选 | 不用组网时留着 |
| `__AGENTIP1__` | 助手 A 的组网 IP | 可选 | 没有这个节点时留着 |
| `__AGENTIP2__` | 助手 B 的组网 IP | 可选 | 没有这个节点时留着 |

#### 负责定时轮换看板数据的脚本

**refresh-security-data.py.template** （此文件部署在要展示安全看板的主机`host1`上）

| 占位符 | 是什么 | 必填？ | 新主机填什么 |
|---|---|---|---|
| `__BOARDDIR__` | 看板目录 | 必填 | 同上 |
| `__GENPATH__` | 生成器路径 | 必填 | 新主机上 `dashboard-init.py` 的实际路径，如 `/root/dashboard-init.py` |
| `__REFRESHPATH__` | 本脚本的路径 | 必填 | 新主机上 `refresh-security-data.py` 的实际路径 |

#### 定时任务

**dashboard.cron.template** （此文件部署在要展示安全看板的主机`host1`上）

| 占位符 | 是什么 | 必填？ | 新主机填什么 |
|---|---|---|---|
| `__LOCALDIR__` | 生成器所在目录 | 必填 | 新主机上放 `dashboard-init.py` 的目录，如 `/root` |
| `__REFRESHPATH__` | 30 分钟刷新脚本路径 | 必填 | 同上 |
| `__REFRESHLOG__` | 30 分钟刷新的日志 | 必填 | 任意可写路径 |
| `__DAILYLOG__` | 07:00 全量的日志 | 必填 | 任意可写路径 |

#### 看板设置文件

**nginx-dashboard.conf.template** （此文件部署在要展示安全看板的主机`host1`上）

| 占位符 | 是什么 | 必填？ | 新主机填什么 |
|---|---|---|---|
| `__BLOCKLIST__` | nginx 封禁名单（nginx 这边看到的） | 必填 | blocklist.conf 的路径（上面生成器里是同一个占位符，填一次就行） |
| `__DOMAIN__` | 看板域名 | 必填 | 新主机的看板域名，如 `example.com` |
| `__SITEROOT__` | 看板所在站点的根目录 | 必填 | 新主机该站点的根目录（dashboard 是其下的子目录） |

#### 网段白名单

**.dashboard-rules.json.template** （此文件部署在要展示安全看板的主机`host1`上）

| 占位符 | 是什么 | 必填？ | 新主机填什么 |
|---|---|---|---|
| `__LANNET__` | 局域网网段 | 可选 | 和生成器里填同一个值；这台主机没有局域网时，把这一条从 JSON 列表里删掉——不要把占位符留在 JSON 里（会校验失败，看板变未知页） |
| `__EGRESS1__` | 助手出口网段 1 | 可选 | 和生成器里填同一个值；没有助手工具连这台主机时，把 `__EGRESS1__` 和 `__EGRESS2__` 两条都从 JSON 列表里删掉——不要把占位符留在 JSON 里（会校验失败，看板变未知页） |
| `__EGRESS2__` | 助手出口网段 2 | 可选 | 同上（没有助手工具时两条都删） |
| `__MESH1__` | 组网 1 的网段 | 可选 | 不用组网时，把这一条从 JSON 列表里删掉——不要把占位符留在 JSON 里（会校验失败，看板变未知页） |
| `__MESH2__` | 组网 2 的网段 | 可选 | 和生成器里填同一个值；不用组网 2 时，把这一条从 JSON 列表里删掉——不要把占位符留在 JSON 里（会校验失败，看板变未知页） |

#### 可选与可扩展的项

有些功能是可选的。没有某个功能，就把下面列出的行注释掉——程序照样跑。（JSON 规则文件里没有注释，删掉那一条就行，见第 3 节网段白名单。）

- **助手。**模板自带两个助手位置（`__AGENTIP1__`、`__AGENTIP2__`）。可以没有、一个、两个，也可以更多。没有助手时，把两个脚本 `_key_src_class` 里的两条 `if ip == "__AGENTIP1__": return "agent_a"` / `if ip == "__AGENTIP2__": return "agent_b"` 分支注释掉（每条分支是 `if` 行加 `return` 行），再把 `push-host-data.py` 的 `_HOST_KNOWN_IPS` 里的两个助手 IP 删掉。要加第三个助手，给它一个组网 IP 占位符，加到 `push-host-data.py` 的 `_HOST_KNOWN_IPS` 里，在两个脚本的 `_key_src_class` 里加一条 `if ip == ...: return "agent_c"` 分支，在两个脚本的 `_resolve_key_letters` 里加一条 `agent_c` 分支（跟 `agent_a` / `agent_b` 的分支并列），再给它一个行李牌（见下）。
- **出口网段。**`__EGRESS1__`、`__EGRESS2__` 在生成器里是一个列表（`_HOST_KNOWN_NETS`），在规则文件里也是一个列表（`exclude_nets`）。网段再多就往两个列表里加；没有助手工具时，Python 那边留着就行，规则文件里的条目删掉。（注意：`push-host-data.py` 里有个同名的 `_HOST_KNOWN_NETS`，但那里指的是局域网，不是出口网段，别改错。）
- **组网。**组网 1 是一个网段（`__MESH1__`）；组网 2 本来就是列表（`_HOST_MESH2_NETS`），可以放好几个网段。要加组网 3，得新加一个网段常量，在两个脚本的显示归类 elif 链里加一条分支，再加一个 `"Mesh 3"` 显示名（跟写死的 `"Mesh 1"` / `"Mesh 2"` 并列）。
- **主机。**看板显示主机 1 和主机 2。只一台主机也可以——注释掉三处：生成器里 `_host2_data = _read_host2()` 这一行和它下面 `if _host2_data is not None: hosts["host2"] = _host2_data` 两行；`_compute_grades` 里的 `"host2": _grade_host("host2", hosts.get("host2"), now),` 这一行；`index.html.template` 里的 `(window.__SAMPLE__ ? '' : hostSection('host2', hosts.host2, ...));` 这一行，并把上一行末尾的 `+` 去掉。（只注释掉 `_read_host2` 调用是不够的：评级里还有 host2 一项，看板会永久挂一个不存在的主机 2，C 级。）要加第三台主机得改代码：加一个 `_read_host3()` 这样的读取函数，在主流程里加 `hosts["host3"] = _read_host3()`，在 `_compute_grades` 里加 `host3` 一项，在 `index.html.template` 里加一个 `hostSection('host3', ...)` 调用，再在 `_grade_host_impl` 里给 host3 加一条分支（host2 那条分支写的是“先确认推送是否正常”，把条件改成 `key in ("host2", "host3")` 即可）。
- **行李牌。**六个位置（`__TAG_A__`–`__TAG_F__`），中间四个可选。要加第七个牌子，得新加一个占位符、两对 `--tag-...-bg`/`-ink` 颜色变量（浅色一组、深色一组）、一个 `.who.c-...` 类、`index.html.template` 里一个 `WHO_CLS` 条目、在 `_resolve_key_letters` 里加一条分支；如果新牌子属于一个新来源，还要在 `_key_src_class` 里加来源分支。
- **站点。**没有数量上限：看板显示 nginx 日志里的每一个站点；在 `index.html.template` 的 `SITE_DOTS`/`SITE_LABELS` 里加域名，就能给它配色和起短名。
- **局域网。**只有你从局域网登录时才用。局域网占位符（`__LANNET__`、`__LANPREFIX__`）和局域网牌子（`__TAG_E__`）是给“自己的 SSH 登录来自局域网”的部署者准备的。如果你从别处登录（直接走公网，或者只走组网），就留空：局域网牌子自然不会出现，永不封禁的底线仍由规则文件里的私有网段兜着。按你实际怎么登录来定。

### index.html.template

除行李牌代码与页脚署名（见占位表）外，本文件唯一的占位符是 `__SAMPLE__`（演示数据），不用改：演示用的是 `example.com` 系列假数据和随机私有 IP，不含真实地址。

### 写死的路径（不是占位符）

下面这些路径是直接写在模板里的，不是占位符。只有主机情况不一样时 才去文件里改：

- SSH 日志：两个脚本都读 `/var/log/secure`（RHEL 系）。Debian/Ubuntu 上把两处都改成 `/var/log/auth.log`。
- 面板登录库：生成器读 `/www/server/panel/data/db/log.db`（宝塔）。没有宝塔 时代码能容忍缺失，面板登录那栏会是空的。
- nginx 可执行文件：生成器调 `/www/server/nginx/sbin/nginx`。nginx 在别处 时改 `_NGINX_BIN`。

邮件服务器端口不用改，模板里已经是现成的（465）。换用别的邮箱服务商时，再改模板里的 `SMTP_SERVER` / `SMTP_PORT` / `IMAP_SERVER` / `IMAP_SENT_FOLDER`。

### index.html.template 里要改的地方

模板里的站点和主机名都是示例，部署时按下面改成自己的：

- `SITE_DOTS`（站点颜色表）：把 `example.com`、`shop.example.com`、`api.example.com`、`blog.example.com`、`docs.example.com`、`support.example.com` 换成自己要监控的站点域名，颜色可留着或自己改。
- `SITE_LABELS`（站点短名表）：把 `api.example.com`、`docs.example.com` 换成自己站点的域名和短名。 两表里还有 `blog-cms`、`story-cms` 两项，没有这类站点就删掉。
- 主机名：模板里主机显示名是 `Host 1` 和 `Host 2`（`hostSection` 里的 `var name`）。改成自己的主机名，不要用真实主机名以外的信息（如 IP）。
- 行李牌：每个登录来源有一块彩色行李牌，上面是简称（`__TAG_A__` 到 `__TAG_F__`）。六个位置是通用的：`__TAG_A__` 是所有者，`__TAG_F__` 是无法归属的登录，中间四个给其他登录来源（别的人、自动账号、局域网）。没有某类来源时对应的牌子根本不会出现，留着占位符或随便填个代码都行。配色是 Apple 塑料质感（iOS 糖果色）：浅色黄 `#ffcc00`、蓝 `#0071eb`、品红 `#eb002f`、薄荷 `#00c7be`、绿 `#34c759`、红 `#eb1000`；深色同色相低饱和。简称改占位表里的值；想换配色改 `--tag-*-bg` 那几个变量。
- 演示数据不用改：模板里的演示（`__SAMPLE__`）用的是 `example.com` 系列假数据和随机私有 IP，不含真实地址。

### 监控多个站点

看板显示的是 nginx 访问日志里出现过的所有站点（见 `__LOGDIR__`），生成器里没有要配的站点列表。想给某个站点配颜色和短名，把它的域名加到 `index.html.template` 的 `SITE_DOTS` / `SITE_LABELS` 里。 生成器里也用 `example.com` 和 `blog.example.com` 当示例域名（主站 cgi-bin、博客分类/标签页的判定规则）；这些规则适用于你的站点时，把它们换成自己的域名。

4. 新主机先决条件

- Python 3（3.6+ 都行；代码是按 3.6 写的，新版 Python 也能跑）。
- nginx（或任何能 serving 静态文件的 web 服务器）+ 一个看板域名。
- nginx 访问日志：每个站点一个文件，命名 `<site>.log`（站点名就是 文件名去掉 `.log`），放在 `__LOGDIR__` 里。日志格式必须是 nginx combined（`_LOG_RE` 要的字段：IP、时间、方法、路径、状态码、 大小、UA）。如果新主机的日志格式不一样，要改生成器里的 `_LOG_RE`。
- SSH 日志（主机安全栏要用）：脚本读 `/var/log/secure`（见下面“写死的路径”一节）。
- fail2ban（可选）：没有它主机栏的 fail2ban 统计就是 0，不影响其他。
- 生成器和刷新脚本要以能读日志、能写看板目录和 blocklist 的身份跑 （旧主机上是 root 跑 cron）。

5. 部署步骤（按顺序）

全新主机上按下面一步步走。

1. 新主机装好 Python 3、nginx，按第 4 节配好 vhost 和日志格式。
2. 从这个目录把模板拷到新主机，填好第 3 节的占位符，去掉 `.template` 后缀：
   - `dashboard-init.py.template` → `__LOCALDIR__` 当 `dashboard-init.py` （如 `/root/dashboard-init.py`）
   - `refresh-security-data.py.template` → `__REFRESHPATH__`
   - `dashboard.cron.template` 的两行 → root 的 crontab（`crontab -e`）
   - `nginx-dashboard.conf.template` 的两段 → `nginx.conf` 的 http 段 和站点配置
3. 从本目录拷看板页模板 `index.html.template`，按下面 index.html.template 一节改好站点和主机名， 去掉 `.template` 后缀放到 `__BOARDDIR__` 当 `index.html`；再从本目录 `assets/` 拷 6 张图片（`fish-sprite.webp`、`fish-zero.webp`、`ie-redx.png`、 `medal-gold.png`、`medal-silver.png`、`medal-bronze.png`）到同一目录。 `s-<key>.json` 不用拷，新主机会自己生成。
4. 配规则文件。从本目录拷 `.dashboard-rules.json.template`，填好里面的占位符（`__LANNET__`、`__EGRESS1__`、`__EGRESS2__`、`__MESH1__`、`__MESH2__`），去掉 `.template` 后缀放到 `__RULESFILE__` 当 `.dashboard-rules.json`。没有的网段按第 3 节网段白名单小节从列表里删掉，不要留占位符。注意：如果这个文件没配好或坏了， 生成器会写未知看板（这是 2026-11-26 定下的无兜底规则），但封禁不停。 所以先确认规则文件就位再验证。
5. 状态文件：不用拷，生成器会重建（见第 8 节）。
6. nginx 里 include 封禁名单：把模板第 1 段的 `include __BLOCKLIST__;` 行（去掉行首的 `#`，模板里这行是注释掉的）放进 `nginx.conf` 的 `http { }` 里，`nginx -t` 通过后 reload。
7. 手动跑一次全量验证：`cd __LOCALDIR__ && python3 dashboard-init.py`， 确认 `__BOARDDIR__` 里生成了新的 `s-<key>.json`，用新 key 的 链接打开看板有数据，并且收到日报邮件。
8. 手动跑一次 30 分钟刷新验证：`__REFRESHPATH__`，确认 `generated_at` 变了。
9. 有第二台主机时接跨主机线（第 9 节）。
10. 观察一个完整统计时段（07:00→22:00），确认评级、封禁、主机三栏 都正常，再切 DNS。

6. 部署后检查清单

- [ ] 新 key 的链接能打开看板，评级、攻击数、攻击者、事件都有数据。
- [ ] `s-<key>.json` 的 `generated_at` 在变（30 分钟刷新在工作）。
- [ ] 07:00 收到日报邮件，邮件里的链接能打开。
- [ ] IP 封禁列表与 nginx `blocklist.conf` 一致。
- [ ] 主机栏有数据；头一两天的陌生登录提示逐个确认后不再出现。
- [ ] 规则文件就位（看板不是未知页）。

### 从旧主机迁移

7. 迁移步骤（从旧主机迁过来）

把看板从旧主机迁到新主机。按第 5 节走，不同的地方如下：

1. 先决条件和模板：跟第 5 节第 1–3 步一样。
2. 规则文件：把旧主机的 `.dashboard-rules.json` 拷到 `__RULESFILE__` （不用这个目录里的 `.dashboard-rules.json.template`）。
3. 状态文件：把旧主机上第 8 节里写着“拷”的那三个拷过来（不用等 生成器重建）。
4. 邮箱密码：把旧主机 `dashboard-init.py` 里的 `SENDER_PASSWORD` 原样 拷进 `__MAILPASS__`，不要重设、不要外泄。
5. nginx、验证跑一遍、跨主机线：跟第 5 节第 6–9 步一样。
6. 观察一个完整统计时段（07:00→22:00），确认评级、封禁、主机三栏 都正常，再切 DNS、停旧主机。旧主机不要停太早。

8. 状态文件：拷哪些、哪些要重建

| 文件 | 处理 | 为什么 |
|---|---|---|
| `.autoban-state.json` | 拷 | 封禁记录；不拷则封禁历史丢失 |
| `.autoban-7d.json` | 拷 | 7 天累计计数；不拷则计数清零，重复攻击者要重新累计到 100 才封 |
| `.dashboard-resolutions.json` | 拷 | 已处理事件登记；不拷则已处理的事件会重新冒出来当“需留意” |
| `.hostsec-state.json` | 不拷，重建 | 机器自身 SSH 状态的基线；新机器的 SSH 主机密钥/指纹不同，直接拷会误报 |
| `.hostsec-ip-baseline.json` | 不拷，重建 | 同上 |
| `usually-key.json` | 不拷，重建 | 常用密钥归属地基线；新主机上跑几次自然重建（旧主机上目前没有这个文件） |
| `.dashboard-init.lock` | 不拷 | 锁文件，新主机会自己建 |
| `s-<key>.json` | 不拷 | 每次只留一个，轮换时删掉；新主机会自己生成 |

主机基线重建期间，头一两天可能出现陌生登录提示，逐个确认即可， 之后就正常了。

9. 两台主机：host 2 怎么把数据推给 host 1

看板跑在 host 1 上，但也可以同时显示第二台主机（host 2）。设计上就是两台主机，第三台要改代码才能加。两台主机跑 **不同的脚本**：host 1 跑 `dashboard-init.py`（生成器），host 2 跑 `push-host-data.py`（一个更小的脚本，只采集 host 2 自己本机的主机安全 数据、推给 host 1）。

**推送是怎么跑的。** host 2 上 root 的 crontab 每天 06:30 跑一次 推送脚本：

```
30 6 * * * /usr/bin/python3 /root/push-host-data.py --push-host >> /root/host-push.log 2>&1
```

`--push-host` 只采集 host 2 本机的主机安全数据（SSH 登录、面板登录、 密钥变动），走接收账号的 SSH 通道 scp 到 host 1 的 `__HOST2FILE__`（如 `/home/<接收账号>/host-host2.json`，在接收 账号的家目录里）。不发邮件。host 1 早上 07:00 生成看板时读这个文件， 把 host 2 那行合并进主机栏。推送日志在 host 2 的 `/root/host-push.log`。 同一个 `--push-host` 在 30 分钟刷新脚本里（第 5 节第 2 步）每 30 分钟 （06:30–22:00）也会跑一次，所以 host 2 的数据全天都保持新鲜。

**新部署时怎么接。** host 2 上拷 `push-host-data.py.template`，把占位符 （网段占位符和推送占位符 `__PUSHKEY__`、`__SSHPORT__`、 `__PUSHDEST__`）填好，再加上面那行 06:30 的 cron。host 1 上把 `__HOST2FILE__` 填成推送文件的路径。只监控一台主机时，推送整个不用接，按第 3 节“可选与可扩展的项”里主机那一条把 host 2 的行注释掉，主机栏就只剩本机。

- **host 2 → 看板主机（30 分钟刷新触发）**：host 2 每 30 分钟远程触发 host 1 刷新。新主机上直接用本地 cron 跑 30 分钟刷新（第 5 节第 2 步） 即可，不必再走 host 2 远程触发。

10. 迁移后检查清单

- [ ] 新 key 的链接能打开看板，评级、攻击数、攻击者、事件都有数据。
- [ ] `s-<key>.json` 的 `generated_at` 在变（30 分钟刷新在工作）。
- [ ] 07:00 收到日报邮件，邮件里的链接能打开。
- [ ] IP 封禁列表与 nginx `blocklist.conf` 一致。
- [ ] 主机栏有数据；头一两天的陌生登录提示逐个确认后不再出现。
- [ ] 规则文件就位（看板不是未知页）。

11. 注意事项

- key 每天 07:00 轮换，旧 key 的链接轮换后打不开（会显示演示数据）， 这是正常的；日报邮件里的链接每天都是新的。
- `s-<key>.json` 每次只留一个，旧的轮换时删掉，不要手动去删/拷它。
- nginx 444 保持原样，不要改成 403（2026-11-26 已定）；444 的探测 会继续算事件，结论是未得手。
- 规则文件丢了或坏了时看板显示未知，但封禁不停（只停 7 天计数 更新），主机评级也不受影响。
- 模板是快照：`dashboard-init.py` 改了之后要重新生成模板（或直接拷新版 再改路径常量），不要拿旧模板去套新版生成器。
