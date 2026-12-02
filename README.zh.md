<div align="center">

[English](README.md) · [Español](README.es.md) · [Русский](README.ru.md) · [العربية](README.ar.md) · **中文**

<img src="img/zorya-logo.svg" alt="Zorya 标志" width="110">

# Zorya

### 此刻是谁在攻击互联网？

一个 3D 地球上的攻击雷达：来自全球传感器网络的**真实攻击数据**、<br>
**当天最危险的安全漏洞**，以及**专门捕捉 AI 窃贼的蜜罐**。

[![在线演示](https://img.shields.io/badge/▶_在线演示-n4wrasp.github.io-ffd36b?style=for-the-badge&labelColor=0b0c10)](https://n4wrasp.github.io/?lang=zh)

![数据](https://img.shields.io/badge/数据-SANS_ISC_·_CISA_KEV_·_NVD_·_EPSS-3987e5?style=flat-square&labelColor=1d1e22)
![检测](https://img.shields.io/badge/检测-Sigma_规则-199e70?style=flat-square&labelColor=1d1e22)
![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK_+_ATLAS-ec835a?style=flat-square&labelColor=1d1e22)
![语言](https://img.shields.io/badge/语言-EN_·_ES_·_RU_·_AR_·_ZH-8f8d86?style=flat-square&labelColor=1d1e22)

<a href="https://n4wrasp.github.io/?lang=zh"><img src="img/zorya-demo.gif" alt="Zorya：显示真实攻击来源、当日漏洞和蜜罐活动的 3D 地球" width="100%"></a>

🌐 网站支持 5 种语言：[English](https://n4wrasp.github.io/?lang=en) · [Español](https://n4wrasp.github.io/?lang=es) · [Русский](https://n4wrasp.github.io/?lang=ru) · [العربية](https://n4wrasp.github.io/?lang=ar) · [中文](https://n4wrasp.github.io/?lang=zh)

</div>

---

## 🌍 我在看什么？

| 图层 | 显示内容 | 来源 |
|---|---|---|
| 🟡 **真实攻击** | 昨天最活跃的攻击 IP 来自哪里、哪些国家发起的攻击最多、哪些端口被攻击得最频繁 | [SANS Internet Storm Center](https://isc.sans.edu) |
| 🛡️ **今日安全漏洞** | 已在野外被利用的 CVE、新的严重 CVE 以及 AI 工具中的漏洞，并附有被利用的概率 | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)、[NVD](https://nvd.nist.gov)、[FIRST EPSS](https://www.first.org/epss) |
| 🔵 **AI 窃贼**（模拟） | 寻找暴露的 AI 服务器并加以窃取的机器人（*LLMjacking*） | Zorya 的 AI 蜜罐 |
| 🟠 **SSH 入侵者**（模拟） | 试图入侵服务器、执行命令并植入恶意软件的机器人 | Zorya 的 SSH 蜜罐 |

地球上的昼夜阴影是根据太阳的真实位置计算的。在网站上点击 **“我在看什么？”** 即可查看 7 步引导。

> **坦诚的设计：** 金色图层是真实数据。蓝色和橙色图层都明确标注为模拟，这样在蜜罐尚未暴露在互联网上时，地球依然生动。

## 🪤 为什么要做 AI 蜜罐？

如今攻击者会扫描互联网，寻找**暴露的 AI 服务器**（Ollama、兼容 OpenAI 的 API），以便免费使用别人的 GPU、窃取模型，或利用它们进行垃圾信息和欺诈活动。这被称为 **LLMjacking**。

Zorya 的 AI 蜜罐会伪装成这样的服务器。它像真的服务器一样作答，记录每一个请求，并在有人试图窃取其隐藏指令时植入**蜜标（honeytoken）**。它还会监视 [CVE-2024-37032 “Probllama”](https://nvd.nist.gov/vuln/detail/CVE-2024-37032)，这是 Ollama 中的一个远程代码执行漏洞。

## 🏗️ 地球背后的实验室

```mermaid
flowchart LR
    A["🌐 攻击者"] --> S["🖥️ SSH/Telnet 蜜罐<br/>(Cowrie)"]
    A --> L["🤖 AI 蜜罐<br/>(伪造的 Ollama / OpenAI API)"]
    S -- 日志 --> C["⚙️ 核心<br/>FastAPI + SQLite"]
    L -- 日志 --> C
    C --> R["📏 Sigma 引擎<br/>24 条规则 + 5 条关联规则"]
    R --> M["🗺️ MITRE ATT&CK<br/>+ ATLAS"]
    C --> G["📍 GeoIP<br/>(IP 已截断)"]
    M --> W["🌍 实时地球<br/>(WebSocket)"]
    G --> W
    F["📰 SANS · CISA · NVD · EPSS"] --> W
```

- **隔离：** 蜜罐和仪表盘运行在相互独立的 Docker 网络中，核心对蜜罐日志只有只读权限。
- **检测引擎：** 由自研引擎解析 Sigma 规则，支持字段修饰符（`contains`、`startswith`、`endswith`、`re`、`cidr`、`all`）、布尔条件以及 Sigma v2 关联（`event_count`、`value_count`）。
- **加固的网页：** 严格的内容安全策略（CSP）、外部脚本的子资源完整性校验（SRI），并且绝不对攻击者控制的数据使用 `innerHTML`。

### 能检测什么

| 攻击 | MITRE 技术 |
|---|---|
| SSH/Telnet 暴力破解 · 密码喷洒 | `T1110.001` · `T1110.003` |
| 使用有效凭据登录 | `T1078` |
| 下载工具和恶意软件 | `T1105` |
| 通过 SSH 密钥 · cron 实现持久化 | `T1098.004` · `T1053.003` |
| 安装挖矿程序 · Mirai 类物联网僵尸程序 | `T1496` · `T1059.004` |
| 混淆（base64）命令 | `T1140` |
| 清除命令历史 | `T1070.003` |
| 把服务器当作代理 / SSH 隧道 | `T1090` |
| 发现和探测 AI 服务器 | ATLAS `AML.T0006` |
| 未经授权使用 AI（LLMjacking） | ATLAS `AML.T0040` · `AML.T0034` |
| 越狱 · 提示词注入 | ATLAS `AML.T0054` · `AML.T0051.001` |
| 窃取系统提示词 | ATLAS `AML.T0056` |
| 篡改模型 · 拉取模型时的 SSRF | ATLAS `AML.T0010` · `T1190` |

## 🔒 隐私

绝不会公开完整的 IP 地址：每个 IP 在到达页面之前都会被截断为 `a.b.x.x`。位置信息只精确到城市级别。

## 🧰 技术栈

`Python` · `FastAPI` · `SQLite` · `Docker Compose` · `Cowrie` · `Sigma` · `MITRE ATT&CK / ATLAS` · `globe.gl` · `Three.js` · `GLSL`（自研昼夜着色器） · `JavaScript` · `i18n`（5 种语言，支持从右到左书写）

## 🙏 致谢

攻击数据：[SANS Internet Storm Center](https://isc.sans.edu) · 漏洞：[CISA](https://www.cisa.gov)、[NVD (NIST)](https://nvd.nist.gov)、[FIRST](https://www.first.org/epss) · 地理定位：[DB-IP](https://db-ip.com)（CC BY 4.0） · 地球影像：[NASA](https://visibleearth.nasa.gov) · 地图：[Natural Earth](https://www.naturalearthdata.com) · 地球组件：[globe.gl](https://globe.gl)

---

<div align="center">

**Zorya** 得名于斯拉夫神话中守护黎明与黄昏的女神，她们整夜守望。<br>
作者：[n4wrasp](https://github.com/n4wrasp) 🛡️

</div>
