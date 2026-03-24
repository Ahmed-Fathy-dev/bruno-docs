<div dir="rtl">

# Basic Auth

## إيه هو Basic Auth؟

أبسط نوع authentication موجود. بتبعت الـ username والـ password مع كل request في الـ `Authorization` header، بعد ما بيتشفروا بـ Base64.

**شكل الـ header:**
```
Authorization: Basic YWhtZWQ6cGFzc3dvcmQxMjM=
```

الجزء ده `YWhtZWQ6cGFzc3dvcmQxMjM=` هو Base64 لـ `ahmed:password123`.

> **⚠️ ملاحظة:** Base64 مش encryption! أي حد يشوف الـ header يقدر يفك تشفيره. لازم دايماً تستخدم HTTPS مع Basic Auth.

---

## إزاي تعملها في Bruno

### طريقة 1: من الـ UI

1. افتح الـ request
2. روح تاب **Auth**
3. اختار **Basic Auth** من القايمة
4. ادخل الـ Username والـ Password

### طريقة 2: في ملف `.bru`

```
get {
  url: https://httpbin.org/basic-auth/ahmed/password123
  body: none
  auth: basic
}

auth:basic {
  username: ahmed
  password: password123
}
```

---

## مثال عملي مع HTTPBin

HTTPBin عنده endpoint خاص للاختبار:
```
GET https://httpbin.org/basic-auth/{username}/{password}
```

الـ URL نفسه بيحدد الـ credentials المطلوبة. لو بعتهم صح، بيرجع `200 OK`.

**ملف:** `examples/collections/httpbin/auth/basic-auth.bru`

```
meta {
  name: Basic Auth Test
  type: http
  seq: 1
}

get {
  url: {{baseUrl}}/basic-auth/ahmed/password123
  body: none
  auth: basic
}

auth:basic {
  username: ahmed
  password: password123
}
```

**Response ناجح:**
```json
{
  "authenticated": true,
  "user": "ahmed"
}
```

**لو الـ credentials غلط:** بترجع `401 Unauthorized`

---

## Basic Auth على مستوى الـ Collection

لو عندك collection كلها بتستخدم نفس الـ authentication، افتح الـ collection settings وحط الـ auth هناك. كل الـ requests هتاخد الـ auth تلقائياً، ما عدا اللي عنده auth خاص.

---

## في الـ Production

Basic Auth مقبول بس:
- ✅ دايماً مع HTTPS
- ✅ في الـ internal tools والـ admin panels
- ✅ للاختبار والـ development
- ❌ مش للـ public APIs
- ❌ مش بدون HTTPS أبداً

---

← [نظرة عامة](01-auth-overview.md) | [Bearer Token](03-bearer-token.md) →

</div>
