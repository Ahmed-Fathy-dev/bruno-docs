<div dir="rtl">

# Variable Interpolation

## إيه هو الـ Interpolation؟

هو عملية استبدال `{{variableName}}` بقيمته الفعلية قبل ما الـ request يتبعت. Bruno بيعمل ده تلقائياً.

---

## أين ممكن تستخدم المتغيرات؟

### 1. الـ URL
```
{{baseUrl}}/api/{{apiVersion}}/users/{{userId}}
```

### 2. الـ Headers
```
X-API-Key: {{apiKey}}
X-Request-ID: {{requestId}}
Authorization: Bearer {{accessToken}}
Content-Type: application/{{format}}
```

### 3. الـ Query Parameters
```
params:query {
  page: {{currentPage}}
  limit: {{pageSize}}
  status: {{filterStatus}}
}
```

### 4. الـ Body (JSON)
```json
{
  "userId": "{{userId}}",
  "email": "{{userEmail}}",
  "role": "{{userRole}}",
  "createdAt": "{{timestamp}}"
}
```

### 5. الـ Body (Form Data)
```
body:form {
  username: {{username}}
  password: {{password}}
}
```

### 6. الـ Auth
```
auth:bearer {
  token: {{accessToken}}
}

auth:basic {
  username: {{username}}
  password: {{process.env.PASSWORD}}
}
```

---

## الـ Dynamic Variables

Bruno عنده متغيرات جاهزة بتتولد تلقائياً:

### Random Data
| المتغير | المثال |
|---------|--------|
| `{{$randomFirstName}}` | Ahmed |
| `{{$randomLastName}}` | Mohamed |
| `{{$randomEmail}}` | ahmed@example.com |
| `{{$randomPhoneNumber}}` | +201012345678 |
| `{{$randomInt}}` | 742 |
| `{{$randomUUID}}` | 550e8400-e29b-41d4-a716-446655440000 |
| `{{$randomAlphaNumeric}}` | a3b7x |
| `{{$randomBoolean}}` | true |

### Date & Time
| المتغير | المثال |
|---------|--------|
| `{{$timestamp}}` | 1711234567 (Unix timestamp) |
| `{{$isoTimestamp}}` | 2024-03-24T10:30:00.000Z |
| `{{$randomDatePast}}` | 2023-01-15 |
| `{{$randomDateFuture}}` | 2025-06-20 |

---

## مثال شامل: إنشاء User عشوائي

```
meta {
  name: Create Random User
  type: http
  seq: 1
}

post {
  url: {{baseUrl}}/users
  body: json
  auth: bearer
}

auth:bearer {
  token: {{accessToken}}
}

body:json {
  {
    "firstName": "{{$randomFirstName}}",
    "lastName": "{{$randomLastName}}",
    "email": "{{$randomEmail}}",
    "phone": "{{$randomPhoneNumber}}",
    "age": {{$randomInt}},
    "createdAt": "{{$isoTimestamp}}",
    "id": "{{$randomUUID}}"
  }
}
```

كل مرة بتشغل الـ request، بيبعت بيانات مختلفة تماماً.

**مفيد جداً لـ:**
- Stress testing
- Populating test databases
- Demo data generation

---

## ملاحظات مهمة

### متغير مش موجود
لو Bruno ملاقيش قيمة للمتغير، هيبعت الـ request بالـ placeholder كما هو: `{{unknownVar}}`.

دايماً تأكد من إن الـ variable محفوظة في المكان الصح.

### Nested Variables
Bruno مش بيدعم nested variables:
```
# مش شغّالة
{{config_{{env}}_url}}
```

لو محتاج ده، استخدم script:
```javascript
const env = bru.getVar("env");
const url = bru.getVar(`config_${env}_url`);
bru.setVar("dynamicUrl", url);
```

---

← [Prompt Variables](07-prompt-variables.md) | [Variable Precedence](09-variable-precedence.md) →

</div>
