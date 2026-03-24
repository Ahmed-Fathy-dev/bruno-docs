<div dir="rtl">

<div align="center">

# 📘 توثيق Bruno بالعربي

### دليلك الشامل لاحتراف Bruno API Client

[![Bruno](https://img.shields.io/badge/Bruno-API%20Client-orange?style=for-the-badge)](https://www.usebruno.com/)
[![License](https://img.shields.io/badge/License-CC--BY--4.0-blue?style=for-the-badge)](./LICENSE)
[![Language](https://img.shields.io/badge/اللغة-العربية-green?style=for-the-badge)](#)

</div>

---

## إيه المشروع ده؟

ده توثيق شامل بالعربي لـ **Bruno** - الـ API client المفتوح المصدر اللي بيشتغل offline وبيحفظ كل حاجة على جهازك كملفات عادية تقدر تعمللها Git push/pull.

التوثيق ده بيغطي كل مميزات Bruno من الصفر لحد المستوى المتقدم، مع أمثلة عملية تقدر تجربها مباشرة.

---

## ليه Bruno؟

| المشكلة | الحل مع Bruno |
|---------|---------------|
| Postman بيحفظ بياناتك على السحابة | Bruno بيحفظ كل حاجة **على جهازك** |
| محتاج اشتراك مدفوع عشان الفريق يشتغل | Bruno بيستخدم **Git** - مجاناً |
| مش بيشتغل من غير إنترنت | Bruno **offline-first** بالكامل |
| ملفات مقفولة مش بتقدر تقرأها | Bruno بيستخدم **ملفات نصية** واضحة |

---

## جدول المحتويات

### 🟢 المستوى المبتدئ

| # | الفصل | الوصف |
|---|--------|-------|
| 00 | [المقدمة](./docs/00-introduction/) | إيه هو Bruno + التثبيت + الواجهة |
| 01 | [البداية](./docs/01-getting-started/) | أول workspace + collection + request |
| 02 | [إرسال الطلبات](./docs/02-sending-requests/) | HTTP Methods + Headers + Body + Response |

### 🟡 المستوى المتوسط

| # | الفصل | الوصف |
|---|--------|-------|
| 03 | [GraphQL](./docs/03-graphql/) | Queries + Mutations + Variables + Subscriptions |
| 04 | [gRPC](./docs/04-grpc/) | Proto Files + Unary + Streaming |
| 05 | [WebSocket](./docs/05-websocket/) | اتصال ثنائي الاتجاه + رسائل |
| 06 | [SOAP](./docs/06-soap/) | WSDL + SOAP Requests |
| 07 | [المصادقة](./docs/07-authentication/) | Basic Auth → OAuth 2.0 (كل الأنواع) |
| 08 | [المتغيرات](./docs/08-variables/) | 7 أنواع + الأولوية + Interpolation |
| 16 | [الهجرة من أدوات تانية](./docs/16-migration/) | من Postman / Insomnia / OpenAPI |
| 17 | [التوثيق داخل Bruno](./docs/17-documentation/) | كتابة documentation للـ APIs |

### 🟠 المستوى المتقدم

| # | الفصل | الوصف |
|---|--------|-------|
| 09 | [السكريبتات](./docs/09-scripting/) | Pre/Post Scripts + Request Chaining + مكتبات |
| 10 | [الاختبارات](./docs/10-testing/) | Assertions + Test Scripts + Data-driven Testing |
| 11 | [إدارة الأسرار](./docs/11-secrets-management/) | Secret Vars + .env + Vault + AWS + Azure |
| 12 | [لغة Bru](./docs/12-bru-language/) | صيغة ملفات Bruno بالتفصيل |
| 13 | [سطر الأوامر](./docs/13-cli/) | CLI + CI/CD + GitHub Actions + Jenkins |
| 14 | [تكامل Git](./docs/14-git-integration/) | التعاون عبر GitHub / GitLab / Bitbucket |
| 15 | [OpenAPI](./docs/15-openapi/) | استيراد + تصدير + مزامنة |
| 18 | [التصحيح](./docs/18-debugging/) | DevTools + Timeline + استكشاف الأخطاء |

### 🔴 مستوى خبير

| # | الفصل | الوصف |
|---|--------|-------|
| 19 | [مواضيع متقدمة](./docs/19-advanced/) | AI Agents + Enterprise + Visualization + VS Code |

### 📊 مرجعي

| # | الفصل | الوصف |
|---|--------|-------|
| 20 | [مقارنة الأدوات](./docs/20-comparison/) | Bruno vs Postman vs Apidog vs Swagger vs Insomnia |
| 21 | [الملاحق](./docs/21-appendix/) | اختصارات + FAQ + مصادر |
| - | [قاموس المصطلحات](./glossary/) | شرح المصطلحات التقنية |

---

## الأمثلة العملية

التوثيق ده فيه أمثلة عملية جاهزة تقدر تستوردها مباشرة في Bruno:

| المجموعة | الـ API | الاستخدام |
|----------|---------|-----------|
| [JSONPlaceholder](./examples/collections/jsonplaceholder/) | `jsonplaceholder.typicode.com` | CRUD كامل + Testing |
| [ReqRes](./examples/collections/reqres/) | `reqres.in` | Authentication + Pagination |
| [HTTPBin](./examples/collections/httpbin/) | `httpbin.org` | كل HTTP Methods + Auth |
| [PokéAPI](./examples/collections/pokeapi/) | `pokeapi.co/api/v2` | بيانات متداخلة |
| [REST Countries](./examples/collections/rest-countries/) | `restcountries.com/v3.1` | فلترة + Query Params |
| [Dog API](./examples/collections/dog-api/) | `dog.ceo/api` | طلبات GET بسيطة |
| [Open-Meteo](./examples/collections/open-meteo/) | `api.open-meteo.com` | بيانات طقس بدون مصادقة |

### إزاي تستخدم الأمثلة؟

1. افتح Bruno
2. اختار **Open Collection**
3. روح للمجلد `examples/collections/` واختار المجموعة
4. جرّب!

---

## المساهمة

عايز تساهم؟ اقرأ [دليل المساهمة](./CONTRIBUTING.md).

---

## الترخيص

المحتوى ده مرخص تحت [CC-BY-4.0](./LICENSE).

---

<div align="center">

**Bruno** هو مشروع مفتوح المصدر من [usebruno.com](https://www.usebruno.com/)

هذا التوثيق هو مشروع مجتمعي مستقل وغير تابع رسمياً لـ Bruno

</div>

</div>
