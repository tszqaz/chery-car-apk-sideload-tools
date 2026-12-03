# 车机 APK 侧载工具集

两个用于**车机（Android 车机 / 车机大屏）APK 侧载安装**的 Windows 工具，工作方式相同：

> 电脑开热点 → 车机连上 → 车机向 CDN 域名请求 APK → 工具用 WinDivert 在网络层改写 DNS 应答，把域名指到本机 → 本机 HTTP/HTTPS 服务器把 `apk-repo` 里的安装包发过去

不改 hosts、不装证书到系统、不动注册表，退出即恢复。

---

## 一、熊猫应用安装助手 v1.1（GUI）

文件：`PandaAPKAssistant_v1.1.zip`
形态：带界面的图形版（Tkinter），适合现场不熟悉命令行的操作。

- 四个页签：仪表盘 / 配置管理 / 证书管理 / 运行日志
- 首次启动自动生成 `conf/config.json` 与自签 SSL 证书（`conf/ssl/server.crt`、`server.key`）
- `apk-repo` 目录里放多个 APK，会**轮询**分发给多台车机，并把响应文件名还原成车机请求的原名
- 80 端口自动 301 跳到 443；支持 HEAD 与 Range 断点续传
- 日志窗口 + `service.log` 落盘

### 使用
1. 右键 `PandaAPKAssistant.exe` → **以管理员身份运行**（WinDivert 驱动与 80/443 端口都需要管理员权限）
2. 电脑开启「移动热点」，车机连接该热点
3. 把要安装的 APK 放进 `apk-repo`
4. 点「启动服务」，然后在车机上触发应用商店/浏览器的 APK 下载

### 注意
- 默认劫持域名：`cdn-cockpit.lionaitech.com`，默认热点 IP：`192.168.137.1`，都可在「配置管理」里改
- **`apk-repo` 不要清空**：界面上的「代理转发」开关目前只在配置里存在，服务端没有实现转发逻辑，仓库为空时车机收到的是错误响应
- 杀毒软件会拦截 WinDivert 驱动，需要放行

---

## 二、车机应用商店下载劫持服务器 v4（控制台）

文件：`car-apk-server.zip`
形态：纯控制台程序，单文件单 APK，适合工装/产线快速使用。

- 自动从 `ipconfig` 探测热点网关 IP（兼容 `192.168.137.x` 与安卓热点 `192.168.43.x`）
- 自动解析 CDN 真实 IP，再把 DNS 应答里的 IP 字节替换成本机 IP
- APK 匹配四级策略：精确路径 → 根目录同名 → 最新修改的回退 APK → 转发真实 CDN
- 80 与 443 **同时**直接发 APK（没有 301 跳转）
- 启动时自检管理员权限与 80/443 端口占用，缺 `cryptography` 会自动 `pip install`
- 无配置文件、无落盘日志

### 使用
1. 右键 `CarAPKServer.exe` → **以管理员身份运行**
2. 电脑开热点，车机连接
3. 把 APK 放进 `apk-repo`（也可以按 CDN 路径放，如 `apk-repo/20260724/xxx.apk`，可精确命中）
4. 车机上触发下载；在控制台窗口看拦截/命中的实时日志，`Ctrl+C` 退出

### 注意
- 压缩包里 `apk-repo/apk/20260724/` 下的 `...cheryPro...reSign(Lion).apk` **不是标准 APK 包**（是一个改了扩展名的 Windows 可执行文件），仅作占位示例，实际使用时请替换成自己的 APK
- `apk-repo/t28-whitelist-installer_mod.apk` 是给部分车型（8L/9X/T9）用的白名单安装器，签名用的是 AOSP 平台测试证书，按需使用
- 程序里提到的 `stop.bat` 并未随包提供

---

## 三、运行环境

| 项 | 值 |
|---|---|
| 系统 | Windows 10 / 11 x64 |
| 权限 | 必须管理员 |
| 网络 | 电脑需开启移动热点，车机与电脑同一网段 |
| 驱动 | WinDivert（已内置于程序，首次运行可能被杀软拦截） |
| 打包 | PyInstaller onefile，无需安装 Python |

## 四、校验

| 文件 | SHA-256 |
|---|---|
| PandaAPKAssistant.exe | `FE7AD49CBF83DF80F4AE7B8ADC16B7165E583344481A4C182C1FB97FDF35E7DA` |
| CarAPKServer.exe | `7B01B1436CF194002D3357B78B4068419EC892040FC37E2E1022B899A491E719` |

## 五、声明

两套工具均为**对自有设备/自有网络环境做联调与批量装机**的辅助程序，会拦截并改写本机发出的 DNS 应答。
请在你有权处置的设备与网络上使用；因使用造成的车辆 OTA 失败、质保失效、数据丢失等后果由使用者自行承担。
