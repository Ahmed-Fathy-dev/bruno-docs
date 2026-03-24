<div dir="rtl">

# إيه هو Bruno؟

> 🟢 مبتدئ

---

## المشكلة

تخيل إنك backend developer وشغال على API فيه 50 endpoint...

كل يوم بتعمل نفس الحاجة:
- بتفتح الـ browser أو أداة زي Postman
- بتكتب الـ URL
- بتضيف الـ headers
- بتبعت الـ request
- بتشوف الـ response

لحد هنا تمام. بس المشكلة بتبدأ لما:

1. **الفريق محتاج يشتغل على نفس الـ APIs** → في Postman لازم كلكم تعملوا حسابات وتشتركوا في plan مدفوع
2. **بياناتك على السحابة** → الـ API keys والـ tokens بتاعتك محفوظة على servers شركة تانية
3. **مفيش version control** → مش بتقدر تعمل Git diff أو code review على الـ API requests
4. **مش بيشتغل offline** → لو الإنترنت فصل مش هتقدر تشتغل

---

## الحل: Bruno

**Bruno** هو API client مفتوح المصدر اتعمل عشان يحل المشاكل دي كلها.

### الفكرة ببساطة

Bruno بيحفظ كل الـ requests بتاعتك كـ **ملفات نصية عادية** على جهازك. يعني:
- الـ requests بتتحفظ كملفات `.bru`
- الـ environments بتتحفظ كملفات `.bru`
- كل حاجة على **جهازك أنت** مش على cloud

وبما إنها ملفات عادية → تقدر تعمللها `git add` و `git commit` و `git push` زي أي كود عادي!

---

## المميزات الأساسية

### 1. Offline-First
Bruno بيشتغل **بالكامل** من غير إنترنت. مفيش حساب، مفيش تسجيل دخول، مفيش cloud sync.

### 2. Git-Native
الـ collections بتتحفظ كملفات نصية → تقدر تستخدم Git للتعاون مع الفريق مجاناً.

### 3. مفتوح المصدر
الكود كله متاح على GitHub. تقدر تشوفه، تعدله، وتساهم فيه.

### 4. بروتوكولات متعددة
مش بس REST - Bruno بيدعم:

| البروتوكول | الوصف |
|-----------|-------|
| **REST** | الـ HTTP APIs العادية |
| **GraphQL** | Queries + Mutations + Subscriptions |
| **gRPC** | بروتوكول Google السريع |
| **WebSocket** | اتصال ثنائي الاتجاه |
| **SOAP** | الـ XML-based APIs القديمة |

### 5. Scripting كامل
تقدر تكتب JavaScript scripts تشتغل قبل وبعد كل request:
- توليد tokens
- حفظ بيانات من الـ response
- ربط requests مع بعض

### 6. اختبارات مدمجة
تقدر تكتب اختبارات للـ APIs بتاعتك:
- بدون كود (Declarative Assertions)
- بالكود (JavaScript + Chai)
- مع بيانات (Data-driven Testing من CSV/JSON)

---

## Bruno بالأرقام

| الرقم | الوصف |
|-------|-------|
| [شوف العدد الحالي](https://github.com/usebruno/bruno/stargazers) | نجمة على GitHub |
| 5 | بروتوكولات مدعومة (REST, GraphQL, gRPC, WebSocket, SOAP) |
| مجاني | للأفراد والفرق عبر Git |

> الأرقام بتتغير باستمرار - شوف [github.com/usebruno/bruno](https://github.com/usebruno/bruno) للإحصاءات الحالية.

---

## الإصدارات

Bruno فيه 3 إصدارات:

| الإصدار | الوصف |
|---------|-------|
| **Free** | كل الأساسيات: requests, environments, scripting, testing, CLI |
| **Pro** | Git GUI متقدم (commit, push, branching) + ميزات إضافية |
| **Ultimate** | كل حاجة + Secret managers (Vault, AWS, Azure) + Postman data export |

> 💡 **ملاحظة:** الإصدار المجاني كافي جداً للاستخدام الشخصي وحتى للفرق الصغيرة اللي بتستخدم Git من الـ terminal.

---

## إيه الفصل الجاي؟

في الفصل الجاي هنثبت Bruno ونشوف الواجهة بتاعته.

---

← [فهرس الفصل](./README.md) | [التثبيت](./02-installation.md) →

</div>
