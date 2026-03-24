<div dir="rtl">

# HTTP Methods

> 🟢 مبتدئ

---

## الـ Methods الأساسية

الـ HTTP methods (أو الـ verbs) بتحدد إيه العملية اللي عايز تعملها على الـ resource.

---

## GET - جلب بيانات

أبسط method - بتطلب بيانات من الـ server بدون ما تغير حاجة.

### مثال 1: كل البوستات

<div dir="ltr">

```
GET https://jsonplaceholder.typicode.com/posts
```

</div>

الـ response:

<div dir="ltr">

```json
[
  {
    "userId": 1,
    "id": 1,
    "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
    "body": "quia et suscipit..."
  },
  {
    "userId": 1,
    "id": 2,
    "title": "qui est esse",
    "body": "est rerum tempore..."
  }
]
```

</div>

**Status:** `200 OK`

### مثال 2: بوست واحد بالـ ID

<div dir="ltr">

```
GET https://jsonplaceholder.typicode.com/posts/1
```

</div>

<div dir="ltr">

```json
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident occaecati excepturi optio reprehenderit",
  "body": "quia et suscipit..."
}
```

</div>

### مثال 3: فلترة بـ Query Parameters

<div dir="ltr">

```
GET https://jsonplaceholder.typicode.com/posts?userId=1
```

</div>

بيرجع بوستات user رقم 1 بس.

> 💡 **GET مش بيغير حاجة** في السيرفر. تقدر تبعته 100 مرة والنتيجة هتبقى واحدة (idempotent).

---

## POST - إنشاء عنصر جديد

بتبعت بيانات للسيرفر عشان ينشئ resource جديد.

### مثال: إنشاء بوست جديد

<div dir="ltr">

```
POST https://jsonplaceholder.typicode.com/posts
Content-Type: application/json

{
  "title": "My New Post",
  "body": "This is the content of my new post",
  "userId": 1
}
```

</div>

الـ response:

<div dir="ltr">

```json
{
  "id": 101,
  "title": "My New Post",
  "body": "This is the content of my new post",
  "userId": 1
}
```

</div>

**Status:** `201 Created`

> 💡 **لاحظ:** السيرفر رجعلك الـ `id: 101` - ده الـ ID بتاع العنصر الجديد اللي اتعمل.

---

## PUT - تعديل كامل

بتبعت **كل** بيانات الـ resource عشان تستبدله بالكامل.

### مثال: تعديل بوست كامل

<div dir="ltr">

```
PUT https://jsonplaceholder.typicode.com/posts/1
Content-Type: application/json

{
  "id": 1,
  "title": "Updated Title",
  "body": "Updated body content",
  "userId": 1
}
```

</div>

**Status:** `200 OK`

> ⚠️ **مهم:** في PUT لازم تبعت **كل الحقول** حتى لو مش عايز تغيرها. لو بعتت `title` بس من غير `body` → الـ `body` ممكن يتمسح!

---

## PATCH - تعديل جزئي

زي PUT بس بتبعت **الحقول اللي عايز تغيرها بس**.

### مثال: تغيير العنوان فقط

<div dir="ltr">

```
PATCH https://jsonplaceholder.typicode.com/posts/1
Content-Type: application/json

{
  "title": "Only Title Changed"
}
```

</div>

**Status:** `200 OK`

### الفرق بين PUT و PATCH

| المعيار | PUT | PATCH |
|---------|-----|-------|
| **البيانات** | كل الحقول | الحقول المتغيرة بس |
| **لو حقل ناقص** | ممكن يتمسح | مش بيتأثر |
| **الاستخدام** | استبدال كامل | تعديل جزئي |
| **الأشهر** | في APIs القديمة | في APIs الحديثة |

---

## DELETE - حذف

بتحذف resource معين.

### مثال: حذف بوست

<div dir="ltr">

```
DELETE https://jsonplaceholder.typicode.com/posts/1
```

</div>

**Status:** `200 OK` أو `204 No Content`

> 💡 **DELETE** مش محتاج body في أغلب الحالات. بتبعت الـ URL بس والسيرفر بيفهم إنك عايز تمسح.

---

## HEAD - زي GET بس بدون Body

بيرجعلك الـ **headers بس** بدون الـ response body. مفيد لما عايز تعرف:
- الـ resource موجود ولا لأ
- حجم الـ response (من header الـ `Content-Length`)
- آخر تعديل (من header الـ `Last-Modified`)

### مثال:

<div dir="ltr">

```
HEAD https://jsonplaceholder.typicode.com/posts
```

</div>

**Status:** `200 OK` (بدون body)

---

## OPTIONS - إيه المسموح؟

بيسأل السيرفر: "إيه الـ methods المسموح بيها على الـ endpoint ده؟"

### مثال:

<div dir="ltr">

```
OPTIONS https://jsonplaceholder.typicode.com/posts
```

</div>

الـ response headers هتحتوي على:

<div dir="ltr">

```
Allow: GET, POST, PUT, PATCH, DELETE, OPTIONS
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE
```

</div>

> 💡 **OPTIONS** مهم في الـ CORS. الـ browser بيبعته تلقائي (preflight request) قبل ما يبعت الـ request الحقيقي. بس في Bruno مش هتحتاجه كتير لأن Bruno مش browser.

---

## ملخص سريع

| Method | العملية | Body؟ | Idempotent؟ | Safe؟ |
|--------|---------|-------|-------------|-------|
| **GET** | قراءة | لا | نعم | نعم |
| **POST** | إنشاء | نعم | لا | لا |
| **PUT** | تعديل كامل | نعم | نعم | لا |
| **PATCH** | تعديل جزئي | نعم | لا* | لا |
| **DELETE** | حذف | لا (غالباً) | نعم | لا |
| **HEAD** | headers بس | لا | نعم | نعم |
| **OPTIONS** | الـ methods المتاحة | لا | نعم | نعم |

**Idempotent** = النتيجة واحدة مهما كررت العملية
**Safe** = مش بيغير حاجة في السيرفر

---

← [نظرة عامة](./01-rest-api-overview.md) | [الـ Headers](./03-request-headers.md) →

</div>
