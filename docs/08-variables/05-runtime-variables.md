<div dir="rtl">

# Runtime Variables

## إيه هي Runtime Variables؟

متغيرات بتتعمل وبتتعدّل أثناء التشغيل بالـ scripts. بتتخزن في الـ memory، يعني:
- متاحة في الـ session الحالية
- بتختفي لما تقفل Bruno
- مش بتتحفظ في ملفات

---

## الاستخدام الشائع: سلسلة Requests

**المشكلة:** عندك request للـ login بيرجع token، ومحتاج تستخدم التوكن ده في كل الـ requests التانية.

**الحل:** Runtime Variables

---

## الـ API

### تعيين متغير
```javascript
bru.setVar("variableName", value);
```

### قراءة متغير
```javascript
const value = bru.getVar("variableName");
```

### حذف متغير
```javascript
bru.deleteVar("variableName");
```

---

## مثال عملي: Login Flow مع ReqRes

**Request 1: Login** (`post-request script`)

```javascript
// Post-request script
const body = res.getBody();

if (res.getStatus() === 200) {
  // Save token for use in subsequent requests
  bru.setVar("authToken", body.token);
  console.log("Token saved:", body.token);
}
```

**Request 2: Get Profile** (بيستخدم التوكن)

```
get {
  url: {{baseUrl}}/api/user/profile
  body: none
  auth: bearer
}

auth:bearer {
  token: {{authToken}}
}
```

Bruno هيبدل `{{authToken}}` بالقيمة المحفوظة من الـ Login request.

---

## مثال: حفظ User ID

**Request 1: Create User**
```javascript
// Post-request script
const newUser = res.getBody();
bru.setVar("newUserId", newUser.id);
console.log("New user created with ID:", newUser.id);
```

**Request 2: Verify User**
```
get {
  url: {{baseUrl}}/api/users/{{newUserId}}
  body: none
  auth: none
}
```

---

## Pre-request vs Post-request Scripts

**Pre-request script:** بيشتغل قبل ما الـ request يتبعت

مفيد لـ:
- توليد timestamps أو random data
- التحقق من وجود متغيرات قبل الإرسال

```javascript
// Pre-request: Generate timestamp
bru.setVar("requestTimestamp", Date.now());
```

**Post-request script:** بيشتغل بعد ما الـ response يرجع

مفيد لـ:
- حفظ tokens والـ IDs
- التحقق من الـ response
- تجهيز data للـ request الجاي

---

## بتشوف Runtime Variables فين؟

في Bruno، اضغط على أي request، هتلاقي في أسفل الشاشة **Runtime** panel بيعرض كل الـ runtime variables الحالية وقيمتها.

---

## فرق بين Runtime وباقي الأنواع

| | Runtime | Collection | Environment |
|--|---------|-----------|-------------|
| متحفوظة في ملف | ❌ | ✅ | ✅ |
| بتتحفظ في Git | ❌ | ✅ | ✅ |
| بتتغير أثناء التشغيل | ✅ | ❌ | ❌ |
| بتتطبق على | Session | Collection | Environment |

---

← [Collection/Folder/Request Variables](04-collection-folder-request-vars.md) | [Process Env / .env](06-process-env-dotenv.md) →

</div>
