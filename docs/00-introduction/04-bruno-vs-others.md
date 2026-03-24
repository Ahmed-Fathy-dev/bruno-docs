<div dir="rtl">

# Bruno مقابل الأدوات التانية

> 🟢 مبتدئ

---

## مقارنة سريعة

قبل ما ندخل في تفاصيل Bruno، مهم تعرف إيه اللي بيميزه عن الأدوات التانية.

### الجدول المختصر

| المعيار | Bruno | Postman | Insomnia |
|---------|-------|---------|----------|
| **السعر** | مجاني | $9-49/شهر | مجاني (Core) |
| **التخزين** | محلي على جهازك | cloud | محلي أو cloud |
| **بيشتغل Offline** | بالكامل | محدود | نعم |
| **Git-Native** | نعم | لا | اختياري |
| **مفتوح المصدر** | نعم | لا | نعم |
| **محتاج حساب** | لا | نعم | لا |
| **Collection Runner** | بدون حدود | محدود في المجاني | متاح |
| **البروتوكولات** | REST, GraphQL, gRPC, WebSocket, SOAP | REST, GraphQL, SOAP, WebSocket | REST, GraphQL, gRPC, WebSocket |

---

## ليه تختار Bruno؟

### 1. الخصوصية والأمان
بياناتك مش بتروح أي server. كل حاجة على جهازك. ده مهم لو شغال على APIs فيها بيانات حساسة.

### 2. التعاون عبر Git
بدل ما تدفع اشتراك شهري عشان الفريق يشتغل مع بعض، استخدم Git اللي أصلاً الفريق بيستخدمه للكود.

### 3. بساطة الاستخدام
مفيش login، مفيش onboarding، مفيش tutorials إجبارية. فتحته → اشتغلت.

### 4. ملفات مقروءة
ملفات `.bru` نصية وواضحة. تقدر تعمل code review على الـ API changes في الـ Pull Request.

### 5. مجاني فعلاً
الإصدار المجاني فيه كل اللي محتاجه:
- Unlimited requests
- Unlimited collection runs
- Environments
- Scripting
- Testing
- CLI

---

## امتى ممكن تحتاج أداة تانية؟

بنكون صريحين:

| الحالة | الأداة الأنسب |
|--------|---------------|
| محتاج API design-first مع مواصفات OpenAPI متقدمة | **Swagger / SwaggerHub** |
| محتاج mock servers متقدمة مع monitoring | **Postman** |
| محتاج أداة في الـ browser بدون تثبيت | **Hoppscotch** |
| محتاج AI-powered test generation | **Apidog** |
| محتاج MQTT protocol support | **Hoppscotch** |

> 💡 **ملاحظة:** فيه فصل كامل فيه [مقارنة تفصيلية مع كل الأدوات](../20-tools-comparison/) لو عايز تتعمق أكتر.

---

## قصة مهمة: Postman وسياسة الـ Free Plan

Postman غيّر سياسة الـ free team collaboration أكثر من مرة، وبيقيّد ميزات التعاون في الـ free tier. راجع دايماً [postman.com/pricing](https://www.postman.com/pricing) للسياسة الحالية.

النتيجة: ناس كتير بتدور على بدائل. Bruno بيقدم التعاون الكامل من خلال Git مجاناً بدون أي قيود.

---

← [واجهة المستخدم](./03-ui-overview.md) | [المجتمع والدعم](./05-community.md) →

</div>
