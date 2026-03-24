<div dir="rtl">

# الـ Headers

> 🟢 مبتدئ

---

## إيه هي الـ Headers؟

الـ Headers هي **معلومات إضافية** بتتبعت مع الـ request أو الـ response. تخيلها زي البيانات المكتوبة على ظرف الجواب (المرسل، العنوان، النوع) - مش جزء من الرسالة نفسها بس مهمة عشان الرسالة توصل صح.

---

## أشهر الـ Request Headers

| Header | الوظيفة | مثال |
|--------|---------|------|
| `Content-Type` | نوع البيانات اللي بتبعتها | `application/json` |
| `Accept` | نوع البيانات اللي عايز تستقبلها | `application/json` |
| `Authorization` | بيانات المصادقة | `Bearer eyJhbGci...` |
| `User-Agent` | معلومات عن العميل | `Bruno/1.0` |
| `Cache-Control` | التحكم في الـ caching | `no-cache` |
| `X-Request-Id` | ID فريد للـ request (للتتبع) | `abc-123-def` |

---

## إضافة Headers في Bruno

### من الواجهة:
1. افتح الـ request
2. روح على tab الـ **Headers**
3. اكتب اسم الـ header والقيمة
4. تقدر تفعّل/تعطّل أي header بالـ checkbox

### في ملف `.bru`:

<div dir="ltr">

```bru
headers {
  Content-Type: application/json
  Accept: application/json
  X-Custom-Header: my-value
}
```

</div>

---

## مثال عملي: HTTPBin Headers Echo

HTTPBin عنده endpoint بيرجعلك كل الـ headers اللي بعتتها:

<div dir="ltr">

```
GET https://httpbin.org/headers
```

</div>

**أضف headers:**

| Header | Value |
|--------|-------|
| `X-My-Name` | `Ahmed` |
| `X-My-Country` | `Egypt` |
| `Accept-Language` | `ar` |

**الـ response:**

<div dir="ltr">

```json
{
  "headers": {
    "Accept-Language": "ar",
    "Host": "httpbin.org",
    "X-My-Country": "Egypt",
    "X-My-Name": "Ahmed"
  }
}
```

</div>

> 💡 **HTTPBin** بيرجعلك كل حاجة بعتتها - أداة ممتازة للتصحيح ومعرفة إيه اللي وصل للسيرفر فعلاً.

---

## Headers على مستوى الـ Collection

لو عندك header بتتكرر في كل request (زي `Content-Type`) → حطها على مستوى الـ Collection:

1. كليك يمين على الـ Collection → **Settings**
2. روح على tab الـ **Headers**
3. أضف الـ header

كده هتتطبق على **كل الـ requests** في الـ collection أوتوماتيكي.

---

## Headers مع Variables

تقدر تستخدم variables في الـ headers:

<div dir="ltr">

```bru
headers {
  Authorization: Bearer {{token}}
  X-Api-Version: {{apiVersion}}
}
```

</div>

---

## أشهر الـ Response Headers

| Header | الوظيفة |
|--------|---------|
| `Content-Type` | نوع البيانات في الـ response |
| `Content-Length` | حجم الـ response بالـ bytes |
| `Set-Cookie` | السيرفر بيحفظ cookie عندك |
| `X-RateLimit-Remaining` | كام request فاضلك قبل ما يتحجب |
| `X-Request-Id` | ID للـ request عشان تتبعه في الـ logs |

---

← [HTTP Methods](./02-http-methods.md) | [Query Parameters](./04-query-parameters.md) →

</div>
