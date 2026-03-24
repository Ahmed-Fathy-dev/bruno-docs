<div dir="rtl">

# كائن `bru` (Bruno API)

## إيه هو `bru`؟

الـ `bru` هو الـ Bruno API - بيديك وصول لـ Bruno نفسه من داخل الـ scripts. من خلاله بتقدر تتحكم في المتغيرات، الـ environment، وتنفيذ الـ requests.

متاح في: **Pre-request و Post-response scripts**

---

## إدارة الـ Runtime Variables

```javascript
// تعيين متغير
bru.setVar("authToken", "my-token-value");
bru.setVar("userId", 42);

// قراءة متغير
const token = bru.getVar("authToken");
const id = bru.getVar("userId");

// حذف متغير
bru.deleteVar("authToken");
```

---

## إدارة الـ Environment Variables

```javascript
// قراءة environment variable
const baseUrl = bru.getEnvVar("baseUrl");
const env = bru.getEnvVar("environment");

// تعديل environment variable (مؤقت - مش بيتحفظ)
bru.setEnvVar("lastRequest", new Date().toISOString());
```

---

## إدارة الـ Collection Variables

```javascript
// قراءة collection variable
const apiVersion = bru.getCollectionVar("apiVersion");

// تعيين collection variable
bru.setCollectionVar("requestCount", 1);
```

---

## الـ Global Variables

```javascript
// قراءة global variable
const setting = bru.getGlobalVar("mySetting");

// تعيين global variable
bru.setGlobalVar("lastSession", Date.now());
```

---

## الـ Process Environment (.env)

```javascript
// قراءة متغير من ملف .env
const apiKey = bru.getProcessEnv("API_KEY");
const dbPassword = bru.getProcessEnv("DB_PASSWORD");

// بديل لـ process.env
const secret = bru.getProcessEnv("SECRET_TOKEN");
```

---

## Secrets

```javascript
// قراءة secret variable (المتغيرات المخفية)
const secretKey = bru.getSecretVar("mySecretVar");
```

---

## التحكم في Collection Runner

### تحديد الـ Request التالي

```javascript
// في post-response script
script:post-response {
  if (res.getStatus() === 401) {
    // لو unauthorized، روح لـ login request الأول
    bru.setNextRequest("Login");
  }
}
```

### تخطي Request الحالي

```javascript
script:pre-request {
  const skipThis = bru.getVar("skipPaymentTests");
  if (skipThis === "true") {
    bru.runner.skipRequest(); // تخطي الـ request الحالي والكمّل للي بعده
  }
}
```

### إيقاف الـ Collection كاملاً

```javascript
script:post-response {
  if (res.getStatus() === 500) {
    bru.runner.stopExecution(); // وقّف الـ collection run هنا
  }
}
```

### إيقاف مؤقت

```javascript
script:pre-request {
  // انتظر ثانيتين بين الـ requests (rate limiting)
  await bru.sleep(2000);
}
```

---

## تشغيل Request من داخل Script

```javascript
script:post-response {
  // لو الـ token انتهى، جدده وابعت الـ request تاني
  if (res.getStatus() === 401) {
    const refreshToken = bru.getVar("refreshToken");

    const refreshResponse = await bru.runRequest("Refresh Token");
    const newToken = refreshResponse.getBody().access_token;

    bru.setVar("authToken", newToken);
    console.log("Token refreshed successfully");
  }
}
```

---

## Text Interpolation

```javascript
// Bruno بيحل المتغيرات في النص
const interpolated = bru.interpolate("Hello {{name}}!");
console.log(interpolated); // "Hello Ahmed!"
```

---

## Cookies Management

```javascript
// الوصول لـ cookie jar
const jar = bru.cookies.jar();

// قراءة cookie معينة
jar.getCookies("https://api.example.com", (err, cookies) => {
  console.log(cookies);
});

// مسح الـ cookies
jar.removeAllCookies(() => {
  console.log("Cookies cleared");
});
```

---

## Utility Methods

```javascript
// هل Bruno شغال في Safe Mode؟
const isSafe = bru.isSafeMode();
console.log("Safe mode:", isSafe); // true في الوضع الافتراضي

// مسار الـ collection على الجهاز
const collectionPath = bru.cwd();
console.log("Collection path:", collectionPath);

// منع Bruno من parsing الـ response كـ JSON
// (مفيد للـ binary responses أو الـ raw text)
bru.disableParsingResponseJson();
```

---

## مثال شامل: Auth Management

```javascript
// Collection pre-request script
script:pre-request {
  const token = bru.getVar("authToken");
  const tokenExpiry = bru.getVar("tokenExpiry");
  const now = Date.now();

  // Add token if exists and not expired
  if (token && tokenExpiry && now < tokenExpiry) {
    req.setHeader("Authorization", `Bearer ${token}`);
  } else if (token) {
    console.warn("Token expired, please run the Login request first");
  }
}
```

```javascript
// Login request post-response script
script:post-response {
  if (res.getStatus() === 200) {
    const body = res.getBody();
    const expiry = Date.now() + (body.expires_in * 1000);

    bru.setVar("authToken", body.access_token);
    bru.setVar("refreshToken", body.refresh_token);
    bru.setVar("tokenExpiry", expiry);

    console.log("Authenticated! Token valid for", body.expires_in, "seconds");
  }
}
```

---

← [Response Object](04-response-object.md) | [Request Chaining](06-request-chaining.md) →

</div>
