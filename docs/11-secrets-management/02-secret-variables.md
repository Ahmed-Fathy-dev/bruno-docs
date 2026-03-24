<div dir="rtl">

# Secret Variables

## إيه هي Secret Variables؟

متغيرات خاصة Bruno بيعاملها بشكل مختلف:
- بتظهر كـ `*****` في الـ UI
- **مش** بتتحفظ في ملفات `.bru`
- **مش** بتتحفظ في الـ collection export
- **مش** بتظهر في الـ logs

---

## إنشاء Secret Variable

### من الـ UI

1. افتح الـ Environment settings
2. أضف variable عادي
3. اضغط على أيقونة العين 👁 بجانبه عشان تحوّله لـ secret

أو:
1. اضغط **+** لإضافة variable
2. فعّل **Secret** checkbox

### في الـ Environment File

```
vars {
  baseUrl: https://api.example.com
}

vars:secret [
  apiKey,
  dbPassword,
  jwtSecret
]
```

الـ `vars:secret` بيحدد أسماء المتغيرات السرية. القيم نفسها مش بتتحفظ في الملف - Bruno بيطلبها منك لما تفتح الـ collection.

---

## استخدام Secret Variables

بالظبط زي أي متغير تاني:

```
auth:bearer {
  token: {{apiKey}}
}

auth:basic {
  username: {{dbUser}}
  password: {{dbPassword}}
}
```

---

## Secret Variables في الـ UI

في الـ request panel، لما تشوف الـ headers أو الـ auth:
- القيم السرية بتظهر كـ `*****`
- حتى في الـ Console logs مش بتظهر

---

## الفرق بين Secret Variable و عادي

| | Variable عادي | Secret Variable |
|--|--------------|----------------|
| في الـ .bru file | ✅ موجود | ❌ مش موجود |
| في Git | ✅ محفوظ | ❌ مش محفوظ |
| في الـ UI | بيظهر | `*****` |
| في الـ logs | بيظهر | مخفي |
| في الـ export | ✅ | ❌ |

---

## ملاحظة مهمة

Secret Variables في Bruno بتتحفظ محلياً في Bruno's storage (مش في الملفات). يعني:
- لو حد تاني clone الـ repo، محتاج يضيف قيم الـ secrets يدوياً
- عادةً بتوفرله `.env.example` أو documentation بيقولو إيه الـ secrets المطلوبة

---

## بيستخدمها فين؟

```javascript
// في الـ script
const apiKey = bru.getSecretVar("apiKey");
const token = bru.getSecretVar("authToken");

req.setHeader("X-API-Key", apiKey);
```

---

← [نظرة عامة](01-secrets-overview.md) | [.env File](03-dotenv-file.md) →

</div>
