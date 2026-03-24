<div dir="rtl">

# الـ Body

> 🟢 مبتدئ

---

## امتى بتحتاج Body؟

الـ Body بتستخدمه لما بتبعت **بيانات** للسيرفر. يعني مع:
- **POST** → إنشاء حاجة جديدة
- **PUT** → تعديل كامل
- **PATCH** → تعديل جزئي

الـ GET و DELETE **مش بيحتاجوا body** (غالباً).

---

## أنواع الـ Body في Bruno

### 1. JSON (الأشهر)

أكتر نوع بتستخدمه. لازم تحط `Content-Type: application/json`.

<div dir="ltr">

```
POST https://jsonplaceholder.typicode.com/posts
Content-Type: application/json

{
  "title": "My New Post",
  "body": "This is the content",
  "userId": 1
}
```

</div>

في Bruno: اختار **Body → JSON** واكتب الـ JSON.

ملف `.bru`:

<div dir="ltr">

```bru
post {
  url: https://jsonplaceholder.typicode.com/posts
  body: json
  auth: none
}

headers {
  Content-Type: application/json
}

body:json {
  {
    "title": "My New Post",
    "body": "This is the content",
    "userId": 1
  }
}
```

</div>

---

### 2. Form URL Encoded

بيانات بتتبعت بصيغة `key=value&key2=value2`. بتستخدمه مع forms بسيطة.

<div dir="ltr">

```
POST https://httpbin.org/post
Content-Type: application/x-www-form-urlencoded

username=ahmed&password=123456&remember=true
```

</div>

في Bruno: اختار **Body → Form URL Encoded** وأضف الـ key/value pairs.

---

### 3. Multipart Form Data

بتستخدمه لما محتاج **ترفع ملفات** مع بيانات نصية.

<div dir="ltr">

```
POST https://httpbin.org/post
Content-Type: multipart/form-data

name: Ahmed
email: ahmed@example.com
avatar: [file: photo.jpg]
```

</div>

في Bruno: اختار **Body → Multipart Form** → تقدر تضيف حقول نصية وملفات.

---

### 4. XML

بعض الـ APIs (خصوصاً القديمة والـ SOAP) بتستخدم XML.

<div dir="ltr">

```
POST https://httpbin.org/post
Content-Type: application/xml

<user>
  <name>Ahmed</name>
  <email>ahmed@example.com</email>
  <age>28</age>
</user>
```

</div>

في Bruno: اختار **Body → XML** واكتب الـ XML.

---

### 5. Text

نص عادي بدون تنسيق.

<div dir="ltr">

```
POST https://httpbin.org/post
Content-Type: text/plain

This is plain text content
```

</div>

---

### 6. Binary / File

لرفع ملف بدون بيانات إضافية (صورة، PDF، إلخ).

في Bruno: اختار **Body → Binary** واختار الملف.

---

## مقارنة أنواع الـ Body

| النوع | الـ Content-Type | الاستخدام |
|-------|-----------------|-----------|
| **JSON** | `application/json` | APIs الحديثة (90% من الحالات) |
| **Form URL Encoded** | `application/x-www-form-urlencoded` | Forms بسيطة + Login |
| **Multipart Form** | `multipart/form-data` | رفع ملفات |
| **XML** | `application/xml` | APIs قديمة + SOAP |
| **Text** | `text/plain` | نص عادي |
| **Binary** | حسب الملف | ملفات (صور، PDF) |

---

## نصائح

- **JSON** هو الافتراضي في أغلب APIs الحديثة. لو مش متأكد ابدأ بيه
- **Bruno بيضيف الـ Content-Type تلقائي** لما تختار نوع الـ body
- تقدر تستخدم **variables** في الـ body: `"userId": {{userId}}`
- لو الـ API بيقبل أكتر من نوع → شوف الـ documentation بتاعه

---

← [Path Parameters](./05-path-parameters.md) | [التعامل مع الـ Response](./07-response-handling.md) →

</div>
