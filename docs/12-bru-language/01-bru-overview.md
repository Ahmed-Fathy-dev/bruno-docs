<div dir="rtl">

# نظرة عامة على لغة Bru

## ليه Bruno عمل لغة خاصة؟

### المشكلة مع JSON

Postman بيحفظ الـ collections كـ JSON:

```json
{
  "info": {
    "name": "My Collection",
    "_postman_id": "abc-123",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [{
    "name": "Get Users",
    "request": {
      "method": "GET",
      "header": [{"key": "Authorization", "value": "Bearer {{token}}"}],
      "url": {
        "raw": "{{baseUrl}}/users",
        "host": ["{{baseUrl}}"],
        "path": ["users"]
      }
    }
  }]
}
```

**المشاكل:**
- صعب القراءة
- الـ Git diff مش واضح
- أي تغيير بسيط بيولّد diff كبير ومعقد

---

### الحل: لغة Bru

نفس الـ request في `.bru`:

```
meta {
  name: Get Users
  type: http
  seq: 1
}

get {
  url: {{baseUrl}}/users
  body: none
  auth: bearer
}

auth:bearer {
  token: {{token}}
}
```

**المميزات:**
- سهل القراءة
- الـ Git diff واضح ومفيد
- مصممة خصيصاً لـ API requests
- كل تغيير في السطور يعبّر عن تغيير حقيقي

---

## مقارنة Bru vs JSON vs YAML

**تغيير الـ URL مثلاً:**

**JSON diff:**
```diff
- "raw": "{{baseUrl}}/users",
- "host": ["{{baseUrl}}"],
- "path": ["users"]
+ "raw": "{{baseUrl}}/api/v2/users",
+ "host": ["{{baseUrl}}"],
+ "path": ["api", "v2", "users"]
```

**Bru diff:**
```diff
- url: {{baseUrl}}/users
+ url: {{baseUrl}}/api/v2/users
```

---

## الـ Bru File في Git

لأن `.bru` files بـ plain text بسيطة:
- `git diff` بيظهر تغييرات واضحة
- `git blame` بيقولك مين غيّر الـ request
- `git log` بيكون له معنى حقيقي
- **Code review** أصبح ممكن وفعّال

---

## إصدارات الصيغة

- **Bru v1**: الصيغة الأصلية (`.bru` files)
- **YAML format**: Bruno 3.0+ بدأ يدعم YAML للـ collection.bru

---

← [الفهرس](README.md) | [صيغة Bru](02-bru-syntax.md) →

</div>
