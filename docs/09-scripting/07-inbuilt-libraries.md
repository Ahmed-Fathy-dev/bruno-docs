<div dir="rtl">

# المكتبات المدمجة

## إيه هي الـ Inbuilt Libraries؟

Bruno بييجي مع مجموعة مكتبات جاهزة تقدر تستخدمها في الـ scripts من غير ما تعمل install لأي حاجة. متاحة في الـ **Safe Mode**.

---

## axios - HTTP Requests

بتعمل HTTP requests من داخل الـ scripts.

```javascript
const axios = require("axios");

script:pre-request {
  // اجيب config من سيرفر تاني قبل الـ request
  const response = await axios.get("https://config.myapp.com/settings");
  const config = response.data;
  bru.setVar("featureFlag", config.enableNewFeature);
}
```

---

## chai - Assertions

مكتبة الاختبارات. بنشوفها بالتفصيل في [فصل التesting](../10-testing/README.md).

```javascript
const { expect } = require("chai");

script:post-response {
  expect(res.getStatus()).to.equal(200);
  expect(res.getBody()).to.be.an("array");
}
```

---

## moment - التواريخ

```javascript
const moment = require("moment");

script:pre-request {
  // تاريخ ومقت الـ request
  const now = moment().format("YYYY-MM-DD HH:mm:ss");
  req.setHeader("X-Request-Time", now);

  // تاريخ قبل أسبوع
  const lastWeek = moment().subtract(7, "days").format("YYYY-MM-DD");
  bru.setVar("startDate", lastWeek);

  // تاريخ بعد شهر
  const nextMonth = moment().add(1, "month").toISOString();
  bru.setVar("expiryDate", nextMonth);
}
```

---

## uuid / nanoid - توليد IDs

```javascript
const { v4: uuidv4 } = require("uuid");
const { nanoid } = require("nanoid");

script:pre-request {
  // UUID v4 عشوائي
  const requestId = uuidv4();
  req.setHeader("X-Request-ID", requestId);

  // ID قصير
  const shortId = nanoid(10);
  bru.setVar("shortId", shortId);
}
```

---

## crypto-js - التشفير

```javascript
const CryptoJS = require("crypto-js");

script:pre-request {
  const secret = bru.getProcessEnv("API_SECRET");
  const timestamp = Date.now().toString();
  const payload = req.getMethod() + ":" + req.getUrl() + ":" + timestamp;

  // HMAC-SHA256
  const signature = CryptoJS.HmacSHA256(payload, secret).toString();

  req.setHeader("X-Timestamp", timestamp);
  req.setHeader("X-Signature", signature);
}
```

---

## jsonwebtoken - JWT

```javascript
const jwt = require("jsonwebtoken");

script:post-response {
  const token = res.getBody().access_token;

  // فك تشفير الـ JWT بدون verification (لو محتاج تشوف الـ payload)
  const decoded = jwt.decode(token);

  console.log("User ID from token:", decoded.sub);
  console.log("Token expires:", new Date(decoded.exp * 1000).toISOString());

  bru.setVar("userId", decoded.sub);
  bru.setVar("tokenExpiry", decoded.exp * 1000);
}
```

---

## atob / btoa - Base64

```javascript
script:pre-request {
  // Encode
  const credentials = "ahmed:password123";
  const encoded = btoa(credentials);
  req.setHeader("Authorization", `Basic ${encoded}`);

  // Decode
  const headerValue = req.getHeader("Authorization");
  const decoded = atob(headerValue.replace("Basic ", ""));
  console.log("Credentials:", decoded); // ahmed:password123
}
```

---

## قائمة كل المكتبات المتاحة

| المكتبة | الاستخدام |
|---------|---------|
| `axios` | HTTP requests |
| `chai` | Assertions & testing |
| `moment` | Date manipulation |
| `uuid` | UUID generation |
| `nanoid` | Short IDs |
| `crypto-js` | Encryption, HMAC, hashing |
| `jsonwebtoken` | JWT operations |
| `atob` / `btoa` | Base64 encoding/decoding |
| `tv4` | JSON Schema validation |
| `node-fetch` | Fetch API (Developer mode) |
| `lodash` | Utility functions (Developer mode) |

---

← [Request Chaining](06-request-chaining.md) | [External Libraries](08-external-libraries.md) →

</div>
