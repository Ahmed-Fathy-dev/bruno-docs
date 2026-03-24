<div dir="rtl">

# نظرة عامة على المتغيرات

## المشكلة

تخيل عندك 50 request في الـ collection، كل واحد فيهم الـ base URL:

```
https://api.myapp.com/users
https://api.myapp.com/products
https://api.myapp.com/orders
...
```

لو احتجت تغير الـ URL (مثلاً من staging لـ production)، هتغير 50 request يدوياً؟

**ده مش معقول.** المتغيرات هي الحل.

---

## الحل: Variables

```
{{baseUrl}}/users
{{baseUrl}}/products
{{baseUrl}}/orders
```

دلوقتي الـ `baseUrl` محفوظ في مكان واحد. لما تغيره، كل الـ requests بتتغير تلقائياً.

---

## أين ممكن تستخدم المتغيرات؟

في **أي مكان** في الـ request:

**الـ URL:**
```
{{baseUrl}}/users/{{userId}}
```

**الـ Headers:**
```
Authorization: Bearer {{accessToken}}
X-API-Version: {{apiVersion}}
```

**الـ Body:**
```json
{
  "userId": "{{userId}}",
  "email": "{{userEmail}}"
}
```

**الـ Query Parameters:**
```
?page={{page}}&limit={{pageSize}}
```

---

## صيغة المتغيرات

المتغير دايماً بين double curly braces:
```
{{variableName}}
```

**حساسة للحروف الكبيرة والصغيرة:**
- `{{baseUrl}}` ≠ `{{BaseUrl}}` ≠ `{{BASEURL}}`

---

## أنواع المتغيرات (7 أنواع)

Bruno عنده 7 أنواع، هنشوف كل نوع بالتفصيل في الملفات الجاية:

| النوع | الوصف |
|-------|-------|
| **Runtime Variables** | بتتعمل بالـ scripts مؤقتاً |
| **Request Variables** | خاصة بـ request واحد |
| **Folder Variables** | خاصة بفولدر |
| **Collection Variables** | خاصة بالـ collection كلها |
| **Environment Variables** | حسب الـ environment المختار |
| **Global Variables** | متاحة في كل الـ collections |
| **Process Env** | من ملف `.env` على جهازك |

---

← [الفهرس](README.md) | [أنواع المتغيرات](02-variable-types.md) →

</div>
