<div dir="rtl">

# نظرة عامة على WebSocket

## المشكلة مع HTTP

HTTP هو **stateless request-response** protocol:
- الـ client بيبعت request
- الـ server بيرجع response
- الاتصال بيتقفل

**المشكلة:** لو عايز تعرف في اللحظة دي لما حصل update على الـ server (رسالة جديدة، notification، تغيير في البيانات)، الـ client هيحتاج يسأل باستمرار:

```
Client → "في حاجة جديدة؟"
Server → "لا"
Client → "في حاجة جديدة؟"
Server → "لا"
Client → "في حاجة جديدة؟"
Server → "أيوه!"
```

ده بيتسمى **polling** - مكلف على الـ network ومش real-time حقيقي.

---

## الحل: WebSocket

WebSocket بيفتح **اتصال مستمر** ثنائي الاتجاه بين الـ client والـ server:

```
Client ──── Connect ────→ Server
       ←──────────────── Confirm

       ←── Message 1 ───
       ──── Message 2 ──→
       ←── Message 3 ───
       ──── Message 4 ──→

       ──── Disconnect ─→
```

---

## HTTP vs WebSocket

| | HTTP | WebSocket |
|--|------|----------|
| الاتصال | مؤقت لكل request | مستمر |
| الاتجاه | client → server | ثنائي |
| الـ overhead | كبير (headers في كل request) | صغير (handshake مرة واحدة) |
| الـ latency | أعلى | أقل |
| الاستخدام | Request-Response | Real-time |

---

## متى تستخدم WebSocket؟

**مناسب لـ:**
- Chat applications
- Live notifications
- Real-time dashboards (prices, metrics)
- Multiplayer games
- Collaborative editing (Google Docs style)
- Live sports scores
- Financial trading platforms

**مش مناسب لـ:**
- Simple CRUD APIs
- Data بتتحدث نادراً
- لما الـ caching مهم

---

## ws:// vs wss://

```
ws://  ← WebSocket بدون TLS (HTTP مثل http://)
wss:// ← WebSocket مع TLS    (HTTPS مثل https://)
```

في الـ production دايماً استخدم `wss://`.

---

## الـ Handshake

WebSocket بيبدأ بـ HTTP request عادي ثم بيعمل **upgrade**:

```
GET /chat HTTP/1.1
Host: server.example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

الـ server بيرد:
```
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

بعد كده الاتصال بيبقى WebSocket مش HTTP.

---

← [الفهرس](README.md) | [إنشاء Connection](02-create-connection.md) →

</div>
