<div dir="rtl">

# الهجرة من Insomnia

## ليه ناس بتنقل من Insomnia؟

في 2023، Kong (الشركة المالكة لـ Insomnia) غيّرت الـ pricing model وألزمت المستخدمين بـ cloud sync. ناس كتير انتقلت لـ Bruno حفاظاً على الـ privacy والـ offline-first workflow.

---

## الخطوات

### الخطوة 1: تصدير من Insomnia

1. افتح Insomnia
2. اضغط على اسم الـ collection
3. اختار **Export**
4. اختار **Insomnia v4 (JSON)**
5. احفظ الملف

---

### الخطوة 2: استيراد في Bruno

1. في Bruno: **Import Collection**
2. اختار **Insomnia v4**
3. ارفع الملف
4. اضغط **Import**

---

## ما بيتنقل من Insomnia

| العنصر | الحالة |
|--------|--------|
| Requests | ✅ كاملة |
| Folders | ✅ |
| Environments | ✅ |
| Authentication | ✅ |
| Headers | ✅ |
| Query Parameters | ✅ |
| Body (JSON, Form, XML) | ✅ |
| Pre-request scripts | ⚠️ جزئياً |
| Tests | ⚠️ محتاج مراجعة |
| GraphQL Requests | ✅ |

---

## ترجمة Insomnia Scripts

Insomnia بيستخدم API مختلف شوية:

```javascript
// Insomnia
const response = await insomnia.send();
const token = response.json().access_token;
insomnia.environment.set("token", token);
```

```javascript
// Bruno
// الـ response تلقائياً متاح كـ res
const token = res.getBody().access_token;
bru.setEnvVar("token", token);
```

---

## الهجرة من OpenAPI / WSDL

### من OpenAPI
بتعملها مباشرة كما شرحنا في [فصل OpenAPI](../15-openapi/README.md):
1. **Import Collection** → **OpenAPI v3**
2. ارفع الملف أو ادخل الـ URL

---

### من WSDL (SOAP)

1. في Bruno: **Import Collection**
2. اختار **WSDL**
3. ارفع ملف `.wsdl` أو ادخل الـ URL

Bruno بيولّد requests لكل operation في الـ WSDL مع:
- الـ SOAP Envelope الصحيحة
- الـ required headers
- Placeholder values للـ parameters

---

## نصايح عامة للهجرة

### 1. ابدأ بـ Collection صغيرة
مش لازم تنقل كل حاجة مرة واحدة. ابدأ بـ collection واحدة وتأكد إن كل حاجة شغالة.

### 2. اختبر بعد الهجرة
شغّل كل request وتأكد إنه بيرجع نفس النتائج.

### 3. راجع الـ Scripts
Scripts هي الجزء اللي بيحتاج أكتر attention. راجعها واحدة واحدة.

### 4. أعد تنظيم الـ Collections
فرصة كويسة تعيد تنظيم الـ requests بشكل أحسن.

### 5. أضف .gitignore
بعد الهجرة، حوّل الـ collection لـ Git repository.

---

## خلاصة المرحلة 8

| الفصل | الملخص |
|-------|--------|
| **Git Integration** | كل حاجة ملفات عادية → Git مجاني للتعاون |
| **OpenAPI** | Import/Export لـ API specs + API-first development |
| **Migration** | هجرة سهلة من Postman/Insomnia/OpenAPI/WSDL |

---

← [الهجرة من Postman](02-from-postman.md) | [الفصل 17 - التوثيق داخل Bruno](../17-documentation/README.md) →

</div>
