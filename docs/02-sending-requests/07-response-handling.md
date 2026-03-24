<div dir="rtl">

# التعامل مع الـ Response

> 🟢 مبتدئ

---

## مكونات الـ Response

لما تبعت request في Bruno، الـ response بيتكون من:

| الجزء | الوصف | مكانه في Bruno |
|-------|-------|----------------|
| **Status Code** | رقم بيوضح النتيجة | أعلى الـ Response panel |
| **Status Text** | وصف نصي للنتيجة | جنب الـ Status Code |
| **Body** | البيانات اللي رجعت | Tab الـ Body |
| **Headers** | معلومات إضافية من السيرفر | Tab الـ Headers |
| **Time** | وقت الـ request بالـ ms | أعلى يمين |
| **Size** | حجم الـ response | أعلى يمين |

---

## الـ Status Codes بالتفصيل

### ✅ 2xx - نجاح

| Code | الاسم | المعنى | متى بتشوفه |
|------|-------|--------|------------|
| **200** | OK | الطلب نجح والبيانات في الـ body | GET, PUT, PATCH, DELETE |
| **201** | Created | عنصر جديد اتعمل بنجاح | POST |
| **204** | No Content | نجح بس مفيش body | DELETE (أحياناً) |

### ↪️ 3xx - تحويل

| Code | الاسم | المعنى |
|------|-------|--------|
| **301** | Moved Permanently | الـ URL اتغير نهائي |
| **302** | Found | تحويل مؤقت |
| **304** | Not Modified | استخدم الـ cache - البيانات مش اتغيرت |

### ❌ 4xx - خطأ من العميل

| Code | الاسم | المعنى | الحل |
|------|-------|--------|------|
| **400** | Bad Request | بيانات غلط أو ناقصة | تأكد من الـ body والـ params |
| **401** | Unauthorized | مش مسجل دخول | أضف authentication |
| **403** | Forbidden | مسجل دخول بس مش مسموحلك | تأكد من الصلاحيات |
| **404** | Not Found | الـ endpoint مش موجود | تأكد من الـ URL |
| **405** | Method Not Allowed | الـ method مش مدعوم | جرب method تاني |
| **422** | Unprocessable Entity | البيانات وصلت بس مش صالحة | تأكد من الـ validation |
| **429** | Too Many Requests | عديت الـ rate limit | استنى وجرب تاني |

### 💥 5xx - خطأ من السيرفر

| Code | الاسم | المعنى |
|------|-------|--------|
| **500** | Internal Server Error | حصل خطأ في الكود |
| **502** | Bad Gateway | السيرفر الوسيط مش قادر يوصل |
| **503** | Service Unavailable | السيرفر مش متاح (maintenance) |
| **504** | Gateway Timeout | السيرفر الوسيط استنى كتير |

---

## مثال عملي: اختبار Status Codes مع HTTPBin

HTTPBin عنده endpoint بيرجعلك أي status code تطلبه:

<div dir="ltr">

```
GET https://httpbin.org/status/200    ← هيرجع 200 OK
GET https://httpbin.org/status/404    ← هيرجع 404 Not Found
GET https://httpbin.org/status/500    ← هيرجع 500 Internal Server Error
```

</div>

> 💡 **ده مفيد جداً** لما عايز تختبر إزاي الكود بتاعك بيتعامل مع status codes مختلفة.

---

## أوضاع عرض الـ Body

| الوضع | الوصف | متى تستخدمه |
|-------|-------|------------|
| **Pretty** | منسق وملون بألوان syntax highlighting | JSON و XML |
| **Raw** | النص كما هو بدون أي تنسيق | لما عايز تشوف الـ response الحقيقي |
| **Preview** | عرض HTML في الـ browser | لما الـ response HTML |

---

## البحث في الـ Response

الـ response فيه بيانات كتير؟ استخدم `Ctrl/Cmd + F` عشان تدور على قيمة معينة.

---

← [الـ Body](./06-request-body.md) | [الـ Cookies](./08-cookies.md) →

</div>
