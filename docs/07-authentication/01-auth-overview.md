<div dir="rtl">

# نظرة عامة على Authentication

## المشكلة

معظم الـ APIs مش متاحة لأي حد يستخدمها بدون إذن. لو عملت request على API الـ payments أو الـ users data بدون authentication، هترجع `401 Unauthorized` أو `403 Forbidden`.

Bruno بيدعم كل أنواع الـ authentication الشائعة، وبيخليك تعملها على مستوى request واحد أو على مستوى الـ collection كلها.

---

## أنواع الـ Authentication في Bruno

### 1. Basic Auth 🟢
إرسال username + password مشفرين بـ Base64 في الـ `Authorization` header.

**امتى تستخدمه:**
- APIs قديمة أو داخلية
- Testing و development
- مش للـ production apps الجديدة

---

### 2. Bearer Token 🟢
إرسال token في الـ `Authorization: Bearer <token>` header.

**امتى تستخدمه:**
- بعد الـ login، الـ server بيرجع token
- الأشهر مع JWTs
- REST APIs الحديثة

---

### 3. API Key 🟢
مفتاح ثابت بتبعته في header أو query parameter.

**امتى تستخدمه:**
- Third-party APIs (OpenWeather, Google Maps, وغيرهم)
- Server-to-server communication
- لما مش محتاج user-specific auth

---

### 4. Digest Auth 🟡
Challenge-response mechanism أأمن من Basic Auth.

**امتى تستخدمه:**
- APIs قديمة بتطلبها تحديداً
- نادر في الأنظمة الجديدة

---

### 5. OAuth 2.0 🟠
الـ standard الصناعي لـ delegated authorization.

**امتى تستخدمه:**
- تطبيقات بتتعامل مع Google, GitHub, Facebook
- لما user محتاج يوافق على access لحسابه
- Enterprise applications

---

### 6. AWS Signature v4 🟠
Signature خاصة بـ AWS services.

**امتى تستخدمه:**
- بتستخدم AWS APIs (S3, Lambda, API Gateway)

---

### 7. Client Certificates / mTLS 🟠
الـ client بيثبت هويته بشهادة رقمية.

**امتى تستخدمه:**
- Enterprise environments
- High-security APIs
- Mutual TLS requirements

---

## جدول الاختيار السريع

| الحالة | الاختيار |
|--------|---------|
| API بيطلب username + password | Basic Auth |
| عندك token من الـ server | Bearer Token |
| API بيطلب key في الـ header | API Key |
| بتستخدم Google/GitHub login | OAuth 2.0 |
| بتشتغل مع AWS | AWS Signature |
| Enterprise + شهادات | Certificates |

---

## مستوى الـ Authentication

في Bruno، ممكن تحط الـ auth على:

**Request Level** - خاص بـ request واحد بس:
```
auth: bearer {
  token: my-token
}
```

**Collection Level** - بيتطبق على كل الـ requests في الـ collection تلقائياً. بس لو request عنده auth خاص به، هو اللي بياخد الأولوية.

---

← [الفهرس](README.md) | [Basic Auth](02-basic-auth.md) →

</div>
