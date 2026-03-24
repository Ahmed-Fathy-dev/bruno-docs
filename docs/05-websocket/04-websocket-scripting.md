<div dir="rtl">

# WebSocket Scripting

## الـ Scripts في WebSocket

Bruno بيدعم scripts للـ WebSocket connections للتحكم في الـ lifecycle:

| الـ Script | متى بيشتغل |
|-----------|-----------|
| `script:pre-request` | قبل محاولة الاتصال |
| `script:post-response` | بعد استقبال كل message |

---

## Pre-request Script

بيشتغل قبل الاتصال. مفيد لـ:
- إعداد الـ auth token
- تعيين متغيرات للاتصال

```javascript
script:pre-request {
  // Ensure we have an auth token before connecting
  const token = bru.getVar("authToken");
  if (!token) {
    console.error("No auth token! Please run the Login request first.");
  }
  console.log("Connecting to WebSocket server...");
}
```

---

## Post-response Script

بيشتغل بعد كل message وارد:

```javascript
script:post-response {
  const message = res.getBody();

  // Handle different message types
  if (message.type === "auth_required") {
    console.log("Server requires authentication");
    bru.setVar("needsAuth", true);
  }

  if (message.type === "notification") {
    console.log("New notification:", message.content);
    bru.setVar("lastNotification", message.content);
  }

  if (message.type === "error") {
    console.error("Server error:", message.message);
  }
}
```

---

## مثال: تتبع Messages

```javascript
script:post-response {
  const msg = res.getBody();

  // Count received messages
  let count = bru.getVar("messageCount") || 0;
  count++;
  bru.setVar("messageCount", count);

  console.log(`Message #${count}:`, JSON.stringify(msg));
}
```

---

## مثال: Authentication Handshake

بعض الـ WebSocket servers بتطلب authentication message بعد الاتصال:

**Connection:** متصل
**أول message بتبعته (authentication):**
```json
{
  "type": "authenticate",
  "token": "{{authToken}}"
}
```

```javascript
script:post-response {
  const msg = res.getBody();

  if (msg.type === "authenticated") {
    console.log("WebSocket authenticated successfully!");
    bru.setVar("wsAuthenticated", true);
  } else if (msg.type === "auth_failed") {
    console.error("WebSocket authentication failed:", msg.reason);
    bru.setVar("wsAuthenticated", false);
  }
}
```

---

## خلاصة فصل WebSocket

| الموقف | الاختيار |
|--------|---------|
| HTTP بتطلب تحديثات | WebSocket |
| Real-time notifications | WebSocket |
| Chat application | WebSocket |
| Simple CRUD | REST |
| One-time data fetch | REST |
| Server-to-client updates only | Server-Sent Events (SSE) |

---

← [Messages](03-messages.md) | [الفصل 06 - SOAP](../06-soap/README.md) →

</div>
