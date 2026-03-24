<div dir="rtl">

# إنشاء WebSocket Connection

## في Bruno

1. اضغط **+** لإنشاء request جديد
2. غيّر الـ type لـ **WebSocket**
3. ادخل الـ WebSocket URL (يبدأ بـ `ws://` أو `wss://`)
4. اضغط **Connect**

---

## الـ URL

```
ws://localhost:3000/chat           ← local server
wss://echo.websocket.org/          ← echo server للاختبار
wss://api.example.com/ws/updates   ← production
```

---

## Echo Server للاختبار

Bruno بيدعم استخدام echo servers للتجربة. الـ echo server بيرجعلك نفس الـ message اللي بتبعتها.

**مثال مع echo server:**
```
URL: wss://echo.websocket.org/
```

بعد الاتصال، ابعت أي message وهترجعلك نفسها.

---

## Subprotocols

بعض الـ WebSocket servers بتستخدم **subprotocols** للتفاهم على صيغة الـ messages:

```
Sec-WebSocket-Protocol: chat, superchat
```

في Bruno، في خانة **Subprotocol** ادخل اسم الـ protocol (مثلاً `mqtt` أو `stomp`).

---

## Custom Headers

بعض الـ WebSocket connections محتاجة authentication headers في الـ handshake:

في Bruno، اضغط تاب **Headers** وضيف:
```
Authorization: Bearer {{authToken}}
X-API-Key: {{apiKey}}
```

**ملاحظة:** مش كل الـ WebSocket servers بتدعم headers في الـ handshake.

---

## في ملف `.bru`

```
meta {
  name: Real-time Updates
  type: websocket
  seq: 1
}

url: wss://api.example.com/ws/updates

headers {
  authorization: Bearer {{authToken}}
}
```

---

## Connection States

بعد ما تضغط **Connect**، البانيل بيعرض:

```
● CONNECTING   ← جاري الاتصال
● CONNECTED    ← متصل
● CLOSING      ← جاري الإغلاق
● CLOSED       ← الاتصال مقفل
```

---

## Connection Events

Bruno بيعرض events الاتصال في الـ message log:

```
[CONNECTED]   Connection established
[MESSAGE]     Received: {"type": "welcome", "message": "Connected!"}
[MESSAGE]     Received: {"type": "update", "data": {...}}
[DISCONNECTED] Connection closed (code: 1000)
```

---

← [نظرة عامة](01-websocket-overview.md) | [Messages](03-messages.md) →

</div>
