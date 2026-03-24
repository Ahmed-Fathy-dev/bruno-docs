<div dir="rtl">

# نظرة عامة على Scripting

## ليه محتاج Scripts؟

Bruno مش بس HTTP client بيبعت requests. بقدرة الـ scripts، تقدر تعمل حاجات زي:

- **حفظ token** من الـ login response وتمريره للـ requests التانية
- **توليد signature** أو encrypted headers قبل الإرسال
- **التحقق** من الـ response تلقائياً
- **ربط الـ requests** ببعض (chaining) - request بيعتمد على نتيجة request قبله
- **Logging** وتتبع البيانات أثناء التطوير

---

## نوعين من الـ Scripts

### Pre-request Script
بيشتغل **قبل** إرسال الـ request.

**بيستخدم لـ:**
- تعديل الـ URL أو الـ headers ديناميكياً
- توليد timestamps أو signatures
- التحقق من وجود متغيرات ضرورية
- تعيين random data للـ body

### Post-response Script
بيشتغل **بعد** ما الـ response يرجع.

**بيستخدم لـ:**
- حفظ tokens أو IDs من الـ response
- Logging وDebugging
- كتابة assertions (اختبارات)
- تجهيز بيانات للـ request الجاي

---

## مستويات الـ Scripts

ممكن تكتب scripts على 3 مستويات:

```
Collection Scripts        ← بتشتغل مع كل request في الـ collection
  └── Folder Scripts      ← بتشتغل مع كل request في الـ folder
        └── Request Scripts ← خاصة بـ request واحد
```

---

## Sandbox Modes

Bruno عنده نوعين من البيئات:

### Safe Mode (الافتراضي) 🟢
- بيشغّل الـ scripts في بيئة محدودة
- مش بيسمح بـ `require()` أو `import` من خارج المكتبات المدمجة
- أأمن للـ shared collections
- المكتبات المتاحة: `axios`, `chai`, `moment`, `uuid`, وغيرهم

### Developer Mode 🟠
- صلاحيات كاملة - `require()` أي package
- بيستخدم Node.js modules عادية
- مش مستحسن للـ collections اللي بتشاركها مع ناس تانية
- بيفعّله من: Bruno Settings → **Developer Mode**

---

## هيكل الـ Script في `.bru`

```
meta {
  name: My Request
  type: http
  seq: 1
}

get {
  url: {{baseUrl}}/users
}

script:pre-request {
  // This runs before the request is sent
  console.log("About to send request to:", req.getUrl());
}

script:post-response {
  // This runs after the response is received
  console.log("Response status:", res.getStatus());
}
```

---

## الـ Console

كل اللي بتعمله `console.log()` بيظهر في Bruno في الـ **Console** panel في أسفل الشاشة.

مفيد جداً لـ debugging.

---

← [الفهرس](README.md) | [ترتيب تنفيذ الـ Scripts](02-script-flow.md) →

</div>
