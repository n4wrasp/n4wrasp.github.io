<div align="center">

[English](README.md) · [Español](README.es.md) · **Русский** · [العربية](README.ar.md) · [中文](README.zh.md)

<img src="img/zorya-logo.svg" alt="Логотип Zorya" width="110">

# Zorya

### Кто атакует интернет прямо сейчас?

Радар атак на 3D-глобусе: **реальные атаки** по данным мировой сети датчиков,<br>
**самые опасные уязвимости дня** и **ловушки для похитителей ИИ**.

[![Живое демо](https://img.shields.io/badge/▶_Живое_демо-n4wrasp.github.io-ffd36b?style=for-the-badge&labelColor=0b0c10)](https://n4wrasp.github.io/?lang=ru)

![Данные](https://img.shields.io/badge/данные-SANS_ISC_·_CISA_KEV_·_NVD_·_EPSS-3987e5?style=flat-square&labelColor=1d1e22)
![Обнаружение](https://img.shields.io/badge/обнаружение-правила_Sigma-199e70?style=flat-square&labelColor=1d1e22)
![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK_+_ATLAS-ec835a?style=flat-square&labelColor=1d1e22)
![Языки](https://img.shields.io/badge/языки-EN_·_ES_·_RU_·_AR_·_ZH-8f8d86?style=flat-square&labelColor=1d1e22)

<a href="https://n4wrasp.github.io/?lang=ru"><img src="img/zorya-demo.gif" alt="Zorya: 3D-глобус с источниками реальных атак, уязвимостями дня и активностью ловушек" width="100%"></a>

🌐 Сайт доступен на 5 языках: [English](https://n4wrasp.github.io/?lang=en) · [Español](https://n4wrasp.github.io/?lang=es) · [Русский](https://n4wrasp.github.io/?lang=ru) · [العربية](https://n4wrasp.github.io/?lang=ar) · [中文](https://n4wrasp.github.io/?lang=zh)

</div>

---

## 🌍 Что я вижу?

| Слой | Что показывает | Источник |
|---|---|---|
| 🟡 **Реальные атаки** | Откуда вчера атаковали самые активные IP, какие страны присылают больше всего атак и какие порты атакуют чаще всего | [SANS Internet Storm Center](https://isc.sans.edu) |
| 🛡️ **Уязвимости дня** | CVE, которые уже эксплуатируются, новые критические CVE и уязвимости в инструментах ИИ с вероятностью атаки | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), [NVD](https://nvd.nist.gov), [FIRST EPSS](https://www.first.org/epss) |
| 🔵 **Похитители ИИ** *(симуляция)* | Боты, которые ищут открытые серверы ИИ, чтобы украсть их (*LLMjacking*) | ИИ-ловушка Zorya |
| 🟠 **Взломщики SSH** *(симуляция)* | Боты, которые пытаются проникнуть на сервер, выполнить команды и установить вредоносное ПО | SSH-ловушка Zorya |

Тень дня и ночи на глобусе рассчитывается по реальному положению солнца. На сайте нажмите **«Что я вижу?»**, чтобы пройти руководство из 7 шагов.

> **Честно по замыслу:** золотой слой — это реальные данные. Синий и оранжевый слои явно помечены как симуляция: так глобус остаётся живым, пока ловушки не открыты в интернет.

## 🪤 Зачем ловушки для ИИ?

Злоумышленники уже сканируют интернет в поисках **открытых серверов ИИ** (Ollama, API, совместимые с OpenAI), чтобы бесплатно пользоваться чужими GPU, красть модели или использовать их для спама и мошенничества. Это называется **LLMjacking**.

ИИ-ловушка Zorya притворяется таким сервером. Она отвечает как настоящий, записывает каждый запрос и подбрасывает **honeytokens**, когда кто-то пытается украсть её скрытые инструкции. Она также следит за [CVE-2024-37032 «Probllama»](https://nvd.nist.gov/vuln/detail/CVE-2024-37032) — уязвимостью удалённого выполнения кода в Ollama.

## 🏗️ Лаборатория за глобусом

```mermaid
flowchart LR
    A["🌐 Злоумышленники"] --> S["🖥️ Ловушка SSH/Telnet<br/>(Cowrie)"]
    A --> L["🤖 ИИ-ловушка<br/>(поддельный API Ollama / OpenAI)"]
    S -- журналы --> C["⚙️ Ядро<br/>FastAPI + SQLite"]
    L -- журналы --> C
    C --> R["📏 Движок Sigma<br/>24 правила + 5 корреляций"]
    R --> M["🗺️ MITRE ATT&CK<br/>+ ATLAS"]
    C --> G["📍 GeoIP<br/>(IP усечены)"]
    M --> W["🌍 Живой глобус<br/>(WebSocket)"]
    G --> W
    F["📰 SANS · CISA · NVD · EPSS"] --> W
```

- **Изоляция:** ловушки и панель работают в отдельных сетях Docker, а ядро имеет доступ к журналам ловушек только для чтения.
- **Движок обнаружения:** правила Sigma обрабатывает собственный движок с модификаторами (`contains`, `startswith`, `endswith`, `re`, `cidr`, `all`), логическими условиями и корреляциями Sigma v2 (`event_count`, `value_count`).
- **Защищённый веб:** строгая политика безопасности контента (CSP), проверка целостности внешних скриптов (SRI) и никакого `innerHTML` с данными злоумышленника.

### Что обнаруживается

| Атака | Техника MITRE |
|---|---|
| Подбор пароля SSH/Telnet · password spraying | `T1110.001` · `T1110.003` |
| Вход с действующими учётными данными | `T1078` |
| Загрузка инструментов и вредоносного ПО | `T1105` |
| Закрепление через SSH-ключи · cron | `T1098.004` · `T1053.003` |
| Криптомайнер · IoT-боты типа Mirai | `T1496` · `T1059.004` |
| Обфусцированные команды (base64) | `T1140` |
| Удаление истории команд | `T1070.003` |
| Использование сервера как прокси / SSH-туннеля | `T1090` |
| Поиск и зондирование серверов ИИ | ATLAS `AML.T0006` |
| Несанкционированное использование ИИ (LLMjacking) | ATLAS `AML.T0040` · `AML.T0034` |
| Джейлбрейк · prompt injection | ATLAS `AML.T0054` · `AML.T0051.001` |
| Кража системного промпта | ATLAS `AML.T0056` |
| Подмена моделей · SSRF при загрузке модели | ATLAS `AML.T0010` · `T1190` |

## 🔒 Конфиденциальность

Полные IP-адреса никогда не публикуются: каждый IP усекается до `a.b.x.x` ещё до попадания на страницу. Местоположения округляются до уровня города.

## 🧰 Технологии

`Python` · `FastAPI` · `SQLite` · `Docker Compose` · `Cowrie` · `Sigma` · `MITRE ATT&CK / ATLAS` · `globe.gl` · `Three.js` · `GLSL` (собственный шейдер дня и ночи) · `JavaScript` · `i18n` (5 языков, включая письмо справа налево)

## 🙏 Благодарности

Атаки: [SANS Internet Storm Center](https://isc.sans.edu) · Уязвимости: [CISA](https://www.cisa.gov), [NVD (NIST)](https://nvd.nist.gov), [FIRST](https://www.first.org/epss) · Геолокация: [DB-IP](https://db-ip.com) (CC BY 4.0) · Снимки Земли: [NASA](https://visibleearth.nasa.gov) · Карта: [Natural Earth](https://www.naturalearthdata.com) · Глобус: [globe.gl](https://globe.gl)

---

<div align="center">

**Zorya** названа в честь славянских хранительниц рассвета и заката, которые несут дозор всю ночь.<br>
Автор: [n4wrasp](https://github.com/n4wrasp) 🛡️

</div>
