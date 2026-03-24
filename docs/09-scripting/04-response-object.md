<div dir="rtl">

# كائن `res` (Response Object)

## إيه هو `res`؟

الـ `res` هو الـ object اللي بيمثل الـ HTTP response اللي رجع من الـ server. بتقدر تقرأ منه وتعدّل فيه.

متاح في: **Post-response scripts فقط**

---

## الـ Methods

### Status

```javascript
// كود الـ status
const status = res.getStatus();
console.log(status); // 200, 404, 500, etc.

// نص الـ status
const statusText = res.getStatusText();
console.log(statusText); // "OK", "Not Found", etc.
```

---

### Headers

```javascript
// قراءة header واحد
const contentType = res.getHeader("Content-Type");
const rateLimit = res.getHeader("X-Rate-Limit-Remaining");

// قراءة كل الـ headers
const headers = res.getHeaders();
```

---

### Body

```javascript
// قراءة الـ body كـ JavaScript object
const body = res.getBody();
console.log(body.data); // لو JSON
console.log(body[0].name); // لو array

// تعديل الـ body (مفيد للـ mocking)
res.setBody({
  message: "Modified response"
});
```

---

### Performance

```javascript
// وقت الـ response بالـ milliseconds
const responseTime = res.getResponseTime();
console.log("Response time:", responseTime, "ms");

// حجم الـ response بالـ bytes
const size = res.getSize();
console.log("Response size:", size, "bytes");
```

---

## أمثلة عملية

### حفظ Token بعد الـ Login

```javascript
script:post-response {
  if (res.getStatus() === 200) {
    const body = res.getBody();
    bru.setVar("authToken", body.token);
    bru.setVar("userId", body.id);
    console.log("Logged in! Token saved for subsequent requests.");
  } else {
    console.error("Login failed:", res.getStatus(), res.getBody().error);
  }
}
```

---

### حفظ ID بعد الـ Create

```javascript
script:post-response {
  if (res.getStatus() === 201) {
    const newResource = res.getBody();
    bru.setVar("lastCreatedId", newResource.id);
    console.log("Created resource with ID:", newResource.id);
  }
}
```

---

### Performance Monitoring

```javascript
script:post-response {
  const responseTime = res.getResponseTime();
  const threshold = 2000; // 2 seconds

  if (responseTime > threshold) {
    console.warn(`Slow response! ${responseTime}ms (threshold: ${threshold}ms)`);
    console.warn("URL:", req.getUrl());
  }
}
```

---

### Logging للـ Debugging

```javascript
script:post-response {
  const status = res.getStatus();
  const body = res.getBody();
  const responseTime = res.getResponseTime();

  console.log("=== Response Debug ===");
  console.log("Status:", status, res.getStatusText());
  console.log("Time:", responseTime + "ms");
  console.log("Body:", JSON.stringify(body, null, 2));
  console.log("===================");
}
```

---

### التعامل مع Pagination

```javascript
script:post-response {
  const body = res.getBody();

  if (body.meta) {
    bru.setVar("currentPage", body.meta.current_page);
    bru.setVar("totalPages", body.meta.last_page);
    bru.setVar("hasMore", body.meta.current_page < body.meta.last_page);

    console.log(`Page ${body.meta.current_page} of ${body.meta.last_page}`);
  }
}
```

---

← [Request Object](03-request-object.md) | [Bruno Object (bru)](05-bru-object.md) →

</div>
