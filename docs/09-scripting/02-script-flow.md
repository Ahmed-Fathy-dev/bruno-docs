<div dir="rtl">

# ترتيب تنفيذ الـ Scripts

## الـ Execution Order

لما Bruno بيشغّل request، الـ scripts بتتنفذ بالترتيب ده:

```
┌─────────────────────────────────────────────┐
│  1. Collection Pre-request Script           │
│  2. Folder Pre-request Script               │
│  3. Request Pre-request Script              │
│                                             │
│  ──────── إرسال الـ Request ────────        │
│                                             │
│  4. Request Post-response Script            │
│  5. Folder Post-response Script             │
│  6. Collection Post-response Script         │
└─────────────────────────────────────────────┘
```

**ملاحظة:** الـ Pre-scripts من الأعلى للأسفل، والـ Post-scripts من الأسفل للأعلى.

---

## مثال عملي

**`collection.bru`:**
```javascript
// Collection Pre-request
script:pre-request {
  console.log("[Collection] Pre-request");
  bru.setVar("startTime", Date.now());
}

script:post-response {
  const duration = Date.now() - bru.getVar("startTime");
  console.log("[Collection] Post-response - Total time:", duration, "ms");
}
```

**`posts/get-all.bru`:**
```javascript
script:pre-request {
  console.log("[Request] Pre-request - Getting posts");
}

script:post-response {
  console.log("[Request] Post-response - Got", res.getBody().length, "posts");
}
```

**الـ Console Output:**
```
[Collection] Pre-request
[Request] Pre-request - Getting posts
[Request] Post-response - Got 100 posts
[Collection] Post-response - Total time: 342 ms
```

---

## استخدامات عملية لكل مستوى

### Collection Level Scripts

**Pre-request:** إعداد auth token لكل الـ requests
```javascript
// collection.bru
script:pre-request {
  // Add auth header to every request
  if (!req.getHeader("Authorization")) {
    const token = bru.getVar("authToken");
    if (token) {
      req.setHeader("Authorization", `Bearer ${token}`);
    }
  }
}
```

**Post-response:** Global error logging
```javascript
script:post-response {
  if (res.getStatus() >= 400) {
    console.error("Request failed:", req.getUrl(), "Status:", res.getStatus());
  }
}
```

---

### Folder Level Scripts

مفيد لمجموعة requests بتحتاج نفس الإعداد:

```javascript
// في folder الـ admin requests
script:pre-request {
  // Admin requests need special header
  req.setHeader("X-Admin-Token", bru.getVar("adminToken"));
}
```

---

### Request Level Scripts

الأكثر تخصصاً - خاصة بـ request معين:

```javascript
// في request الـ login
script:post-response {
  const body = res.getBody();
  bru.setVar("authToken", body.token);
  bru.setVar("userId", body.user.id);
}
```

---

## لو مفيش Script في مستوى معين

Bruno بيتجاهل المستوى ده وبيكمل. مش لازم كل مستوى يكون فيه script.

---

← [نظرة عامة](01-scripting-overview.md) | [Request Object](03-request-object.md) →

</div>
