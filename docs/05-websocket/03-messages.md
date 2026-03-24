<div dir="rtl">

# إرسال واستقبال Messages

## إرسال Message

بعد الاتصال، في خانة الـ message في أسفل الشاشة:
1. اكتب الـ message
2. اضغط **Send** أو Enter

---

## أنواع الـ Messages

### Text Messages
الأشيع - بتبعت JSON أو plain text:

```json
{
  "type": "subscribe",
  "channel": "prices",
  "symbol": "BTC"
}
```

أو plain text:
```
ping
```

### Binary Messages
بيانات ثنائية (ملفات، images). Bruno بيعرضها كـ hex.

---

## أنماط الـ Messages الشائعة

### Subscribe/Unsubscribe Pattern
```json
// Subscribe
{
  "action": "subscribe",
  "topic": "user_notifications",
  "userId": "{{userId}}"
}

// Unsubscribe
{
  "action": "unsubscribe",
  "topic": "user_notifications"
}
```

### Ping/Pong (Keep-alive)
```json
{ "type": "ping" }
```
الـ server بيرجع:
```json
{ "type": "pong" }
```

### Chat Message
```json
{
  "type": "message",
  "room": "general",
  "content": "Hello everyone!",
  "sender": "ahmed"
}
```

---

## استقبال Messages

Bruno بيعرض كل الـ messages الواردة في الـ message log بالترتيب مع timestamp:

```
[10:30:01] ← {"type": "connected", "sessionId": "abc123"}
[10:30:05] ← {"type": "notification", "message": "New order received", "orderId": 789}
[10:30:10] ← {"type": "heartbeat", "timestamp": 1711234210}
```

---

## إغلاق الاتصال

اضغط **Disconnect** لإغلاق الاتصال بشكل نظيف (close code 1000).

---

## مثال: Real-time Chat Simulation

**Connect** إلى `wss://echo.websocket.org/`

**ابعت:**
```json
{ "type": "join", "room": "general", "username": "ahmed" }
```

**الـ echo server هيرجع:**
```json
{ "type": "join", "room": "general", "username": "ahmed" }
```

**ابعت message:**
```json
{ "type": "message", "content": "Hello World!", "room": "general" }
```

---

## WebSocket Close Codes

| الكود | المعنى |
|-------|--------|
| 1000 | إغلاق طبيعي |
| 1001 | الـ client قفل الـ tab |
| 1006 | الاتصال انقطع بشكل غير طبيعي |
| 1008 | Policy violation |
| 1011 | Server error |

---

← [إنشاء Connection](02-create-connection.md) | [WebSocket Scripting](04-websocket-scripting.md) →

</div>
