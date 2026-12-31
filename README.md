# 校园网自动登录（锐捷 ePortal / RG-SAM+）

一个给 Windows 用的校园网自动登录小工具：**一键登录、开机自启、掉线自动重连**，还能顺手打开 **Windows 移动热点** 给手机用。

> 使用前请在 `config.json` 中把 `PortalIp` 填成**你所在校园网认证门户的 IP 或域名**（必填）。

---

## ✨ 功能

| 功能 | 说明 |
|---|---|
| 自动登录 | 探测联网状态 → 抓取网关真实认证地址 → 用门户同款 RSA 加密密码提交，全程不打开浏览器 |
| 移动热点 | 登录成功后自动打开 Windows 自带的「移动热点」，手机连上就能上网 |
| 开机自启 | 一键安装到当前用户的启动文件夹，开机自动登录、自动开热点、掉线自动重连（默认每 60 秒检查一次） |
| 临时停用 | 双击 `停止自动登录.bat`：结束后台守护并关闭热点，**不动开机自启项**，重启后自动恢复 |
| 随时恢复 | 双击 `恢复自动登录.bat` 立刻恢复守护；想永久关掉就双击 `卸载开机自启.bat` |
| 兜底机制 | 自动登录全部失败时自动打开浏览器认证页，让你手动点一下登录，不会卡在断网状态 |
| 密码安全 | 密码用 Windows 自带的 **DPAPI** 加密保存（`credential.dat`），只有这台电脑的这个 Windows 用户能解开 |
| 诊断工具 | `-Diagnose` 只探测不登录、`-Capture` 抓取认证页到 `debug\`，方便排查 |

---

## 🚀 快速开始

> 环境要求：Windows 10 / 11，系统自带的 Windows PowerShell 5.1（无需安装任何东西）。

1. **拿到本目录**（GitHub 下载 ZIP，或 `git clone`）。
2. **准备配置文件**：如果目录里没有 `config.json`，把 `config.example.json` 复制一份并改名为 `config.json`
   （或者命令行：`copy config.example.json config.json`），然后打开它，把 `PortalIp` 填成**你所在校园网认证门户的 IP 或域名**（必填）。
3. 双击 **`设置账号密码.bat`** → 输入学号和密码（输入时密码不显示）→ 密码加密写入 `credential.dat`，程序会立刻测一次登录。
4. 平时使用：双击 **`一键登录并开热点.bat`**。
5. 想开机自动运行：双击 **`安装开机自启.bat`**（装一次即可）。

| 顺序 | 双击这个文件 | 作用 |
|---|---|---|
| 0 | 准备 `config.json` 并填写 `PortalIp` | 见上面第 2 步 |
| 1 | **设置账号密码.bat** | 输入学号和密码，密码加密存本机，并立刻测一次登录 |
| 2 | **一键登录并开热点.bat** | 平时手动用：登录校园网 + 开热点 |
| 3 | **安装开机自启.bat** | 装一次即可，以后开机自动登录、自动开热点、掉线自动重连 |
| 随时 | **停止自动登录.bat** | 临时停掉：结束后台守护 + 关掉热点，**重启电脑后自动恢复** |
| 随时 | **恢复自动登录.bat** | 不重启就恢复守护 |
| 不用了 | **卸载开机自启.bat** | 删除开机启动项（再结束守护进程即可） |

更详细的说明、排查方法和高级用法见 **[使用说明.md](使用说明.md)**。

> ⚠️ **提交代码前**：`设置账号密码.bat` 会把你的学号写进本机的 `config.json`。本仓库的 `.gitignore` 已忽略 `config.json`，只跟踪脱敏的 `config.example.json`，正常 `git add .` 不会带上你的学号。

---

## 🗂 文件说明

| 文件 | 说明 |
|---|---|
| `campus-login.ps1` | 主程序（登录、守护、热点、诊断） |
| `save-password.ps1` | 设置账号密码（DPAPI 加密存储） |
| `install-autostart.ps1` / `uninstall-autostart.ps1` | 安装 / 卸载开机自启（启动文件夹快捷方式） |
| `stop-autologin.ps1` / `resume-autologin.ps1` | 临时停止 / 恢复后台守护（可保留热点） |
| `silent-run.vbs` | 开机自启用的无窗口启动包装 |
| `config.example.json` | 脱敏的配置模板（仓库以它为准） |
| `config.json` | 本机实际配置（已被 `.gitignore` 忽略；含学号，不要上传） |
| `credential.dat` | DPAPI 加密后的密码（自动生成，**不要外发**） |
| `portal-cache.json` | 上次成功登录的门户地址缓存（自动生成，含网关加密参数） |
| `logs\` | 运行日志，按天一个文件，自动清理 14 天前的旧日志 |
| `debug\` | 抓取 / 排查资料（认证页、JS、公钥），可随时删除 |
| `*.bat` | 各项功能的一键入口 |

---

## 🔐 它是怎么登录的

1. **先探测是否已联网**。三个探测地址（Microsoft / 小米 / Apple 的联网检测）任一通过 → 已联网，直接去开热点。
2. **没联网时抓网关跳转地址**：未认证的请求会被校园网关劫持到认证页。开机瞬间网卡还没连上时会最多等 30 秒边等边重试；域名解析不了时还会用纯 IP（`1.1.1.1` / `223.5.5.5`）触发劫持，不依赖 DNS。
3. **拿到真实认证地址**。关键点：地址里的 `wlanuserip / wlanacname / mac / nasip` **全是网关加密过的字符串**，不是明文 IP 和网卡 MAC。自己拼地址没有用（会弹「设备未注册，请联系管理员」）。脚本**原样保留**网关给的这一串参数，不重新拼装。
4. **从认证页脚本提取公钥**。门户用 1024 位 RSA 加密密码，公钥硬编码在 `AuthInterFace.js` 里；脚本自动抓取，抓不到时用内置公钥兜底。
5. **用和门户网页完全相同的算法加密密码**（raw RSA、无填充、小端分块、指数 65537），提交 `InterFace.do?method=login`，依次尝试服务 `中国联通 → 校园网 → 中国移动`，第一个成功就停。
6. **确认联网**；全部失败 → 自动打开浏览器认证页手动登录兜底。

> 加密算法已和门户自己的 JS 做过**逐字符对拍**（9 组密码，含跨块长密码，结果完全一致）。

---

## ⚙️ 配置项（config.json）

| 键 | 默认值 | 说明 |
|---|---|---|
| `PortalIp` | `""` | 校园网认证门户的 IP 或域名（**必填**，运行前先填好） |
| `UserId` | `""` | 学号 / 账号；`设置账号密码.bat` 会自动写入本机 `config.json` |
| `Services` | `["中国联通","校园网","中国移动"]` | 登录时按顺序尝试的运营商服务 |
| `Hotspot` | `true` | 是否自动打开 Windows 移动热点 |
| `HotspotSsid` | `""` | 热点名称；留空 = 沿用 Windows 当前设置 |
| `HotspotPassword` | `""` | 热点密码（至少 8 位）；留空 = 沿用 Windows 当前设置 |
| `OpenBrowserOnFail` | `true` | 自动登录失败时是否打开浏览器认证页 |
| `WatchInterval` | `60` | 守护模式下检查间隔（秒） |
| `LogKeepDays` | `14` | 日志保留天数 |
| `Probes` | （内置三条） | 可选：自定义联网探测地址数组 |

改完保存，下次运行生效。

---

## 💻 命令行参数（campus-login.ps1）

在文件夹里打开 PowerShell：

```powershell
# 诊断：只探测并打印门户参数，不登录、不改网络
powershell -NoProfile -ExecutionPolicy Bypass -File campus-login.ps1 -Diagnose

