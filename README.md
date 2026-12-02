<div align="center">

**English** · [Español](README.es.md) · [Русский](README.ru.md) · [العربية](README.ar.md) · [中文](README.zh.md)

<img src="img/zorya-logo.svg" alt="Zorya logo" width="110">

# Zorya

### Who is attacking the Internet right now?

A real-time attack radar on a 3D globe: **real attack data** from a worldwide sensor network,<br>
**today's most dangerous vulnerabilities** and **honeypots built to catch AI thieves**.

[![Live demo](https://img.shields.io/badge/▶_Live_demo-n4wrasp.github.io-ffd36b?style=for-the-badge&labelColor=0b0c10)](https://n4wrasp.github.io/?lang=en)

![Data](https://img.shields.io/badge/data-SANS_ISC_·_CISA_KEV_·_NVD_·_EPSS-3987e5?style=flat-square&labelColor=1d1e22)
![Detection](https://img.shields.io/badge/detection-Sigma_rules-199e70?style=flat-square&labelColor=1d1e22)
![Mapping](https://img.shields.io/badge/mapping-MITRE_ATT%26CK_+_ATLAS-ec835a?style=flat-square&labelColor=1d1e22)
![Languages](https://img.shields.io/badge/languages-EN_·_ES_·_RU_·_AR_·_ZH-8f8d86?style=flat-square&labelColor=1d1e22)

<a href="https://n4wrasp.github.io/?lang=en"><img src="img/zorya-demo.gif" alt="Zorya: 3D globe with real attack sources, vulnerabilities of the day and honeypot activity" width="100%"></a>

🌐 The site speaks 5 languages: [English](https://n4wrasp.github.io/?lang=en) · [Español](https://n4wrasp.github.io/?lang=es) · [Русский](https://n4wrasp.github.io/?lang=ru) · [العربية](https://n4wrasp.github.io/?lang=ar) · [中文](https://n4wrasp.github.io/?lang=zh)

</div>

---

## 🌍 What am I looking at?

| Layer | What it shows | Source |
|---|---|---|
| 🟡 **Real attacks** | Where yesterday's most active attacking IPs came from, which countries send the most attacks and which ports get hit hardest | [SANS Internet Storm Center](https://isc.sans.edu) |
| 🛡️ **Vulnerabilities of the day** | CVEs being exploited in the wild, new critical CVEs and flaws in AI tooling, with their exploit probability | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), [NVD](https://nvd.nist.gov), [FIRST EPSS](https://www.first.org/epss) |
| 🔵 **AI thieves** *(simulation)* | Bots looking for exposed AI servers to steal them (*LLMjacking*) | Zorya's AI honeypot |
| 🟠 **SSH intruders** *(simulation)* | Bots trying to break into a server, run commands and drop malware | Zorya's SSH honeypot |

The day/night shadow on the globe is calculated from the real position of the sun. Press **"What am I looking at?"** on the site for a 7-step guided tour.

> **Honest by design:** the gold layer is real data. The blue and orange layers are clearly labelled as a simulation, so the globe stays alive while the honeypots are not exposed to the Internet.

## 🪤 Why AI honeypots?

Attackers now scan the Internet for **exposed AI servers** (Ollama, OpenAI-compatible APIs) to use someone else's GPUs for free, steal models or abuse them for spam and fraud. This is called **LLMjacking**.

Zorya's AI honeypot pretends to be one of those servers. It answers like the real thing, records every request and plants **honeytokens** when someone tries to steal its hidden instructions. It also watches for [CVE-2024-37032 "Probllama"](https://nvd.nist.gov/vuln/detail/CVE-2024-37032), a remote code execution bug in Ollama.

## 🏗️ The lab behind the globe

```mermaid
flowchart LR
    A["🌐 Attackers"] --> S["🖥️ SSH/Telnet honeypot<br/>(Cowrie)"]
    A --> L["🤖 AI honeypot<br/>(fake Ollama / OpenAI API)"]
    S -- logs --> C["⚙️ Core<br/>FastAPI + SQLite"]
    L -- logs --> C
    C --> R["📏 Sigma engine<br/>24 rules + 5 correlations"]
    R --> M["🗺️ MITRE ATT&CK<br/>+ ATLAS mapping"]
    C --> G["📍 GeoIP<br/>(IPs truncated)"]
    M --> W["🌍 Live globe<br/>(WebSocket)"]
    G --> W
    F["📰 SANS · CISA · NVD · EPSS"] --> W
```

- **Isolation:** the honeypots and the dashboard live on separate Docker networks, and the core only gets read-only access to the honeypot logs.
- **Detection engine:** Sigma rules parsed by a custom engine that supports field modifiers (`contains`, `startswith`, `endswith`, `re`, `cidr`, `all`), boolean conditions and Sigma v2 correlations (`event_count`, `value_count`).
- **Hardened web:** strict Content Security Policy, Subresource Integrity on third-party scripts and no `innerHTML` with attacker-controlled data.

### What it detects

| Attack | MITRE technique |
|---|---|
| SSH/Telnet brute force · password spraying | `T1110.001` · `T1110.003` |
| Login with valid credentials | `T1078` |
| Tool and malware download | `T1105` |
| Persistence via SSH keys · cron | `T1098.004` · `T1053.003` |
| Cryptominer install · Mirai-style IoT bots | `T1496` · `T1059.004` |
| Obfuscated (base64) commands | `T1140` |
| Clearing shell history | `T1070.003` |
| Using the server as a proxy / SSH tunnel | `T1090` |
| AI server discovery and probing | ATLAS `AML.T0006` |
| Unauthorized AI use (LLMjacking) | ATLAS `AML.T0040` · `AML.T0034` |
| Jailbreak · prompt injection | ATLAS `AML.T0054` · `AML.T0051.001` |
| System prompt theft | ATLAS `AML.T0056` |
| Model tampering · SSRF via model pull | ATLAS `AML.T0010` · `T1190` |

## 🔒 Privacy

No full IP address is ever published: every IP is truncated to `a.b.x.x` before it reaches the page. Locations are rounded to city level.

## 🧰 Tech stack

`Python` · `FastAPI` · `SQLite` · `Docker Compose` · `Cowrie` · `Sigma` · `MITRE ATT&CK / ATLAS` · `globe.gl` · `Three.js` · `GLSL` (custom day/night shader) · `Vanilla JS` · `i18n` (5 languages, right-to-left support)

## 🙏 Credits

Attack data: [SANS Internet Storm Center](https://isc.sans.edu) · Vulnerabilities: [CISA](https://www.cisa.gov), [NVD (NIST)](https://nvd.nist.gov), [FIRST](https://www.first.org/epss) · Geolocation: [DB-IP](https://db-ip.com) (CC BY 4.0) · Earth imagery: [NASA](https://visibleearth.nasa.gov) · Map: [Natural Earth](https://www.naturalearthdata.com) · Globe: [globe.gl](https://globe.gl)

---

<div align="center">

**Zorya** is named after the Slavic guardians of dawn and dusk, who keep watch through the night.<br>
Made by [n4wrasp](https://github.com/n4wrasp) 🛡️

</div>
