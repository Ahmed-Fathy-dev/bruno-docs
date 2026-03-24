<div dir="rtl">

# Troubleshooting دليل حل المشاكل

## أشهر المشاكل وحلها

---

### 1. SSL Certificate Error

**الرسالة:**
```
Error: unable to verify the first certificate
Error: self-signed certificate
```

**الأسباب المحتملة:**
- السيرفر بيستخدم self-signed certificate
- الـ staging environment مش عنده valid cert
- الـ corporate proxy بيعمل SSL inspection

**الحلول:**

```javascript
// الحل المؤقت: تعطيل SSL verification (للـ dev بس!)
// في Bruno Settings → Preferences
// Disable SSL Verification: ✅
```

أو في الـ collection settings:
```
Settings → SSL → Verify SSL: Off
```

> **تحذير:** متعطلش SSL verification في production أبداً.

---

### 2. CORS Error

**الرسالة:**
```
Access to XMLHttpRequest blocked by CORS policy
```

**المشكلة:** Bruno نفسه مش بيتأثر بـ CORS (هو مش browser). لو شايف ده، معناه:
- الـ script في Bruno بيعمل `fetch()` وده بيعمل browser-like request
- الـ API نفسه بيرجع CORS error في الـ response body

**الحل:**
```javascript
// بدل fetch() استخدم axios اللي Bruno بيوفره
const axios = require('axios');
const response = await axios.get('https://api.example.com/data');
```

---

### 3. Request Timeout

**الرسالة:**
```
Error: timeout of 30000ms exceeded
```

**الحل في Bruno:**
```
Request → Settings → Timeout: 60000  (60 ثانية)
```

أو في الـ request:
```
headers {
  X-Custom-Timeout: 60000
}
```

---

### 4. الـ Variables مش بتتبدل

**المشكلة:** `{{authToken}}` بيتبعت كـ literal string.

**الأسباب:**
- الـ variable مش موجودة في البيئة الحالية
- اختارت بيئة غلط
- الـ variable اتكتبت غلط (case sensitive)

**خطوات التشخيص:**
1. شوف الـ environment المختارة في أعلى Bruno
2. افتح الـ environment → تأكد إن الـ variable موجودة وعندها قيمة
3. تأكد من الاسم بالظبط: `authToken` ≠ `AuthToken`
4. شغّل الـ pre-request script اللي المفروض تحدث الـ variable

---

### 5. Script Error - Undefined is not a function

**المشكلة:** كود بيشتغل في المتصفح بس مش في Bruno.

**السبب:** Bruno بيشغّل الـ scripts في Node.js بيئة (Safe mode)، مش browser. بعض الـ browser APIs مش متاحة.

**غير متاح في Bruno:**
```javascript
// ❌ مش هيشتغل
document.getElementById('foo')
window.localStorage
fetch('https://...')  // متاح بس بطريقة تانية
```

**البديل:**
```javascript
// ✅ هيشتغل في Bruno
const axios = require('axios');
const response = await axios.get('https://...');
```

---

### 6. الـ Response بيجي فارغ

**الأسباب:**
- الـ endpoint بيرجع 204 No Content (طبيعي)
- مشكلة في الـ Content-Type header
- الـ server بيضغط الـ response بـ encoding غريب

**التشخيص:**
```javascript
// post-response script
console.log("Status:", res.getStatus());
console.log("Headers:", res.getHeaders());
console.log("Body type:", typeof res.getBody());
console.log("Body:", JSON.stringify(res.getBody()));
```

---

### 7. مشكلة في الـ Encoding (أحرف عربية)

**المشكلة:** الـ response فيه أحرف غريبة بدل العربي.

**الحل:** تأكد إن الـ Content-Type header فيه `charset=utf-8`:
```
Content-Type: application/json; charset=utf-8
```

لو مش موجود:
```javascript
// post-response script
const raw = res.getBody();
// Bruno بيعمل auto-decode لكن ممكن تعمل explicit:
console.log(decodeURIComponent(escape(raw)));
```

---

### 8. Git Conflicts في .bru Files

**المشكلة:**
```
<<<<<<< HEAD
url: {{baseUrl}}/api/v1/users
=======
url: {{baseUrl}}/api/v2/users
>>>>>>> feature/v2-migration
```

**الـ .bru files نص عادي، يعني تقدر تحل الـ conflict بـ text editor:**
1. احذف conflict markers
2. اختار النسخة الصح (أو ادمجهم)
3. `git add` و `git commit`

---

## Checklist سريع لأي مشكلة

```
□ الـ environment المختارة صح؟
□ كل الـ variables عندها قيم؟
□ الـ auth token لسه صالح؟
□ الـ URL صح (dev vs production)؟
□ الـ Content-Type header موجود؟
□ الـ request body صياغته صح؟
□ الـ server شغال؟ (ping أو curl)
□ الـ SSL certificate سليم؟
□ في console errors في DevTools؟
```

---

← [Timeline](02-timeline.md) | [الفصل 19 - مواضيع متقدمة](../19-advanced/README.md) →

</div>
