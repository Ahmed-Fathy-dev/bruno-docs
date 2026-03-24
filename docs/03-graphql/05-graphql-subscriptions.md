<div dir="rtl">

# GraphQL Subscriptions

## إيه هي الـ Subscriptions؟

الـ Subscription هي الـ operation اللي بتخليك تتلقى updates تلقائياً لما البيانات تتغير على الـ server - بدون ما تعمل polling.

```
Query:        طلب → رد واحد
Mutation:     تعديل → رد واحد
Subscription: اشتراك → ردود مستمرة
```

---

## Use Cases

- **Chat applications:** رسالة جديدة → الـ subscribers يتلقوها فوراً
- **Real-time notifications:** notification جديدة
- **Live scores:** تحديث النتيجة لحظة بلحظة
- **Stock prices:** تغيير سعر السهم
- **Collaborative editing:** تعديلات متزامنة

---

## كيف تشتغل؟

```
Client ─── Subscribe ──→ Server
       ←── Event 1 ─────
       ←── Event 2 ─────
       ←── Event 3 ─────
       ←── Event N ─────
       ─── Unsubscribe → Server
```

الـ server بيبعت events للـ client كل ما تحدث تغيير.

---

## الصيغة

```graphql
subscription {
  messageSent {
    id
    content
    sender {
      name
    }
    createdAt
  }
}
```

---

## في Bruno

Bruno بيدعم GraphQL Subscriptions عن طريق **WebSocket**.

### الإعداد

1. أنشئ request بنوع **GraphQL**
2. استخدم `wss://` بدل `https://` في الـ URL
3. اكتب الـ subscription query
4. اضغط **Connect**

```
meta {
  name: New Messages Subscription
  type: graphql
  seq: 1
}

url: wss://api.example.com/graphql

body:graphql {
  subscription OnMessageSent {
    messageSent {
      id
      content
      sender {
        name
      }
    }
  }
}
```

---

## ملاحظة مهمة

معظم الـ APIs المجانية مش بتدعم Subscriptions. الـ Subscriptions بتحتاج:
- WebSocket support على الـ server
- Subscription-specific backend infrastructure (Redis Pub/Sub مثلاً)

هي ميزة enterprise أكتر - بتلاقيها في:
- **Hasura** (بيدعمها تلقائياً مع PostgreSQL)
- **AWS AppSync**
- **Apollo Server**
- **GraphQL Yoga**

---

## الفرق بين Subscription و Polling

| | Polling | Subscription |
|--|---------|-------------|
| الطريقة | بتطلب كل X ثواني | الـ server بيبعت تلقائياً |
| الـ network usage | عالي (requests كتيرة) | منخفض (event-driven) |
| التأخير | حسب interval الـ polling | فوري |
| التعقيد | بسيط | يحتاج WebSocket |
| مناسب لـ | تحديثات غير حرجة | real-time حقيقي |

---

## خلاصة الفصل: GraphQL

| Operation | الغرض | REST Equivalent |
|-----------|-------|----------------|
| `query` | قراءة بيانات | GET |
| `mutation` | تعديل بيانات | POST/PUT/DELETE |
| `subscription` | real-time updates | WebSocket |

---

← [Variables](04-graphql-variables.md) | [الفصل 04 - gRPC](../04-grpc/README.md) →

</div>
