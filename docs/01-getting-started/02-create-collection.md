<div dir="rtl">

# إنشاء Collection

> 🟢 مبتدئ

---

## إيه هو الـ Collection؟

تخيل إنك شغال على مشروع وعندك 50 API endpoint...
كل endpoint محتاج headers معينة و authentication معينة...

المشكلة: لو كل مرة هتكتب الـ URL والـ headers من الأول، ده هياخد وقت رهيب.

الحل: **Collection** في Bruno هو ببساطة فولدر على جهازك فيه كل الـ requests بتاعتك منظمة في folders و subfolders.

---

## إنشاء Collection جديد

### الخطوات:

1. في الـ Sidebar، دوس على **Create Collection** أو استخدم `Ctrl/Cmd + N`
2. اكتب اسم الـ Collection (مثال: `Dog API`)
3. Bruno هينشئ فولدر جديد في الـ Workspace بتاعك

### إيه اللي بيحصل على جهازك:

<div dir="ltr">

```
bruno-learning/
└── Dog API/
    └── collection.bru          ← Bruno created this
```

</div>

ملف `collection.bru` هو ملف إعدادات الـ collection. شكله كده:

<div dir="ltr">

```bru
meta {
  name: Dog API
}
```

</div>

---

## مثال عملي: مجموعة Dog API

خلينا نعمل collection بسيط عشان نتعلم عليه:

1. **الاسم:** `Dog API`
2. **الـ API:** [dog.ceo/api](https://dog.ceo/api) - API مجاني بيرجعلك صور كلاب 🐕
3. **ليه الـ API ده؟** بسيط، مجاني، ومش محتاج authentication

> 💡 **نصيحة:** دايماً ابدأ تعلم أداة جديدة مع API بسيط. بعد ما تفهم الأساسيات، انقل لـ APIs أعقد.

---

## تنظيم الـ Collection

تقدر تضيف Folders جوه الـ Collection عشان تنظم الـ requests:

<div dir="ltr">

```
Dog API/
├── collection.bru
├── environments/
│   └── default.bru
├── breeds/                     ← Folder
│   ├── all-breeds.bru
│   └── breed-images.bru
└── random/                     ← Folder
    └── random-image.bru
```

</div>

### إنشاء Folder:
1. كليك يمين على الـ Collection في الـ Sidebar
2. اختار **New Folder**
3. سمّيه (مثال: `breeds`)

---

## استيراد Collection جاهز

عندك Collection من حد تاني أو من Postman؟ تقدر تستورده:

1. **Bruno Collection:** من القائمة → **Open Collection** → اختار المجلد
2. **Postman:** من القائمة → **Import Collection** → اختار ملف Postman JSON
3. **OpenAPI:** من القائمة → **Import Collection** → اختار ملف OpenAPI/Swagger

> 📁 **أمثلة جاهزة:** في المجلد [`examples/collections/`](../../examples/collections/) هتلاقي مجموعات جاهزة تقدر تستوردها مباشرة.

---

← [إنشاء Workspace](./01-create-workspace.md) | [إنشاء Request](./03-create-request.md) →

</div>
