<div dir="rtl">

# توليد الكود

> 🟢 مبتدئ

---

## إيه هو الـ Code Generator؟

عملت request في Bruno وعايز تستخدمه في الكود بتاعك؟ Bruno بيحوّل أي request لكود جاهز بلغات مختلفة.

---

## اللغات المدعومة

| اللغة | المكتبة |
|-------|---------|
| **cURL** | command line |
| **JavaScript** | fetch, axios, jQuery |
| **Python** | requests, http.client |
| **PHP** | cURL, Guzzle |
| **Go** | net/http |
| **Java** | OkHttp, HttpClient |
| **C#** | HttpClient, RestSharp |
| **Ruby** | Net::HTTP |
| **Swift** | URLSession |

---

## إزاي تستخدمه

1. افتح أي request
2. اضغط على أيقونة **Code** (أو من القائمة)
3. اختار اللغة والمكتبة
4. انسخ الكود!

---

## مثال: نفس الـ Request بلغات مختلفة

### الـ Request الأصلي في Bruno:

<div dir="ltr">

```
POST https://jsonplaceholder.typicode.com/posts
Content-Type: application/json

{
  "title": "My Post",
  "body": "Content",
  "userId": 1
}
```

</div>

### cURL:

<div dir="ltr">

```bash
curl -X POST https://jsonplaceholder.typicode.com/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"My Post","body":"Content","userId":1}'
```

</div>

### JavaScript (fetch):

<div dir="ltr">

```javascript
const response = await fetch('https://jsonplaceholder.typicode.com/posts', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    title: 'My Post',
    body: 'Content',
    userId: 1
  })
});

const data = await response.json();
```

</div>

### Python (requests):

<div dir="ltr">

```python
import requests

response = requests.post(
    'https://jsonplaceholder.typicode.com/posts',
    json={
        'title': 'My Post',
        'body': 'Content',
        'userId': 1
    }
)

data = response.json()
```

</div>

---

## متى تستخدم الـ Code Generator؟

| الحالة | الاستخدام |
|--------|-----------|
| **مشاركة مع زميل مش بيستخدم Bruno** | حوّل لـ cURL وابعتله |
| **تحويل لكود production** | اختار اللغة وعدّل الكود |
| **توثيق الـ API** | أضف أمثلة الكود في الـ docs |
| **تصحيح من الـ terminal** | استخدم cURL |

---

## ملخص الفصل

في الفصل ده اتعلمت كل حاجة عن إرسال الطلبات:
- ✅ المفاهيم الأساسية لـ REST API
- ✅ كل الـ HTTP Methods (GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS)
- ✅ الـ Headers وإزاي تضيفها
- ✅ Query Parameters و Path Parameters
- ✅ أنواع الـ Body (JSON, Form, Multipart, XML, Text, Binary)
- ✅ فهم الـ Response والـ Status Codes
- ✅ الـ Cookies والـ History
- ✅ توليد الكود بلغات مختلفة

**الفصل الجاي** هندخل في عالم البروتوكولات التانية: GraphQL, gRPC, WebSocket, SOAP.

---

← [سجل الطلبات](./09-request-history.md) | [الفصل التالي: GraphQL](../03-graphql/) →

</div>
