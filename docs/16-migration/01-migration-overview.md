<div dir="rtl">

# نظرة عامة على الهجرة

## ليه ناس بتنقل لـ Bruno؟

### Postman وتغييرات الـ Free Plan

Postman قيّد وغيّر الـ free team collaboration أكثر من مرة. الفرق الكبيرة محتاجة تدفع للتعاون الكامل - راجع [postman.com/pricing](https://www.postman.com/pricing) للسياسة الحالية.

### أسباب تانية

| السبب | التفاصيل |
|-------|---------|
| **Privacy** | Postman بيحفظ الـ collections على سيرفراته |
| **Vendor lock-in** | صعب تنقل بياناتك لأداة تانية |
| **Git integration** | Bruno offline-first + Git native |
| **Open source** | Bruno مفتوح المصدر |
| **Performance** | Bruno أخف وأسرع |
| **No account needed** | Bruno بيشتغل بدون حساب |

---

## الأدوات اللي Bruno بيدعم الهجرة منها

| الأداة | طريقة الهجرة |
|--------|-------------|
| **Postman** | تصدير JSON v2.1 ← Import في Bruno |
| **Insomnia** | تصدير JSON ← Import في Bruno |
| **OpenAPI/Swagger** | Import مباشر |
| **WSDL (SOAP)** | Import مباشر |
| **Thunder Client** | OpenAPI export ← Import في Bruno |
| **Hoppscotch** | OpenAPI export ← Import في Bruno |

---

## ماذا يتنقل وماذا لا؟

### بيتنقل ✅
- الـ requests (URL, method, headers, body)
- الـ folders و collections
- الـ environments والـ variables
- الـ query/path parameters
- الـ authentication settings
- الـ pre/post scripts (مع تعديلات بسيطة)

### مش بيتنقل تلقائياً ❌
- الـ test results
- الـ mock servers
- الـ monitoring schedules
- بعض الـ Postman-specific variables

---

← [الفهرس](README.md) | [الهجرة من Postman](02-from-postman.md) →

</div>