# 抓取：把网关跳转地址、认证页、公钥存到 debug 文件夹（断网时排查用）
powershell -NoProfile -ExecutionPolicy Bypass -File campus-login.ps1 -Capture

# 守护：常驻后台，掉线自动重连（开机自启用的就是这个）
powershell -NoProfile -ExecutionPolicy Bypass -File campus-login.ps1 -Watch

# 只登录，不开热点
powershell -NoProfile -ExecutionPolicy Bypass -File campus-login.ps1 -NoHotspot

# 只停登录、保留热点
powershell -NoProfile -ExecutionPolicy Bypass -File stop-autologin.ps1 -KeepHotspot
```

其他参数：`-ConfigPath <路径>`、`-UserId <账号>`、`-Password <密码>`、`-NoBrowser`、`-IntervalSeconds <秒>`。

密码来源优先级：`-Password` 参数 → 环境变量 `CAMPUS_PASSWORD` → 本机 `credential.dat`。

---

## 🛡 隐私与安全

- 密码用 Windows **DPAPI**（当前用户范围）加密后写入 `credential.dat`，**只有本机本用户能解**；拷到别的电脑或别的账户都解不开。想换账号或改密码，重新运行一次 `设置账号密码.bat`。
- `.gitignore` 已排除以下**绝不应上传**的本机文件：

```
config.json           # 含学号
credential.dat        # DPAPI 加密的密码
portal-cache.json     # 网关加密参数缓存
logs/                 # 日志（含本机 MAC/IP、热点信息）
debug/                # 认证页抓取资料
```

- 仓库里的 `config.example.json` 已脱敏：`UserId` 为空，热点名称 / 密码为空（沿用本机 Windows 设置）。
- 程序只写入两处本机位置：当前文件夹（日志、缓存、凭据）和当前用户的启动文件夹（`校园网自动登录.lnk`，仅安装自启时）。
- 开源前请自行检查一遍 `git status`，确认没有把上面这些文件加进暂存区。

---

## ❓ 常见问题

- **「密码不能为空」**：密码没有被正确加密（公钥没抓到手）。先跑一次 `抓取认证页信息.bat` 查看 `debug\` 里是否抓到 `AuthInterFace.js`。
- **「用户名或密码错误」**：账号或密码填错，重新运行 `设置账号密码.bat`。
- **「该服务不存在」**：学校使用的服务名不同，改 `config.json` 里 `Services` 的顺序或名称。
- **浏览器打开的是「设备未注册」页面**：没有抓到网关跳转参数。在断网状态下双击 `抓取认证页信息.bat`，查看生成的 `debug\` 文件夹。
- **热点打不开**：多半是无线网卡不支持承载网络，或学校限制共享。能否上网还取决于学校是否限制「一人一设备」；按 MAC 绑定时手机走的是电脑的认证，通常没问题。
- **自动登录失败时**：程序会在窗口里打印原因并自动打开浏览器让你手动登录。日志在 `logs\campus-yyyyMMdd.log`，排查资料在 `debug\`。
- **不想开机自启了**：双击 `卸载开机自启.bat`，然后在任务管理器结束残留的 `powershell.exe`（或在当前开机内先双击 `停止自动登录.bat`）。

---

## ⬆️ 上传到 GitHub（保存 / 分享）

```bash
cd campus-network-autologin
git init
git add .
git commit -m "校园网自动登录工具：锐捷 ePortal + Windows 移动热点"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

提交前建议执行 `git status` 确认被跟踪的文件里：

- ✅ 有 `config.example.json`（已脱敏）
- ❌ 没有 `config.json`、`credential.dat`、`portal-cache.json`、`logs/`、`debug/`

---

## ⚠️ 说明 / 免责

- 本项目仅用于**自己的账号在本机自动登录校园网**，请遵守所在学校网络使用规定。
- 移动热点共享上网可能受学校「一人一设备」等策略限制，能否使用以实际为准。
- 各校锐捷 ePortal 的网关参数、加密方式、服务名可能不同；本工具仅在本校的锐捷 ePortal 环境验证过，其他环境需要按实际调整。
