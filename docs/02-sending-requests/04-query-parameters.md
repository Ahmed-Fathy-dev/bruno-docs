<div dir="rtl">

# Query Parameters

> 🟢 مبتدئ

---

## إيه هي الـ Query Parameters؟

الـ Query Parameters هي بيانات بتتبعت في الـ URL نفسه بعد علامة `?`. بتستخدمها عشان **تفلتر** أو **تصفّح** أو **تبحث** في البيانات.

### الشكل:

<div dir="ltr">

```
https://api.example.com/users?page=2&limit=10&sort=name
                              ↑
                         بتبدأ بـ ?
                    كل parameter بعده &
```

</div>

---

## إضافة Query Parameters في Bruno

### الطريقة الأولى: من Tab الـ Params (مستحسنة)
1. افتح الـ request
2. روح على tab **Params**
3. في قسم **Query Params** أضف الـ key و value

| Key | Value |
|-----|-------|
| `page` | `2` |
| `limit` | `10` |

### الطريقة التانية: في الـ URL مباشرة

<div dir="ltr">

```
https://api.example.com/users?page=2&limit=10
```

</div>

> 💡 **الطريقة الأولى أفضل** لأن Bruno بيعرضلك الـ params بشكل منظم وتقدر تفعّل/تعطّل كل واحد لوحده.

---

## أمثلة عملية

### مثال 1: Pagination مع JSONPlaceholder

<div dir="ltr">

```
GET https://jsonplaceholder.typicode.com/posts?_page=1&_limit=5
```

</div>

بيرجع أول 5 بوستات بس.

### مثال 2: فلترة بـ userId

<div dir="ltr">

```
GET https://jsonplaceholder.typicode.com/posts?userId=1
```

</div>

بيرجع بوستات user رقم 1 بس.

### مثال 3: REST Countries مع حقول محددة

<div dir="ltr">

```
GET https://restcountries.com/v3.1/all?fields=name,capital,population
```

</div>

بيرجع اسم وعاصمة وعدد سكان كل الدول - من غير البيانات التانية.

### مثال 4: بحث بالاسم

<div dir="ltr">

```
GET https://restcountries.com/v3.1/name/egypt
```

</div>

> 💡 **ملاحظة:** مش كل API بيستخدم query parameters بنفس الطريقة. دايماً ارجع لـ documentation الـ API.

---

## Query Parameters مع Variables

تقدر تستخدم variables في الـ query parameters:

| Key | Value |
|-----|-------|
| `page` | `{{currentPage}}` |
| `limit` | `{{pageSize}}` |

---

← [الـ Headers](./03-request-headers.md) | [Path Parameters](./05-path-parameters.md) →

</div>
