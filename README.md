# enableMacosAI：在国行 Mac（macOS 27）上恢复 Apple 智能资格

让国行 Mac 用上完整的 Apple 智能和新 Siri（Siri AI）。

国行 Mac 的设备区域码是 `CH/A`，过不了 Apple 智能的地区检查。本项目用一个极简的内核扩展（kext）把区域码改成美版 `LL/A`，整个系统就会把它当成美版机型。

- **第一次安装**：依次看[安装前先了解](#安装前先了解)、[前置条件](#前置条件)、[安装](#安装)
- **装过但失效了**：直接看[故障排查](#故障排查)
- **想要中文界面**：看[中文界面](#中文界面)

## 当前状态

已在 macOS 27.4 Beta（26D5036l）、Mac15,9 / M3 Max 上实测：kext 正常加载，Apple 智能资格已通过，端侧模型和云端功能（PCC）均可用。

## 安装前先了解

- **适合谁**：Apple Silicon 的国行 Mac。在「系统信息 → 硬件」里看型号编号，以 `CH/A` 结尾就是国行。
- **谁不需要**：港版（`ZP/A`）等非国行机型本身就有资格。在大陆用不了多半是网络问题，看 [PCC 云端功能报错](#pcc-云端功能报错)。
- **和官方国行版的区别**：macOS 27.3 起，Apple 为国行机提供了[国行版 Apple 智能](https://support.apple.com/zh-cn/127035)，可以接入千问，但没有新 Siri。
- **只解决资格，不解决网络**：Siri 联网回答、图乐园这类云端功能，还要看你的网络和 Apple 服务端。

> [!WARNING]
> **代价**：要放宽系统安全设置（关闭 kext 签名检查，启动策略变为 Permissive）。之后为 iPhone / iPad 设计的 App 在这台 Mac 上**打不开**（[#111](https://github.com/SkyBlue997/enableMacosAI/issues/111)），目前没有两全的办法。

## 前置条件

安装之前，先把下面三条都设置好。

### 1. 允许第三方内核扩展

这一条在恢复模式里做，**顺序不能反**（[#79](https://github.com/SkyBlue997/enableMacosAI/issues/79)）：

1. 关机，长按电源键直到出现启动选项，点「选项 → 继续」，按提示选账户、输密码。
2. 在菜单栏选「实用工具 → 启动安全性实用工具」，选中当前系统，点「安全策略」，选「降低安全性」，勾选「允许用户管理来自被认可开发者的内核扩展」。
3. 先别重启。在菜单栏选「实用工具 → 终端」，运行 `csrutil enable --without kext`。
4. 重启，回到系统。

几点说明：

- 第 2 步会重置 SIP（系统完整性保护）的设置，所以第 3 步必须放在它后面。
- 系统不接受第 3 步的命令时，再改用 `csrutil disable`。它关掉的保护比本项目需要的多。
- 设置完后，`csrutil status` 里 Kernel Integrity Protections 显示 disabled、启动策略显示 Permissive 而不是 Reduced，都是正常现象。

### 2. 账户地区不能是国区

- **媒体与购买项目**：必须是支持 Apple 智能的地区，比如美国、日本。在「系统设置 → 顶部你的名字 → 媒体与购买项目 → 管理 → 国家/地区」里修改。
- **iCloud 账户**：想用新 Siri，iCloud 账户本身也不能是国区，只改「媒体与购买项目」不够（[#134](https://github.com/SkyBlue997/enableMacosAI/issues/134)、[#141](https://github.com/SkyBlue997/enableMacosAI/issues/141)）。

### 3. 系统语言和 Siri 语言要一致

**系统语言、Siri 语言、Siri 声音三项必须是同一地区**。同一 Apple 账户的 iPhone 也要一起改，否则新 Siri 可能开启后又[反复失效](#新-siri-反复失效退回旧版)。

新 Siri 目前支持 10 种语言（[Apple 公告](https://www.apple.com/hk/newsroom/2026/12/siri-ai-is-available-today/)），**不支持简体中文**：

| 系统版本 | 支持的语言 |
|---|---|
| 27.0 起 | 英文 |
| 27.2 起 | 法文、日文、韩文、葡萄牙文、西班牙文 |
| 27.3 起 | 繁体中文、挪威文、土耳其文、越南文 |

想用中文的话，具体怎么设置见[中文界面](#中文界面)。

## 安装

### 第 1 步：下载并运行脚本

```bash
git clone https://github.com/SkyBlue997/enableMacosAI.git
cd enableMacosAI
sudo ./install.sh
```

不用 git 的话，在 GitHub 页面点「Code → Download ZIP」，解压后在项目目录里运行最后一条命令。

脚本会先检查系统设置，再安装 kext 并配置开机自动加载。有哪一项不满足，它会直接告诉你怎么处理。

### 第 2 步：批准 kext 并重启

第一次安装时，系统会拦住 kext，需要手动批准：

1. 打开「系统设置 → 隐私与安全性」，拉到最底部，点「允许 / Allow」。
2. 重启 Mac。第一次可能要重启两次。

如果那里没有「允许」，只有「启用系统扩展… / Enable System Extensions…」按钮，说明[前置条件第 1 条](#1-允许第三方内核扩展)没有设好，需要按顺序重做。

### 第 3 步：确认结果

```bash
sudo ./install.sh status
```

下面四项都对，就说明装好了：

| 项目 | 应该显示 | 含义 |
|---|---|---|
| `region=LL/A` | 是 | 区域码已改成美版 |
| `kext 已加载` | 是 | 内核扩展正在运行 |
| `GREYMATTER` | 4 | Apple 智能资格已通过（2 是没通过） |
| `开机自启` | 已装 | 以后每次开机自动生效 |

有哪一项不对，先重新运行一次 `sudo ./install.sh`，还不行就看[故障排查](#故障排查)。

### 第 4 步：开启新 Siri

打开「系统设置 → Siri」，按提示开启 Siri AI（Beta）。Apple 可能会先让你排队，等候名单由服务端分批放行，和本项目无关。

## 中文界面

新 Siri 支持繁体中文，不支持简体中文。系统语言设成简体，就只能用基础的 Apple 智能。

### 繁体中文（推荐）

需要 macOS 27.3 及以上。在「系统设置」里把下面三项设成同一地区就行，以台湾为例：

| 设置位置 | 选项 |
|---|---|
| 通用 → 语言与地区 → 偏好的语言（排在第一位，标为「主要」） | 繁体中文（台湾） |
| Siri → 语言 | 中文（台湾） |
| Siri → 声音 | 国语 - 台湾 |

### 简体中文（逐 App 汉化）

想保留新 Siri，系统语言就不能设成简体。`perapp-zh/` 换了个做法：系统语言保持英文，只把每个 App 的界面单独设成简体中文，不影响资格。所有改动都有记录，可以一键还原。

```bash
cd perapp-zh
./perapp-zh.sh dry-run       # 只统计，不做任何改动
./perapp-zh.sh all           # 汉化 Finder、Dock、自带 App、小组件和系统设置
./perapp-zh.sh third-party   # 汉化第三方 App（范围大，单独执行）
./perapp-zh.sh status        # 查看当前状态
./perapp-zh.sh revert        # 一键还原
```

**不要**加 `sudo`，它改的是当前用户的设置。更多细节见 [perapp-zh/README.md](perapp-zh/README.md)。

## 日常使用

### 常用命令

都在项目目录里运行：

| 命令 | 用途 |
|---|---|
| `sudo ./install.sh status` | 查看当前状态 |
| `sudo ./install.sh refresh` | 区域已是 `LL/A` 但资格没更新时，重新计算资格 |
| `sudo ./install.sh diagnose` | 生成完整诊断报告，提 issue 时贴这个 |
| `sudo ./install.sh pcc` | 查看云端功能卡在哪一步 |
| `sudo ./install.sh uninstall` | 卸载 |

### 升级与系统更新

- **升级本项目**：用 `git pull` 拉取或重新下载最新代码，再运行一次 `sudo ./install.sh`，不用先卸载。kext 有变化时，脚本会提示你重新批准并重启。
- **macOS 更新后**：Apple 智能可能暂时失效，或变成国行版（千问）。这是因为更新后第一次开机要重建扩展缓存，**再重启一次**通常就恢复（[#113](https://github.com/SkyBlue997/enableMacosAI/issues/113)、[#143](https://github.com/SkyBlue997/enableMacosAI/issues/143)）。

### 卸载

```bash
sudo ./install.sh uninstall
```

卸载后重启。如果区域仍是 `LL/A`，说明系统还在加载缓存里的 kext：进恢复模式，在「启动安全性实用工具」里把安全策略改回「完整安全性」。不打算再装的话，也建议这样改回去。

## 故障排查

先按症状找对应的一节：

| 症状 | 看这里 |
|---|---|
| kext 没加载，或 `region` 不是 `LL/A` | [kext 没加载](#kext-没加载) |
| kext 已加载，但 `GREYMATTER` 是 2 | [GREYMATTER 仍是 2](#greymatter-仍是-2) |
| 重启或恢复 SIP 后，`GREYMATTER` 又变回 2 | [重启或恢复 SIP 后资格又回到 2](#重启或恢复-sip-后资格又回到-2) |
| `status` 提示「资格文件陈旧」 | [资格文件被锁定](#资格文件被锁定) |
| 新 Siri 开启后又变回旧版 | [新 Siri 反复失效、退回旧版](#新-siri-反复失效退回旧版) |
| 更新 macOS 后失效，或变成千问 | [升级与系统更新](#升级与系统更新) |
| Siri 联网回答、图乐园、写作工具语气改写报错 | [PCC 云端功能报错](#pcc-云端功能报错) |
| ChatGPT 扩展不能用 | [已知边界](#已知边界) |

看不出是哪一种，就跑一键诊断：

```bash
sudo ./install.sh diagnose
```

它会把关键状态整理成一段纯文本。**提 issue 时请贴上这段输出**，贴之前先去掉你不想公开的信息。

### kext 没加载

| 现象 | 处理 |
|---|---|
| 脚本提示 kext 签名检查仍开启 | 回恢复模式运行 `csrutil enable --without kext`，不行再用 `csrutil disable` |
| `kmutil load -p` 报 not approved | 还没批准。去「隐私与安全性」点允许，然后重启 |
| 「隐私与安全性」里没有「允许」，只有「启用系统扩展…」 | 启动策略不允许第三方 kext，按[前置条件第 1 条](#1-允许第三方内核扩展)的顺序重做（[#79](https://github.com/SkyBlue997/enableMacosAI/issues/79)、[#105](https://github.com/SkyBlue997/enableMacosAI/issues/105)）。这时诊断报告里是 `3rd Party Kexts Status: Disabled (smb2)`，开机日志里有 `auxiliary extensions not allowed` |
| 批准过，重启后仍没加载 | 再重启一次。诊断报告里只有 `auxp`、没有 `auxi` / `auxr`，就是扩展缓存还没建好。仍不行就看报告里「最近一次开机加载日志」的原始报错 |
| 报 `Authenticating extension failed: Bad code signature` | 运行 `csrutil status`，确认里面是 `Kext Signing: disabled` |
| 以上都不是 | 可能是 macOS 版本太新或太旧，和预编译的 kext 不兼容。按 [BUILD.md](BUILD.md) 从源码重新编译 |

### GREYMATTER 仍是 2

区域只是约 10 个资格条件之一，其他条件不满足也会是 2。

1. 先核对[账户地区](#2-账户地区不能是国区)和[语言](#3-系统语言和-siri-语言要一致)。
2. 还不行就运行 `sudo ./install.sh diagnose`，看「资格 GREYMATTER」一段里哪一项是 `2`。`2` 是不满足，`3` 是满足。个别项是 `2` 不一定有影响，以 `answer` 为准。如果是 `DEVICE_REGION_CODE` 这一项，看[下一节](#重启或恢复-sip-后资格又回到-2)。
3. 改完设置后，运行 `sudo ./install.sh refresh` 重新计算。

### 重启或恢复 SIP 后资格又回到 2

**症状**：`region` 是 `LL/A`，也没有提示文件被锁定，但诊断报告里 `DEVICE_REGION_CODE = 2`。

**原因**：资格服务可能在 kext 生效之前就启动了，一直用着旧的地区结果。旧版脚本在保留 SIP 时刷新会失败，却仍然提示成功（[#92](https://github.com/SkyBlue997/enableMacosAI/issues/92)、[#126](https://github.com/SkyBlue997/enableMacosAI/issues/126)、[#131](https://github.com/SkyBlue997/enableMacosAI/issues/131)）。

**处理**：

- 彻底解决：更新到最新代码，重新运行一次 `sudo ./install.sh`，它会同时换掉旧的开机脚本。
- 只修当前这次开机：运行 `sudo ./install.sh refresh`。

下次重启后看 `/var/log/region-kext.log`，出现 `OK: region=LL/A, GREYMATTER=4` 就是成功了。

<details>
<summary>刷新流程的技术细节</summary>

- `csrutil enable --without kext` 不保证允许 `launchctl kickstart -k system/com.apple.eligibilityd`，它仍可能报 SIP 错误 150。旧版脚本吞掉了这个错误，只凭区域是 `LL/A` 就提示刷新成功。
- 现在的做法是向 `eligibilityd` 发送 `TERM`，等旧进程退出，再发送 `AFLanguageCodeDidChangeDarwinNotification` 把它重新唤醒。这是该服务订阅的启动事件，不会改动你的语言设置。
- 只终止进程不够，它不一定会自己重新启动，这时读到的仍可能是旧结果。先手动终止进程的办法，[#92](https://github.com/SkyBlue997/enableMacosAI/issues/92) 的评论里也提到过。
- 脚本会核对新进程和资格文件是否已更新，最多等 30 秒。超时、通知失败或文件被锁定都会明确报错。
- `modelcatalogd` 和 `modelmanagerd` 会先尝试 `kickstart -k`，被 SIP 拒绝时分别改用 `KILL` 和 `TERM` 结束，再由系统按需启动。`modelcatalogd` 收到 `TERM` 会卡在退出流程，所以只能用 `KILL`。这两个服务刷新失败只会留下提示，不影响资格结果。
- 安装脚本和开机脚本共用这套流程。

</details>

### 资格文件被锁定

**症状**：`status` 提示「资格文件陈旧」，`diagnose` 里列出了带 `uchg` 或 `schg` 的文件。没有列出锁定的文件就不是这个问题，看[上一节](#重启或恢复-sip-后资格又回到-2)。

**原因**：以前的教程会让人用 `chflags uchg` 锁住资格文件。锁住后系统写不进新结果，读到的一直是锁定那天的旧值，可能是 2，也可能是过时的 4。

**处理**：解锁就行，**不需要改权限**。这些文件平时就是只读的（`0444`，`root:_eligibilityd`），系统靠替换文件来更新。在项目目录里运行：

```bash
sudo chflags nouchg,noschg /private/var/db/eligibilityd/* /private/var/db/os_eligibility/eligibility.plist
ls -lO /private/var/db/eligibilityd /private/var/db/os_eligibility   # 不应再有 uchg / schg
sudo ./install.sh refresh
sudo ./install.sh status
```

还有问题时：

- `chflags` 报 `Operation not permitted`：先给「终端」开「完全磁盘访问权限」再试。
- 文件带 `schg` 且仍然解不开：进恢复模式临时运行 `csrutil disable`，解锁后再恢复原来的 SIP 设置（[#20](https://github.com/SkyBlue997/enableMacosAI/issues/20)）。
- 以前改过目录属主：运行 `sudo chown _eligibilityd:_eligibilityd /private/var/db/eligibilityd /private/var/db/os_eligibility` 改回来。

### 新 Siri 反复失效、退回旧版

1. 核对系统语言、Siri 语言、Siri 声音是不是同一地区。
2. 检查 **iPhone**。Siri 语言会在同一 Apple 账户的设备间自动同步，如果 iPhone 的 Siri 选的是简体中文，Mac 可能也会被改回简体，新 Siri 随之失效。把 iPhone「设置 → Siri」里的语言改成和 Mac 一样。
3. 回到 Mac，确认三项没有被改动。

### PCC 云端功能报错

PCC（Private Cloud Compute，私有云计算）是 Apple 智能的云端部分。Siri 联网回答、图乐园、写作工具的语气改写都要用到它，所以**本地功能正常，不代表云端也正常**。

> [!IMPORTANT]
> 报错后不要反复重试，每次失败都可能触发 Apple 限流。

#### 先检查代理

PCC 走的是 Apple 自己的中继，普通的系统 HTTP 代理对它无效。下面是多位用户验证过的设置（[#49](https://github.com/SkyBlue997/enableMacosAI/issues/49)、[#59](https://github.com/SkyBlue997/enableMacosAI/issues/59)、[#80](https://github.com/SkyBlue997/enableMacosAI/issues/80)）：

- 用 **TUN / 增强模式 + 全局**。规则模式要给 Apple 相关域名补规则，全局最省事。Surge 只开增强模式，**不要**开 system proxy（[#59](https://github.com/SkyBlue997/enableMacosAI/issues/59)）。
- 开机联网后**立刻挂上代理**，再登录、再用 AI。
- 节点要快而且稳定，忽快忽慢会表现为时好时坏（[#49](https://github.com/SkyBlue997/enableMacosAI/issues/49)）。
- Apple 服务端的地区限制本身也会变（[#51](https://github.com/SkyBlue997/enableMacosAI/issues/51)），时好时坏不一定是你这边的问题。

#### 再看卡在哪一步

```bash
sudo ./install.sh pcc              # 默认看最近 30 分钟
sudo ./install.sh pcc --since 2h   # 自定义时间范围
```

| 结果 | 意思 | 怎么办 |
|---|---|---|
| `HEALTHY` | 最近一次云端请求成功 | 云端链路正常 |
| `CALLER_TIMEOUT_PCC_LATE` | 云端最终成功了，但 App 已经先超时 | 基础链路是通的，检查证明池和预取 |
| `RATE_LIMITED` | 被 Apple 限流（`32001` / `RetryAfter`） | **停手**，按提示的时间等。没给时间就至少等几个小时 |
| `RELAY_OR_INLINE_TIMEOUT` | 中继或内联证明超时（`NWError 89` / `32057` / `32080`，或内联节点不足 2 个） | 检查代理和网络，等令牌补充后只重试一次 |
| `ATTESTATION_CACHE_MISS` | 本地证明库暂时没有可用节点 | 保持联网，等系统自动补充 |
| `PREFETCH_STALLED` | 后台预取超过 2 分钟，证明池仍是空的 | 卡在中继或服务端，先处理网络，或稍后再试 |
| `NO_RECENT_REQUEST` | 这段时间没有已结束的云端请求 | 用一次联网功能（别带隐私内容），等约 60 秒再运行 |
| `PCC_REQUEST_FAILED` | 请求失败，但不属于以上任何一种 | 先检查代理，再试试下面的重启服务 |

重启 PCC 相关服务，有用户在 27.0.1 上这样恢复过（[#93](https://github.com/SkyBlue997/enableMacosAI/issues/93)）：

```bash
launchctl kickstart -k gui/$(id -u)/com.apple.privatecloudcomputed
launchctl kickstart -k gui/$(id -u)/com.apple.networkserviceproxy
launchctl kickstart -k gui/$(id -u)/com.apple.swtransparencyd
```

#### 其他注意

- **不要删除本地证明库**。它解决不了中继超时，还可能让冷启动更慢。
- 启动参数里不能有 `amfi_get_out_of_my_way`，它会破坏 PCC。安装脚本会检测并移除它，移除后要重启一次。
- 日志里的 `Sandbox: privatecloudcomputed deny ... AppleKeyStoreUserClient` / `AKS Locked` 只能作旁证，成功的请求也可能带有同样的记录。

## 已知边界

- **iPhone / iPad App 打不开**：本项目的 kext 是 ad-hoc 签名，要让它加载，启动策略就只能是 Permissive（[#111](https://github.com/SkyBlue997/enableMacosAI/issues/111)）。
- **云端功能不保证可用**：PCC 还依赖中继令牌、内联证明和 Apple 服务端状态，这些本项目管不到。
- **新 Siri 可能要排队**：等候名单由 Apple 服务端分批放行，和本地改区域无关。
- **新 Siri 不支持简体中文**：可以改用繁体中文，或用 `perapp-zh/` 保留简体界面，见[中文界面](#中文界面)。
- **ChatGPT 扩展**：能不能用由 OpenAI 判断地区，和 Apple 智能资格是两回事。有用户让 ChatGPT 流量走支持地区的节点、改用 TUN 模式或换网络后恢复了（[#97](https://github.com/SkyBlue997/enableMacosAI/issues/97)、[#108](https://github.com/SkyBlue997/enableMacosAI/issues/108)、[#115](https://github.com/SkyBlue997/enableMacosAI/issues/115)）。
- **写作工具在空白内容上调用 ChatGPT 会让 App 崩溃**：这是系统 bug（[#112](https://github.com/SkyBlue997/enableMacosAI/issues/112)）。

## 原理

1. 系统通过 `MGGetStringAnswer("RegionCode")` 读取区域码，读到 `CH` 就不给完整的 Apple 智能资格。
2. 这个值实时来自 IORegistry 里 `IOPlatformExpertDevice` 的 `region-info` 属性，不是任何 plist 缓存。macOS 27 的 eligibilityd 基于 SwiftData 实时重算，所以以前改 plist、锁文件的方法全部失效。
3. 本项目的 kext（RegionSpoof）匹配 `IOPlatformExpertDevice`，启动时把 `region-info` 改成 `LL/A`、`country-of-origin` 改成 `USA`。所有进程从源头读到的就是美版，资格、模型下发和界面都随之生效，不用逐个进程注入。

## 手动安装与卸载

一般用脚本就够了。想自己一步步来，展开看命令：

<details>
<summary>手动安装</summary>

```bash
sudo cp -R RegionSpoof.kext /Library/Extensions/
sudo chown -R 0:0 /Library/Extensions/RegionSpoof.kext
sudo mkdir -p /usr/local/bin   # 干净系统上这个目录可能不存在
sudo cp region-kext-load.sh /usr/local/bin/ && sudo chmod +x /usr/local/bin/region-kext-load.sh
sudo cp com.local.regionkext.plist /Library/LaunchDaemons/
sudo kmutil load -p /Library/Extensions/RegionSpoof.kext   # 首次会提示去设置里允许，然后重启
```

核对结果：

```bash
# region-info 应为 0x4c4c2f41（"LL/A"）
ioreg -ard1 -c IOPlatformExpertDevice | plutil -p - | grep region-info
# GREYMATTER 资格应为 4
sudo /usr/libexec/PlistBuddy -c 'Print :OS_ELIGIBILITY_DOMAIN_GREYMATTER:os_eligibility_answer_t' \
  /private/var/db/eligibilityd/eligibility.plist
```

</details>

<details>
<summary>手动卸载</summary>

```bash
sudo launchctl bootout system/com.local.regionkext 2>/dev/null
sudo kmutil unload -b com.local.RegionSpoof 2>/dev/null
sudo rm -f /Library/LaunchDaemons/com.local.regionkext.plist /usr/local/bin/region-kext-load.sh
sudo rm -rf /Library/Extensions/RegionSpoof.kext
```

然后重启。区域没有恢复的话，处理方法见[卸载](#卸载)。

</details>

## 文件

| 路径 | 作用 |
|---|---|
| `install.sh` | 安装、升级、卸载、查看状态和诊断 |
| `region-kext-load.sh` | 开机时加载 kext 并刷新资格，日志在 `/var/log/region-kext.log` |
| `com.local.regionkext.plist` | LaunchDaemon，让上面的脚本开机自动运行 |
| `pcc-diagnose.sh` | PCC 分类诊断，只读，不输出请求内容 |
| `perapp-zh/` | 简体中文逐 App 汉化，见 [perapp-zh/README.md](perapp-zh/README.md) |
| `RegionSpoof.kext/` | 已编译好的 kext（arm64e，ad-hoc 签名） |
| `src/` | kext 源码：`RegionSpoof.cpp` 是主体，`kmod_info.c` 是入口声明，`Info.plist` 是匹配配置 |
| `tests/` | PCC 分类和资格刷新的离线测试 |
| `BUILD.md` | 从源码编译的完整命令 |

## 许可证

本项目基于 [Apache License 2.0](LICENSE) 发布。
