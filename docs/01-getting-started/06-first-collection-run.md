<div dir="rtl">

# تشغيل Collection

> 🟢 مبتدئ

---

## إيه هو الـ Collection Runner؟

بدل ما تبعت كل request لوحده واحد واحد، الـ Collection Runner بيشغّل **كل الـ requests** (أو folder معين) مرة واحدة بالترتيب.

ده مفيد لما:
- عايز تتأكد إن كل الـ endpoints شغالة
- عايز تشغّل اختبارات على الـ API كله
- عايز تعمل smoke test سريع

---

## تشغيل الـ Runner

### الخطوات:
1. كليك يمين على الـ **Collection** أو **Folder** في الـ Sidebar
2. اختار **Run**
3. اختار الـ **Environment** (لو عندك)
4. دوس **Run Collection**

---

## قراءة النتائج

بعد ما الـ Runner يخلص، هتشوف تقرير فيه:

| العمود | الوصف |
|--------|-------|
| **Request Name** | اسم الـ request |
| **Status** | الـ status code (200, 404, 500...) |
| **Time** | الوقت بالـ ms |
| **Size** | حجم الـ response |
| **Tests** | عدد الاختبارات اللي نجحت / فشلت (لو فيه) |

### مثال: تشغيل Dog API Collection

| Request | Status | Time |
|---------|--------|------|
| Random Dog Image | ✅ 200 OK | 180ms |
| All Breeds | ✅ 200 OK | 220ms |
| Breed Images | ✅ 200 OK | 195ms |

**كل حاجة خضرا = كل حاجة شغالة!** ✅

---

## تشغيل Folder معين بس

مش لازم تشغّل الـ collection كله. تقدر تختار folder واحد:

1. كليك يمين على الـ **Folder**
2. **Run**

ده مفيد لما يكون عندك collection كبير وعايز تختبر جزء معين.

---

## الفرق بين Bruno و Postman في النقطة دي

| النقطة | Bruno | Postman |
|--------|-------|---------|
| عدد الـ runs | **بدون حدود** | 25 run بس في الشهر (المجاني) |
| السعر | مجاني | محتاج Professional plan |

> 💡 **ده من أهم الأسباب اللي ناس بتنقل من Postman لـ Bruno.** Collection Runner من غير حدود = اختبارات من غير قلق.

---

## الخطوة الجاية

دلوقتي جربت الـ Runner بشكل بسيط. في فصول لاحقة هنتعلم:
- إضافة **اختبارات** لكل request عشان الـ Runner يتحقق من النتائج
- تشغيل الـ Runner من **سطر الأوامر** (CLI) في CI/CD pipelines
- **Data-driven testing** - تشغيل نفس الـ requests ببيانات مختلفة

---

← [الـ Environments](./05-environments.md) | [الإعدادات](./07-settings.md) →

</div>
