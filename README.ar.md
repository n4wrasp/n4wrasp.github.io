<div align="center">

[English](README.md) · [Español](README.es.md) · [Русский](README.ru.md) · **العربية** · [中文](README.zh.md)

<img src="img/zorya-logo.svg" alt="شعار Zorya" width="110">

# Zorya

### من يهاجم الإنترنت الآن؟

<p dir="rtl">رادار للهجمات على كرة أرضية ثلاثية الأبعاد: <b>هجمات حقيقية</b> من شبكة مستشعرات عالمية،<br>
<b>أخطر الثغرات الأمنية اليوم</b> و<b>مصائد لاصطياد سارقي الذكاء الاصطناعي</b>.</p>

[![عرض مباشر](https://img.shields.io/badge/▶_Live_demo-n4wrasp.github.io-ffd36b?style=for-the-badge&labelColor=0b0c10)](https://n4wrasp.github.io/?lang=ar)

![Data](https://img.shields.io/badge/data-SANS_ISC_·_CISA_KEV_·_NVD_·_EPSS-3987e5?style=flat-square&labelColor=1d1e22)
![Detection](https://img.shields.io/badge/detection-Sigma_rules-199e70?style=flat-square&labelColor=1d1e22)
![MITRE](https://img.shields.io/badge/MITRE-ATT%26CK_+_ATLAS-ec835a?style=flat-square&labelColor=1d1e22)
![Languages](https://img.shields.io/badge/languages-EN_·_ES_·_RU_·_AR_·_ZH-8f8d86?style=flat-square&labelColor=1d1e22)

<a href="https://n4wrasp.github.io/?lang=ar"><img src="img/zorya-demo.gif" alt="Zorya: كرة أرضية ثلاثية الأبعاد تعرض مصادر الهجمات الحقيقية وثغرات اليوم ونشاط المصائد" width="100%"></a>

<p dir="rtl">🌐 الموقع متاح بخمس لغات: <a href="https://n4wrasp.github.io/?lang=en">English</a> · <a href="https://n4wrasp.github.io/?lang=es">Español</a> · <a href="https://n4wrasp.github.io/?lang=ru">Русский</a> · <a href="https://n4wrasp.github.io/?lang=ar">العربية</a> · <a href="https://n4wrasp.github.io/?lang=zh">中文</a></p>

</div>

---

<div dir="rtl">

## 🌍 ماذا أرى؟

| الطبقة | ماذا تعرض | المصدر |
|---|---|---|
| 🟡 **هجمات حقيقية** | من أين هاجمت أمس أنشط عناوين IP، وأي الدول ترسل أكبر عدد من الهجمات، وأي المنافذ تتعرض لأكبر عدد من الضربات | [SANS Internet Storm Center](https://isc.sans.edu) |
| 🛡️ **ثغرات اليوم الأمنية** | ثغرات CVE تُستغل بالفعل، وثغرات حرجة جديدة، وثغرات في أدوات الذكاء الاصطناعي، مع احتمال استغلالها | [CISA KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)، [NVD](https://nvd.nist.gov)، [FIRST EPSS](https://www.first.org/epss) |
| 🔵 **سارقو الذكاء الاصطناعي** *(محاكاة)* | روبوتات تبحث عن خوادم ذكاء اصطناعي مكشوفة لسرقتها (*LLMjacking*) | مصيدة الذكاء الاصطناعي في Zorya |
| 🟠 **متسللو SSH** *(محاكاة)* | روبوتات تحاول اقتحام خادم وتنفيذ أوامر وتثبيت برامج خبيثة | مصيدة SSH في Zorya |

يُحسب ظل الليل والنهار على الكرة الأرضية من الموقع الحقيقي للشمس. اضغط **«ماذا أرى؟»** في الموقع لدليل من 7 خطوات.

> **صادق منذ التصميم:** الطبقة الذهبية بيانات حقيقية. أما الطبقتان الزرقاء والبرتقالية فمعلَّمتان بوضوح على أنهما محاكاة، كي تبقى الكرة الأرضية حيّة بينما المصائد غير مكشوفة على الإنترنت.

## 🪤 لماذا مصائد للذكاء الاصطناعي؟

يمسح المهاجمون الإنترنت اليوم بحثًا عن **خوادم ذكاء اصطناعي مكشوفة** (Ollama وواجهات API متوافقة مع OpenAI) لاستخدام وحدات GPU الخاصة بالآخرين مجانًا، أو سرقة النماذج، أو إساءة استخدامها في البريد العشوائي والاحتيال. يُسمّى هذا **LLMjacking**.

تتظاهر مصيدة الذكاء الاصطناعي في Zorya بأنها أحد هذه الخوادم. تجيب كأنها حقيقية، وتسجّل كل طلب، وتزرع **رموزًا خادعة (honeytokens)** عندما يحاول أحدهم سرقة تعليماتها المخفية. كما تراقب [CVE-2024-37032 «Probllama»](https://nvd.nist.gov/vuln/detail/CVE-2024-37032)، وهي ثغرة تنفيذ تعليمات برمجية عن بُعد في Ollama.

## 🏗️ المختبر وراء الكرة الأرضية

</div>

```mermaid
flowchart LR
    A["🌐 المهاجمون"] --> S["🖥️ مصيدة SSH/Telnet<br/>(Cowrie)"]
    A --> L["🤖 مصيدة الذكاء الاصطناعي<br/>(API مزيفة لـ Ollama / OpenAI)"]
    S -- سجلات --> C["⚙️ النواة<br/>FastAPI + SQLite"]
    L -- سجلات --> C
    C --> R["📏 محرك Sigma<br/>24 قاعدة + 5 ارتباطات"]
    R --> M["🗺️ MITRE ATT&CK<br/>+ ATLAS"]
    C --> G["📍 GeoIP<br/>(عناوين IP مقتطعة)"]
    M --> W["🌍 كرة أرضية مباشرة<br/>(WebSocket)"]
    G --> W
    F["📰 SANS · CISA · NVD · EPSS"] --> W
```

<div dir="rtl">

- **العزل:** تعمل المصائد ولوحة التحكم على شبكات Docker منفصلة، ولا تملك النواة سوى صلاحية القراءة لسجلات المصائد.
- **محرك الكشف:** قواعد Sigma يقرؤها محرك خاص يدعم المعدِّلات (`contains` و`startswith` و`endswith` و`re` و`cidr` و`all`) والشروط المنطقية وارتباطات Sigma v2 (`event_count` و`value_count`).
- **موقع محصَّن:** سياسة أمان محتوى صارمة (CSP)، والتحقق من سلامة السكربتات الخارجية (SRI)، وعدم استخدام `innerHTML` مع بيانات المهاجم.

### ما الذي يكشفه

| الهجوم | تقنية MITRE |
|---|---|
| تخمين كلمات مرور SSH/Telnet · رش كلمات المرور | `T1110.001` · `T1110.003` |
| الدخول ببيانات اعتماد صالحة | `T1078` |
| تنزيل أدوات وبرامج خبيثة | `T1105` |
| الاستمرار عبر مفاتيح SSH · cron | `T1098.004` · `T1053.003` |
| تعدين العملات المشفرة · روبوتات إنترنت الأشياء من نوع Mirai | `T1496` · `T1059.004` |
| أوامر مموَّهة (base64) | `T1140` |
| حذف سجل الأوامر | `T1070.003` |
| استخدام الخادم كوسيط / نفق SSH | `T1090` |
| البحث عن خوادم الذكاء الاصطناعي واستطلاعها | ATLAS `AML.T0006` |
| استخدام غير مصرّح به للذكاء الاصطناعي (LLMjacking) | ATLAS `AML.T0040` · `AML.T0034` |
| كسر القيود (jailbreak) · حقن الأوامر (prompt injection) | ATLAS `AML.T0054` · `AML.T0051.001` |
| سرقة التعليمات السرية للنظام | ATLAS `AML.T0056` |
| التلاعب بالنماذج · SSRF عند تنزيل النماذج | ATLAS `AML.T0010` · `T1190` |

## 🔒 الخصوصية

لا يُنشر أي عنوان IP كامل أبدًا: يُقتطع كل عنوان إلى `a.b.x.x` قبل أن يصل إلى الصفحة. وتُقرَّب المواقع إلى مستوى المدينة.

## 🧰 التقنيات

`Python` · `FastAPI` · `SQLite` · `Docker Compose` · `Cowrie` · `Sigma` · `MITRE ATT&CK / ATLAS` · `globe.gl` · `Three.js` · `GLSL` (مظلِّل خاص لليل والنهار) · `JavaScript` · `i18n` (خمس لغات مع دعم الكتابة من اليمين إلى اليسار)

## 🙏 شكر وتقدير

الهجمات: [SANS Internet Storm Center](https://isc.sans.edu) · الثغرات: [CISA](https://www.cisa.gov)، [NVD (NIST)](https://nvd.nist.gov)، [FIRST](https://www.first.org/epss) · تحديد الموقع: [DB-IP](https://db-ip.com) (CC BY 4.0) · صور الأرض: [NASA](https://visibleearth.nasa.gov) · الخريطة: [Natural Earth](https://www.naturalearthdata.com) · الكرة الأرضية: [globe.gl](https://globe.gl)

</div>

---

<div align="center">

<p dir="rtl">سُمّيت <b>Zorya</b> تيمّنًا بحارسات الفجر والغسق في الأساطير السلافية، اللواتي يسهرن طوال الليل.<br>
من إعداد <a href="https://github.com/n4wrasp">n4wrasp</a> 🛡️</p>

</div>
