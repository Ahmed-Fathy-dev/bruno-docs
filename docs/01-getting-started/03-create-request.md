<div dir="rtl">

# إنشاء Request

> 🟢 مبتدئ

---

## أول Request في حياتك مع Bruno

خلينا نبعت أول طلب API ونشوف إيه اللي بيحصل.

---

## الخطوات

### 1. إنشاء الـ Request

1. كليك يمين على الـ Collection (أو Folder) في الـ Sidebar
2. اختار **New Request**
3. سمّيه: `Random Dog Image`
4. اختار الـ Method: **GET**

### 2. كتابة الـ URL

في الـ URL bar اكتب:

<div dir="ltr">

```
https://dog.ceo/api/breeds/image/random
```

</div>

### 3. إرسال الـ Request

دوس **Send** أو اختصار `Ctrl/Cmd + Enter`

### 4. شوف الـ Response

هتلاقي حاجة شبه كده:

<div dir="ltr">

```json
{
  "message": "https://images.dog.ceo/breeds/terrier-norwich/n02094258_1003.jpg",
  "status": "success"
}
```

</div>

**مبروك! 🎉** ده أول API request بتاعك في Bruno.

---

## فهم الـ Response

| العنصر | القيمة | المعنى |
|--------|--------|--------|
| **Status** | `200 OK` | الطلب نجح |
| **Time** | `~200ms` | الوقت اللي أخذه |
| **Size** | `~100 B` | حجم الرد |
| **Body** | JSON | البيانات اللي رجعت |

---

## إيه اللي اتحفظ على جهازك؟

Bruno حفظ الـ request كملف `.bru`:

<div dir="ltr">

```
Dog API/
└── Random Dog Image.bru
```

</div>

لو فتحت الملف ده بأي text editor هتلاقي:

<div dir="ltr">

```bru
meta {
  name: Random Dog Image
  type: http
  seq: 1
}

get {
  url: https://dog.ceo/api/breeds/image/random
  body: none
  auth: none
}
```

</div>

> 💡 **ده اللي بيميز Bruno:** كل حاجة ملفات نصية واضحة. تقدر تقرأها، تعدلها بـ text editor، وتعملها git commit.

---

## مثال تاني: كل السلالات

خلينا نعمل request تاني:

1. **الاسم:** `All Breeds`
2. **الـ Method:** GET
3. **الـ URL:**

<div dir="ltr">

```
https://dog.ceo/api/breeds/list/all
```

</div>

الـ response هيرجعلك JSON فيه كل سلالات الكلاب:

<div dir="ltr">

```json
{
  "message": {
    "affenpinscher": [],
    "african": [],
    "airedale": [],
    "akita": [],
    "appenzeller": [],
    "australian": ["kelpie", "shepherd"]
  },
  "status": "success"
}
```

</div>

---

## مثال تالت: سلالة معينة

1. **الاسم:** `Breed Images`
2. **الـ Method:** GET
3. **الـ URL:**

<div dir="ltr">

```
https://dog.ceo/api/breed/husky/images/random/3
```

</div>

الـ response هيرجعلك 3 صور عشوائية لكلاب Husky:

<div dir="ltr">

```json
{
  "message": [
    "https://images.dog.ceo/breeds/husky/n02110185_1469.jpg",
    "https://images.dog.ceo/breeds/husky/n02110185_2894.jpg",
    "https://images.dog.ceo/breeds/husky/n02110185_3952.jpg"
  ],
  "status": "success"
}
```

</div>

---

## الأخطاء الشائعة

| الخطأ | السبب | الحل |
|-------|-------|------|
| `Could not resolve host` | الـ URL غلط أو مفيش إنترنت | تأكد من الـ URL والاتصال |
| `Timeout` | الـ server بطيء أو مش متاح | جرب تاني أو زوّد الـ timeout |
| `404 Not Found` | الـ endpoint مش موجود | تأكد من الـ URL |

---

← [إنشاء Collection](./02-create-collection.md) | [تنظيم الطلبات](./04-organize-requests.md) →

</div>
