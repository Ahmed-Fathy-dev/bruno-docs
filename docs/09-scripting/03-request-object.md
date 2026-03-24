<div dir="rtl">

# كائن `req` (Request Object)

## إيه هو `req`؟

الـ `req` هو الـ object اللي بيمثل الـ HTTP request. بتقدر تقرأ بياناته من أي script، لكن **التعديل عليه مؤثر في Pre-request scripts فقط** - لأن الـ request بيكون اتبعت بالفعل وقت تشغيل الـ post-response script.

متاح للقراءة في: **Pre-request و Post-response scripts**
التعديل مؤثر في: **Pre-request scripts فقط**

---

## الـ Methods

### URL

```javascript
// قراءة الـ URL
const url = req.getUrl();
console.log(url); // https://api.example.com/users

// تعديل الـ URL
req.setUrl("https://api.example.com/users?v=2");
```

---

### HTTP Method

```javascript
// قراءة الـ method
const method = req.getMethod();
console.log(method); // GET, POST, PUT, etc.

// تغيير الـ method
req.setMethod("POST");
```

---

### Headers

```javascript
// قراءة header واحد
const contentType = req.getHeader("Content-Type");

// قراءة كل الـ headers
const headers = req.getHeaders();
console.log(headers);

// إضافة أو تعديل header
req.setHeader("X-Request-ID", "req-" + Date.now());
req.setHeader("X-Custom-Version", "2.0");

// حذف header
req.deleteHeader("X-Unwanted-Header");
```

---

### Body

```javascript
// قراءة الـ body
const body = req.getBody();
console.log(body);

// تعديل الـ body
req.setBody({
  type: "json",
  data: {
    userId: 42,
    timestamp: Date.now()
  }
});
```

---

### Timeout

```javascript
// قراءة الـ timeout (بالـ milliseconds)
const timeout = req.getTimeout();

// تعيين timeout
req.setTimeout(10000); // 10 ثواني
```

---

## أمثلة عملية

### إضافة Timestamp لكل Request

```javascript
// Pre-request script
script:pre-request {
  req.setHeader("X-Request-Timestamp", new Date().toISOString());
  req.setHeader("X-Request-ID", Math.random().toString(36).substr(2, 9));
}
```

---

### إضافة Authorization Header تلقائياً

```javascript
script:pre-request {
  const token = bru.getVar("authToken");
  if (token) {
    req.setHeader("Authorization", `Bearer ${token}`);
  } else {
    console.warn("No auth token found! Request may fail.");
  }
}
```

---

### تعديل الـ URL ديناميكياً

```javascript
script:pre-request {
  const env = bru.getEnvVar("environment");
  const baseUrl = req.getUrl();

  // Add version prefix based on environment
  if (env === "production") {
    req.setHeader("X-API-Version", "stable");
  } else {
    req.setHeader("X-API-Version", "beta");
  }
}
```

---

### بناء HMAC Signature

```javascript
script:pre-request {
  const CryptoJS = require("crypto-js");

  const timestamp = Date.now().toString();
  const secret = bru.getProcessEnv("API_SECRET");
  const method = req.getMethod();
  const url = req.getUrl();

  const message = `${method}:${url}:${timestamp}`;
  const signature = CryptoJS.HmacSHA256(message, secret).toString();

  req.setHeader("X-Timestamp", timestamp);
  req.setHeader("X-Signature", signature);
}
```

---

← [ترتيب التنفيذ](02-script-flow.md) | [Response Object](04-response-object.md) →

</div>
