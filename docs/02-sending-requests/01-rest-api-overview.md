<div dir="rtl">

# نظرة عامة على REST API

> 🟢 مبتدئ

---

## إيه هو الـ API؟

تخيل إنك قاعد في مطعم:
- **انت** (العميل / Client) → عايز أكل
- **الويتر** (الـ API) → بياخد طلبك ويوصله للمطبخ ويرجعلك بالأكل
- **المطبخ** (الـ Server) → بيجهز الطلب

الـ API بيعمل نفس الدور بالظبط بين التطبيق بتاعك والـ server.

---

## إيه هو REST؟

**REST** (Representational State Transfer) هو أسلوب تصميم APIs. مش بروتوكول ومش لغة - هو مجموعة **قواعد واتفاقات** بيمشي عليها المطورين.

### القواعد الأساسية:

#### 1. كل حاجة Resource
الـ API بيتعامل مع **resources** (موارد). كل resource ليه URL خاص بيه:

<div dir="ltr">

```
/users          ← Resource: المستخدمين
/posts          ← Resource: البوستات
/comments       ← Resource: التعليقات
/users/1        ← Resource: مستخدم معين (ID = 1)
/users/1/posts  ← Resource: بوستات مستخدم معين
```

</div>

#### 2. الـ HTTP Methods بتحدد العملية

| Method | العملية | مثال |
|--------|---------|------|
| **GET** | اقرأ / هات | هات كل المستخدمين |
| **POST** | اعمل / أنشئ | اعمل مستخدم جديد |
| **PUT** | عدّل (كامل) | عدّل كل بيانات المستخدم |
| **PATCH** | عدّل (جزء) | غيّر اسم المستخدم بس |
| **DELETE** | امسح | امسح المستخدم ده |

#### 3. الـ Response بيرجع Status Code

| النطاق | المعنى |
|--------|--------|
| **2xx** | نجاح ✅ |
| **3xx** | تحويل ↪️ |
| **4xx** | غلطة منك ❌ |
| **5xx** | غلطة من السيرفر 💥 |

---

## مكونات الـ HTTP Request

كل request بيتكون من:

<div dir="ltr">

```
┌─────────────────────────────────────────────────┐
│  Method    URL                                   │
│  POST      https://api.example.com/users         │
├─────────────────────────────────────────────────┤
│  Headers                                         │
│  Content-Type: application/json                  │
│  Authorization: Bearer eyJhbGci...               │
├─────────────────────────────────────────────────┤
│  Body                                            │
│  {                                               │
│    "name": "Ahmed",                              │
│    "email": "ahmed@example.com"                  │
│  }                                               │
└─────────────────────────────────────────────────┘
```

</div>

| الجزء | الوصف | مطلوب؟ |
|-------|-------|--------|
| **Method** | نوع العملية (GET, POST, ...) | دايماً |
| **URL** | عنوان الـ endpoint | دايماً |
| **Headers** | معلومات إضافية | حسب الحالة |
| **Body** | البيانات اللي بتبعتها | في POST/PUT/PATCH |

---

## مكونات الـ HTTP Response

<div dir="ltr">

```
┌─────────────────────────────────────────────────┐
│  Status: 201 Created                             │
├─────────────────────────────────────────────────┤
│  Headers                                         │
│  Content-Type: application/json                  │
│  X-Request-Id: abc-123                           │
├─────────────────────────────────────────────────┤
│  Body                                            │
│  {                                               │
│    "id": 101,                                    │
│    "name": "Ahmed",                              │
│    "email": "ahmed@example.com"                  │
│  }                                               │
└─────────────────────────────────────────────────┘
```

</div>

---

## REST vs GraphQL vs gRPC

| المعيار | REST | GraphQL | gRPC |
|---------|------|---------|------|
| **الصيغة** | JSON (غالباً) | JSON | Protocol Buffers (binary) |
| **الـ Endpoints** | endpoint لكل resource | endpoint واحد | service methods |
| **البيانات** | السيرفر بيحدد | انت بتحدد | معرّفة في proto file |
| **السرعة** | جيدة | جيدة | أسرع |
| **الانتشار** | الأكثر | متوسط | microservices |

> 💡 **في التوثيق ده** هنركز على REST في الفصل ده. GraphQL و gRPC ليهم فصول مستقلة.

---

## الـ APIs اللي هنستخدمها في الأمثلة

| الـ API | الرابط | ليه بنستخدمه |
|---------|--------|-------------|
| **JSONPlaceholder** | `jsonplaceholder.typicode.com` | CRUD كامل - الأفضل للتعلم |
| **HTTPBin** | `httpbin.org` | بيرجعلك كل حاجة بعتتها - ممتاز للتصحيح |
| **REST Countries** | `restcountries.com/v3.1` | بيانات حقيقية مع فلترة |

---

← [فهرس الفصل](./README.md) | [HTTP Methods](./02-http-methods.md) →

</div>
