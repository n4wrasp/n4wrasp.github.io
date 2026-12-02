<div align="center">

[English](README.md) · **Español** · [Русский](README.ru.md) · [العربية](README.ar.md) · [中文](README.zh.md)

<img src="img/zorya-logo.svg" alt="Logo de Zorya" width="110">

# Zorya

### ¿Quién está atacando Internet ahora mismo?

Un radar de ataques en un globo 3D: **ataques reales** de una red mundial de sensores,<br>
**los fallos de seguridad más peligrosos del día** y **trampas para cazar a ladrones de IA**.

[![Demo en vivo](https://img.shields.io/badge/▶_Demo_en_vivo-n4wrasp.github.io-ffd36b?style=for-the-badge&labelColor=0b0c10)](https://n4wrasp.github.io/?lang=es)

![Datos](https://img.shields.io/badge/datos-SANS_ISC_·_CISA_KEV_·_NVD_·_EPSS-3987e5?style=flat-square&labelColor=1d1e22)
![Detección](https://img.shields.io/badge/detección-reglas_Sigma-199e70?style=flat-square&labelColor=1d1e22)
![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK_+_ATLAS-ec835a?style=flat-square&labelColor=1d1e22)
![Idiomas](https://img.shields.io/badge/idiomas-EN_·_ES_·_RU_·_AR_·_ZH-8f8d86?style=flat-square&labelColor=1d1e22)

<a href="https://n4wrasp.github.io/?lang=es"><img src="img/zorya-demo.gif" alt="Zorya: globo 3D con el origen de ataques reales, los fallos de seguridad del día y la actividad de las trampas" width="100%"></a>

🌐 La web está en 5 idiomas: [English](https://n4wrasp.github.io/?lang=en) · [Español](https://n4wrasp.github.io/?lang=es) · [Русский](https://n4wrasp.github.io/?lang=ru) · [العربية](https://n4wrasp.github.io/?lang=ar) · [中文](https://n4wrasp.github.io/?lang=zh)

</div>

---

## 🌍 ¿Qué estoy viendo?

| Capa | Qué enseña | Fuente |
|---|---|---|
| 🟡 **Ataques reales** | Desde dónde atacaron ayer las IPs más activas, qué países envían más ataques y qué puertos reciben más golpes | [SANS Internet Storm Center](https://isc.sans.edu) |
| 🛡️ **Fallos de seguridad del día** | CVE que ya se están explotando, CVE críticos nuevos y fallos en herramientas de IA, con su probabilidad de ataque | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog), [NVD](https://nvd.nist.gov), [FIRST EPSS](https://www.first.org/epss) |
| 🔵 **Ladrones de IA** *(simulación)* | Bots que buscan servidores de IA abiertos para robarlos (*LLMjacking*) | Trampa de IA de Zorya |
| 🟠 **Intrusos SSH** *(simulación)* | Bots que intentan colarse en un servidor, ejecutar comandos e instalar malware | Trampa SSH de Zorya |

La sombra del día y la noche se calcula con la posición real del sol. En la web, pulsa **«¿Qué estoy viendo?»** para una guía de 7 pasos.

> **Honesta por diseño:** la capa dorada son datos reales. Las capas azul y naranja están marcadas como simulación, para que el globo tenga vida mientras las trampas no están expuestas a Internet.

## 🪤 ¿Por qué trampas para IA?

Los atacantes ya rastrean Internet en busca de **servidores de IA expuestos** (Ollama, APIs compatibles con OpenAI) para usar gratis las GPU de otros, robar modelos o abusar de ellos para spam y fraude. Esto se llama **LLMjacking**.

La trampa de IA de Zorya se hace pasar por uno de esos servidores. Responde como uno de verdad, graba cada petición y siembra **honeytokens** cuando alguien intenta robar sus instrucciones ocultas. También vigila [CVE-2024-37032 «Probllama»](https://nvd.nist.gov/vuln/detail/CVE-2024-37032), un fallo de ejecución remota de código en Ollama.

## 🏗️ El laboratorio detrás del globo

```mermaid
flowchart LR
    A["🌐 Atacantes"] --> S["🖥️ Trampa SSH/Telnet<br/>(Cowrie)"]
    A --> L["🤖 Trampa de IA<br/>(API falsa de Ollama / OpenAI)"]
    S -- registros --> C["⚙️ Núcleo<br/>FastAPI + SQLite"]
    L -- registros --> C
    C --> R["📏 Motor Sigma<br/>24 reglas + 5 correlaciones"]
    R --> M["🗺️ MITRE ATT&CK<br/>+ ATLAS"]
    C --> G["📍 GeoIP<br/>(IPs truncadas)"]
    M --> W["🌍 Globo en vivo<br/>(WebSocket)"]
    G --> W
    F["📰 SANS · CISA · NVD · EPSS"] --> W
```

- **Aislamiento:** las trampas y el panel viven en redes Docker separadas, y el núcleo solo puede leer los registros de las trampas.
- **Motor de detección:** reglas Sigma leídas por un motor propio con modificadores (`contains`, `startswith`, `endswith`, `re`, `cidr`, `all`), condiciones lógicas y correlaciones Sigma v2 (`event_count`, `value_count`).
- **Web blindada:** política de seguridad de contenido estricta, integridad de subrecursos en los scripts externos y nada de `innerHTML` con datos del atacante.

### Qué detecta

| Ataque | Técnica MITRE |
|---|---|
| Fuerza bruta SSH/Telnet · password spraying | `T1110.001` · `T1110.003` |
| Entrada con credenciales válidas | `T1078` |
| Descarga de herramientas y malware | `T1105` |
| Persistencia con claves SSH · cron | `T1098.004` · `T1053.003` |
| Criptominero · bots IoT tipo Mirai | `T1496` · `T1059.004` |
| Comandos ofuscados (base64) | `T1140` |
| Borrado del historial | `T1070.003` |
| Uso del servidor como proxy / túnel SSH | `T1090` |
| Búsqueda y sondeo de servidores de IA | ATLAS `AML.T0006` |
| Uso no autorizado de la IA (LLMjacking) | ATLAS `AML.T0040` · `AML.T0034` |
| Jailbreak · prompt injection | ATLAS `AML.T0054` · `AML.T0051.001` |
| Robo de las instrucciones secretas | ATLAS `AML.T0056` |
| Manipulación de modelos · SSRF al descargar modelos | ATLAS `AML.T0010` · `T1190` |

## 🔒 Privacidad

Nunca se publica una IP completa: todas se recortan a `a.b.x.x` antes de llegar a la página. Las ubicaciones se redondean al nivel de ciudad.

## 🧰 Tecnologías

`Python` · `FastAPI` · `SQLite` · `Docker Compose` · `Cowrie` · `Sigma` · `MITRE ATT&CK / ATLAS` · `globe.gl` · `Three.js` · `GLSL` (shader propio de día y noche) · `JavaScript` · `i18n` (5 idiomas, también de derecha a izquierda)

## 🙏 Créditos

Ataques: [SANS Internet Storm Center](https://isc.sans.edu) · Vulnerabilidades: [CISA](https://www.cisa.gov), [NVD (NIST)](https://nvd.nist.gov), [FIRST](https://www.first.org/epss) · Geolocalización: [DB-IP](https://db-ip.com) (CC BY 4.0) · Imágenes de la Tierra: [NASA](https://visibleearth.nasa.gov) · Mapa: [Natural Earth](https://www.naturalearthdata.com) · Globo: [globe.gl](https://globe.gl)

---

<div align="center">

**Zorya** se llama así por las guardianas eslavas del amanecer y el anochecer, que vigilan durante la noche.<br>
Hecho por [n4wrasp](https://github.com/n4wrasp) 🛡️

</div>
