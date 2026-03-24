<div dir="rtl">

# Path Parameters

> 🟢 مبتدئ

---

## إيه هي الـ Path Parameters؟

الـ Path Parameters هي أجزاء **متغيرة** في الـ URL نفسه. بتستخدمها عشان تحدد resource معين.

### الفرق عن Query Parameters:

<div dir="ltr">

```
Path Parameter:   /users/42           ← الـ 42 جزء من المسار
Query Parameter:  /users?id=42        ← الـ id بعد علامة ?
```

</div>

| النوع | الاستخدام | المثال |
|-------|-----------|--------|
| **Path** | تحديد resource معين | `/users/42` |
| **Query** | فلترة أو بحث أو pagination | `/users?page=2` |

---

## استخدام Path Parameters في Bruno

### الطريقة:

في الـ URL استخدم `:paramName` أو `{{paramName}}`:

<div dir="ltr">

```
GET https://jsonplaceholder.typicode.com/posts/:id
```

</div>

بعدين في tab الـ **Params** → قسم **Path Params**:

| Key | Value |
|-----|-------|
| `id` | `1` |

Bruno هيستبدل `:id` بـ `1` ويبعت:

<div dir="ltr">

```
GET https://jsonplaceholder.typicode.com/posts/1
```

</div>

---

## أمثلة عملية

### مثال 1: بوست معين

<div dir="ltr">

```
GET https://jsonplaceholder.typicode.com/posts/:postId
Path Params: postId = 5
```

</div>

### مثال 2: تعليقات بوست معين

<div dir="ltr">

```
GET https://jsonplaceholder.typicode.com/posts/:postId/comments
Path Params: postId = 1
```

</div>

### مثال 3: صور سلالة كلاب معينة

<div dir="ltr">

```
GET https://dog.ceo/api/breed/:breed/images/random/:count
Path Params: breed = husky, count = 5
```

</div>

---

## Path Parameters مع Variables

تقدر تربط الـ path parameter بـ variable:

| Key | Value |
|-----|-------|
| `id` | `{{userId}}` |

كده الـ `userId` هيتجاب من الـ environment أو الـ runtime variables.

---

← [Query Parameters](./04-query-parameters.md) | [الـ Body](./06-request-body.md) →

</div>
