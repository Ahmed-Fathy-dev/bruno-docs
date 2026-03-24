<div dir="rtl">

# نظرة عامة على OpenAPI

## إيه هو OpenAPI؟

**OpenAPI Specification (OAS)** هو standard لوصف REST APIs بصيغة JSON أو YAML. بيحدد:
- الـ endpoints المتاحة
- الـ HTTP methods لكل endpoint
- الـ request parameters والـ body
- الـ response schemas
- الـ authentication methods

---

## OpenAPI vs Swagger

ناس كتير بيخلطوا بينهم:

| | التفاصيل |
|--|---------|
| **Swagger** | الاسم القديم (قبل 2016) |
| **OpenAPI** | الاسم الرسمي بعد 2016 (من OpenAPI Initiative) |
| **Swagger Tools** | أدوات تانية من Smartbear (Swagger UI, Editor) |

عملياً: لما حد يقول "Swagger file" أو "OpenAPI spec"، بيقصد نفس الشيء.

---

## مثال على OpenAPI Spec

```yaml
# openapi.yaml
openapi: "3.0.3"
info:
  title: Users API
  version: "1.0.0"

servers:
  - url: https://api.example.com/v1

paths:
  /users:
    get:
      summary: Get all users
      parameters:
        - name: page
          in: query
          schema:
            type: integer
      responses:
        "200":
          description: List of users
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: "#/components/schemas/User"

    post:
      summary: Create a user
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreateUserRequest"
      responses:
        "201":
          description: User created

components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: integer
        name:
          type: string
        email:
          type: string
          format: email

    CreateUserRequest:
      type: object
      required: [name, email]
      properties:
        name:
          type: string
        email:
          type: string
```

---

## ليه OpenAPI مهم؟

### 1. Documentation تلقائية
```
Spec → Swagger UI → Documentation تفاعلية
```

### 2. Code Generation
```
Spec → OpenAPI Generator → Client SDK (JavaScript, Python, Go...)
```

### 3. Testing تلقائي
```
Spec → Bruno Import → Collection جاهزة للاختبار
```

### 4. Contract Testing
Backend وFrontend بيتفقوا على الـ spec الأول، ثم كل واحد يشتغل مستقل.

---

## إصدارات OpenAPI

| الإصدار | الملاحظات |
|---------|---------|
| Swagger 2.0 | قديم، لسه شائع جداً |
| OpenAPI 3.0.x | الأشيع حالياً |
| OpenAPI 3.1.0 | أحدث، متوافق مع JSON Schema |

Bruno بيدعم استيراد كل الإصدارات دي.

---

← [الفهرس](README.md) | [استيراد OpenAPI](02-import-openapi.md) →

</div>
