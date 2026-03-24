<div dir="rtl">

# الـ Environments

> 🟢 مبتدئ

---

## المشكلة

تخيل عندك API بتشتغل عليه وعندك 3 servers:
- **Development:** `http://localhost:3000`
- **Staging:** `https://staging-api.myapp.com`
- **Production:** `https://api.myapp.com`

لو عندك 30 request وعايز تغير من Dev لـ Staging → هتروح تغير الـ URL في الـ 30 request واحد واحد؟

لأ طبعاً.

---

## الحل: Environments

الـ Environment هو مجموعة **متغيرات** مربوطة ببيئة معينة. بتغير الـ environment → كل المتغيرات بتتغير تلقائي.

---

## إنشاء Environment

### الخطوات:
1. في الـ Sidebar اضغط على أيقونة الـ **Environments**
2. اختار **Create Environment**
3. سمّيه (مثال: `Development`)
4. ضيف المتغيرات اللي محتاجها

### مثال عملي: JSONPlaceholder

خلينا نعمل environment لـ JSONPlaceholder API:

**Environment: Development**

| Variable | Value |
|----------|-------|
| `baseUrl` | `https://jsonplaceholder.typicode.com` |
| `apiVersion` | `v1` |

ملف الـ environment على جهازك (`environments/development.bru`):

<div dir="ltr">

```bru
vars {
  baseUrl: https://jsonplaceholder.typicode.com
  apiVersion: v1
}
```

</div>

---

## استخدام المتغيرات

بدل ما تكتب الـ URL كامل في كل request، استخدم الـ variable:

<div dir="ltr">

```
{{baseUrl}}/posts
```

</div>

بدل:

<div dir="ltr">

```
https://jsonplaceholder.typicode.com/posts
```

</div>

كده لما تبدّل الـ environment → الـ URL بيتغير تلقائي!

---

## التبديل بين الـ Environments

- من الـ **شريط العلوي** أو الـ **Status bar** في الأسفل
- كل environment ليه **لون مميز** عشان تعرف انت فين بنظرة واحدة
- اختصار: `Ctrl/Cmd + E`

> ⚠️ **تحذير:** خلّي بالك انت في أي environment قبل ما تبعت request. مش عايز تبعت DELETE على production بالغلط!

---

## مثال عملي كامل

### 1. اعمل environment اسمه `Development`:

| Variable | Value |
|----------|-------|
| `baseUrl` | `https://jsonplaceholder.typicode.com` |

### 2. اعمل request اسمه `Get All Posts`:

<div dir="ltr">

```
GET {{baseUrl}}/posts
```

</div>

### 3. ابعت الـ request

Bruno هيستبدل `{{baseUrl}}` بـ `https://jsonplaceholder.typicode.com` وهيبعت:

<div dir="ltr">

```
GET https://jsonplaceholder.typicode.com/posts
```

</div>

---

## نصائح

- **سمّي الـ variables بأسماء واضحة** - `baseUrl` أحسن من `url`
- **لون الـ environments** مختلف عشان ما تغلطش - Production يبقى أحمر مثلاً
- **الـ secrets** (زي API keys) حطها في ملف `.env` مش في الـ environment. هنشرح ده بالتفصيل في [فصل المتغيرات](../08-variables/)

---

← [تنظيم الطلبات](./04-organize-requests.md) | [تشغيل Collection](./06-first-collection-run.md) →

</div>
