<div dir="rtl">

# تنظيم الطلبات

> 🟢 مبتدئ

---

## ليه التنظيم مهم؟

لما الـ collection بتاعك يكبر ويبقى فيه 20-30-50 request... لو كلهم في مستوى واحد من غير تنظيم هتتوه.

الحل: **Folders** و**ترتيب** واضح.

---

## إنشاء Folders

### الخطوات:
1. كليك يمين على الـ Collection
2. **New Folder**
3. اكتب اسم الـ Folder

### مثال: تنظيم Dog API

<div dir="ltr">

```
Dog API/
├── collection.bru
├── breeds/
│   ├── all-breeds.bru          # GET /breeds/list/all
│   ├── breed-images.bru        # GET /breed/{breed}/images
│   └── sub-breeds.bru          # GET /breed/{breed}/list
└── random/
    ├── random-image.bru        # GET /breeds/image/random
    └── random-multiple.bru     # GET /breeds/image/random/{count}
```

</div>

---

## نقل الـ Requests

### من الواجهة:
- **سحب وإفلات** (Drag & Drop) الـ request من مكان لمكان

### من الملفات:
بما إن كل request ملف `.bru` → تقدر تنقله من فولدر لفولدر على جهازك مباشرة.

---

## إعادة التسمية

- كليك يمين → **Rename**
- أو عدّل اسم الملف مباشرة على جهازك

---

## ترتيب الـ Requests

الـ requests بتتنفذ بالترتيب لما تشغّل الـ Collection Runner. الترتيب بيتحدد بالـ `seq` في ملف `.bru`:

<div dir="ltr">

```bru
meta {
  name: All Breeds
  type: http
  seq: 1          # ← sequence number
}
```

</div>

تقدر تغير الترتيب من الواجهة بالسحب والإفلات أو بتعديل الرقم ده.

---

## نصائح للتنظيم

| النصيحة | الوصف |
|---------|-------|
| **قسّم حسب الـ Resource** | folder لكل resource (users, posts, comments) |
| **سمّي بوضوح** | `Get All Users` أحسن من `Request 1` |
| **رتّب منطقياً** | CRUD order: Create → Read → Update → Delete |
| **استخدم Folders متداخلة** | لو الـ API معقد، اعمل sub-folders |

---

← [إنشاء Request](./03-create-request.md) | [الـ Environments](./05-environments.md) →

</div>
