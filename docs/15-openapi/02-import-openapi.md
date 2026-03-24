<div dir="rtl">

# استيراد OpenAPI في Bruno

## الخطوات

1. في Bruno، افتح الـ menu الرئيسي
2. اختار **Import Collection**
3. اختار **OpenAPI v3** أو **Swagger v2**
4. ارفع الملف (JSON أو YAML) أو ادخل URL
5. اضغط **Import**

Bruno هيولّد collection كاملة مع:
- Folder لكل group من الـ endpoints
- Request لكل operation
- Parameters وBody جاهزين
- Assertions أساسية

---

## مثال: Petstore API

Petstore هو الـ API المستخدم في أمثلة OpenAPI. الـ spec متاح مجاناً.

**URL للاستيراد:**
```
https://petstore3.swagger.io/api/v3/openapi.json
```

بعد الاستيراد، Bruno بيولّد:
```
petstore/
├── collection.bru
├── pet/
│   ├── add-pet.bru              ← POST /pet
│   ├── update-pet.bru           ← PUT /pet
│   ├── find-pets-by-status.bru  ← GET /pet/findByStatus
│   ├── find-pets-by-tags.bru    ← GET /pet/findByTags
│   ├── get-pet-by-id.bru        ← GET /pet/{petId}
│   ├── update-pet-by-id.bru     ← POST /pet/{petId}
│   └── delete-pet.bru           ← DELETE /pet/{petId}
├── store/
│   ├── get-inventory.bru        ← GET /store/inventory
│   ├── place-order.bru          ← POST /store/order
│   ├── get-order-by-id.bru      ← GET /store/order/{orderId}
│   └── delete-order.bru         ← DELETE /store/order/{orderId}
└── user/
    ├── create-user.bru          ← POST /user
    ├── login.bru                ← GET /user/login
    └── logout.bru               ← GET /user/logout
```

---

## شكل الـ Request بعد الاستيراد

```
meta {
  name: Add Pet
  type: http
  seq: 1
}

post {
  url: {{baseUrl}}/pet
  body: json
  auth: none
}

body:json {
  {
    "id": 0,
    "name": "doggie",
    "category": {
      "id": 0,
      "name": "string"
    },
    "photoUrls": ["string"],
    "tags": [{"id": 0, "name": "string"}],
    "status": "available"
  }
}
```

Bruno بيولّد الـ body من الـ schema في الـ spec مع قيم placeholder.

---

## بعد الاستيراد: محتاج تعمل إيه؟

### 1. إعداد الـ Environment
البيانات المستوردة مش بتحتوي قيم حقيقية. أنشئ environment:

```
environments/development.bru:
vars {
  baseUrl: https://petstore3.swagger.io/api/v3
}
```

### 2. إضافة Auth
لو الـ API بتطلب auth، ضيفها في الـ collection settings.

### 3. تعديل الـ Body Values
استبدل الـ placeholder values بقيم حقيقية أو متغيرات.

### 4. إضافة Tests
الـ import بيجيب assertions أساسية. ممكن تضيف أكتر.

---

## استيراد من URL مباشرة

بعض الـ frameworks بتخدم الـ spec تلقائياً:

```
# Swagger UI endpoint
https://api.example.com/swagger.json
https://api.example.com/v3/api-docs
https://api.example.com/openapi.yaml

# FastAPI
https://api.example.com/openapi.json

# NestJS
https://api.example.com/api-json
```

---

← [نظرة عامة](01-openapi-overview.md) | [تصدير OpenAPI](03-export-openapi.md) →

</div>
