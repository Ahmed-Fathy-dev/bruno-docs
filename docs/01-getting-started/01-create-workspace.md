<div dir="rtl">

# إنشاء Workspace

> 🟢 مبتدئ

---

## إيه هو الـ Workspace؟

الـ Workspace في Bruno هو ببساطة **مجلد على جهازك** بيحتوي على كل الـ collections بتاعتك.

تخيله كـ "مكتب افتراضي" - كل المشاريع بتاعتك موجودة فيه.

---

## إنشاء Workspace جديد

### الخطوات:

1. افتح Bruno
2. لو أول مرة تفتحه هيسألك تختار مجلد الـ Workspace
3. لو مش أول مرة: **من القائمة → Open Workspace** أو اعمل Workspace جديد
4. اختار مجلد على جهازك (أو اعمل واحد جديد)

### مثال عملي:

خلينا نعمل workspace لتعلم Bruno:

<div dir="ltr">

```
D:\Projects\bruno-learning\     ← Workspace folder
```

</div>

أو على macOS/Linux:

<div dir="ltr">

```
~/projects/bruno-learning/      ← Workspace folder
```

</div>

---

## هيكل الـ Workspace

بعد ما تضيف collections، المجلد هيبقى شكله كده:

<div dir="ltr">

```
bruno-learning/
├── dog-api/                    ← Collection 1
│   ├── collection.bru
│   ├── environments/
│   │   └── default.bru
│   ├── random-image.bru
│   └── all-breeds.bru
│
├── jsonplaceholder/            ← Collection 2
│   ├── collection.bru
│   ├── environments/
│   │   └── development.bru
│   └── posts/
│       ├── get-all-posts.bru
│       └── create-post.bru
│
└── my-project-api/             ← Collection 3
    └── ...
```

</div>

> 💡 **النقطة المهمة:** كل الملفات دي ملفات نصية عادية على جهازك. مفيش database ومفيش cloud. لو عملت `ls` في الـ terminal هتشوفها.

---

## نصائح

- اختار مكان سهل توصله (مش جوه Application Data أو مسارات معقدة)
- لو هتشتغل مع فريق → حط الـ workspace في Git repo
- تقدر تفتح أكتر من workspace بس كل مرة workspace واحد بس

---

← [فهرس الفصل](./README.md) | [إنشاء Collection](./02-create-collection.md) →

</div>
