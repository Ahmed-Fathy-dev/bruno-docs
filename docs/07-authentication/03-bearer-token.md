<div dir="rtl">

# Bearer Token

## إيه هو Bearer Token؟

الـ client بيبعت token في الـ `Authorization` header مع كل request. الـ server بيتحقق من الـ token ولو صح بيسمح بالـ access.

**شكل الـ header:**
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

الـ Token ده غالباً بيكون **JWT (JSON Web Token)**، بس ممكن يكون أي string عشوائية.

---

## الفرق بين Bearer و Basic

| | Basic Auth | Bearer Token |
|--|-----------|-------------|
| البيانات | username + password | token |
| الصلاحية | دايمة | بتنتهي (expiry) |
| التجديد | مش محتاج | محتاج refresh |
| الأمان | أقل | أكتر |
| الاستخدام | Internal tools | Modern APIs |

---

## إزاي تعملها في Bruno

### في الـ UI

1. روح تاب **Auth**
2. اختار **Bearer Token**
3. ادخل الـ Token

### في ملف `.bru`

```
get {
  url: https://httpbin.org/bearer
  body: none
  auth: bearer
}

auth:bearer {
  token: my-secret-token-here
}
```

---

## مثال عملي مع HTTPBin

```
meta {
  name: Bearer Token Test
  type: http
  seq: 1
}

get {
  url: {{baseUrl}}/bearer
  body: none
  auth: bearer
}

auth:bearer {
  token: my-test-token-12345
}
```

**Response ناجح:**
```json
{
  "authenticated": true,
  "token": "my-test-token-12345"
}
```

---

## استخدام المتغيرات مع Bearer

في الـ real world مش بتكتب الـ token hardcoded في الملف. بدل كده، بتحفظه في متغير:

```
auth:bearer {
  token: {{accessToken}}
}
```

وبتعبي الـ `accessToken` إما من:
- الـ environment variables
- Script بعد الـ login (بنشوف ده في الفصل 09)

---

## مثال: Login → استخدام Token

**الـ flow الطبيعي:**

1. POST /login → بيرجع `access_token`
2. احفظ الـ token في متغير
3. استخدم الـ token في كل الـ requests التانية

```javascript
// Post-request script في request الـ login
const token = res.getBody().access_token;
bru.setVar("accessToken", token);
```

ده بنشوف تفاصيله في فصل الـ Scripting.

---

## الـ Token Expiry

معظم الـ tokens بتنتهي صلاحيتها (مثلاً بعد ساعة). لما الـ token ينتهي، بتاخد `401 Unauthorized`.

الحل:
- إما تعمل login تاني وتاخد token جديد
- أو تستخدم **refresh token** لو الـ API بيدعمه

---

← [Basic Auth](02-basic-auth.md) | [API Key](04-api-key.md) →

</div>
