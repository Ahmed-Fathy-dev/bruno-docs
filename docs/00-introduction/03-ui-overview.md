<div dir="rtl">

# واجهة المستخدم

> 🟢 مبتدئ

---

## نظرة عامة

واجهة Bruno مقسمة لـ 3 أجزاء رئيسية:

```
┌──────────────────────────────────────────────────┐
│                   Menu Bar                        │
├──────────┬───────────────────────────────────────┤
│          │                                       │
│          │         Request Panel                 │
│ Sidebar  │    (URL, Method, Headers, Body,       │
│          │     Auth, Script, Tests, Docs)        │
│ (Collections│                                    │
│  & Folders) ├───────────────────────────────────┤
│          │                                       │
│          │         Response Panel                │
│          │    (Status, Body, Headers,            │
│          │     Timeline, Size, Time)             │
│          │                                       │
└──────────┴───────────────────────────────────────┘
```

---

## 1. الـ Sidebar (الشريط الجانبي)

الجزء الشمال فيه:
- **Collections** - كل المجموعات المفتوحة
- **Folders** - التنظيم الداخلي لكل collection
- **Requests** - الطلبات الفردية
- **Environments** - التبديل بين البيئات

### عمليات الـ Sidebar:
- **كليك يمين** على أي عنصر → خيارات (إضافة، حذف، إعادة تسمية، نسخ)
- **سحب وإفلات** → ترتيب الـ requests والـ folders
- **بحث** → فلترة الـ requests بالاسم

---

## 2. الـ Request Panel (لوحة الطلب)

الجزء العلوي من المنطقة الرئيسية. فيه tabs:

| Tab | الوظيفة |
|-----|---------|
| **URL Bar** | كتابة الـ URL واختيار الـ HTTP method |
| **Params** | إضافة Query parameters و Path parameters |
| **Headers** | إضافة وتعديل الـ headers |
| **Body** | كتابة الـ request body (JSON, Form, XML, Text, Binary) |
| **Auth** | إعدادات المصادقة (Basic, Bearer, OAuth2, إلخ) |
| **Vars** | تعريف variables على مستوى الـ request |
| **Script** | كتابة Pre-request و Post-response scripts |
| **Assert** | إضافة Declarative assertions |
| **Tests** | كتابة Test scripts بـ JavaScript |
| **Docs** | كتابة documentation بـ Markdown |

### الـ URL Bar

```
┌─────────┬────────────────────────────────────┬──────┐
│  GET ▼  │ https://api.example.com/users      │ Send │
└─────────┴────────────────────────────────────┴──────┘
```

- **الـ Method dropdown** (يسار): اختار GET, POST, PUT, DELETE, PATCH, إلخ
- **الـ URL field** (في النص): اكتب الـ endpoint
- **زرار Send** (يمين): بيبعت الـ request

---

## 3. الـ Response Panel (لوحة الرد)

الجزء السفلي. بيظهر بعد ما تبعت الـ request:

| العنصر | الوصف |
|--------|-------|
| **Status** | الـ status code والـ status text (مثال: `200 OK`) |
| **Body** | محتوى الرد - بيتعرض كـ JSON أو XML أو HTML أو Raw |
| **Headers** | الـ response headers |
| **Timeline** | تفاصيل التوقيت (DNS, Connect, TLS, Transfer) |
| **Size** | حجم الـ response بالـ bytes |
| **Time** | الوقت اللي أخذه الـ request بالـ milliseconds |

### أوضاع عرض الـ Body:

| الوضع | الوصف |
|-------|-------|
| **Pretty** | JSON/XML منسق وملون |
| **Raw** | النص كما هو بدون تنسيق |
| **Preview** | عرض HTML في الـ browser |

---

## 4. شريط الحالة (Status Bar)

في أسفل الشاشة:
- الـ **Environment** الحالي (مع لون مميز)
- معلومات عن الـ collection

---

## الإعدادات السريعة

### الوصول للإعدادات:
- من القائمة: **Bruno → Preferences** (macOS) أو **File → Preferences** (Windows/Linux)
- أو اختصار لوحة المفاتيح

### أهم الإعدادات:

| الإعداد | الوصف |
|---------|-------|
| **Font Size** | حجم الخط |
| **Theme** | المظهر (فاتح / غامق) |
| **Proxy** | إعدادات الـ proxy |
| **SSL Verification** | التحقق من شهادات SSL |
| **Timeout** | المدة القصوى للانتظار |
| **JavaScript Sandbox** | Safe Mode أو Developer Mode |

---

## اختصارات لوحة المفاتيح الأساسية

| الاختصار | الوظيفة |
|----------|---------|
| `Ctrl/Cmd + Enter` | إرسال الـ request |
| `Ctrl/Cmd + N` | request جديد |
| `Ctrl/Cmd + S` | حفظ |
| `Ctrl/Cmd + E` | التبديل بين الـ environments |
| `Ctrl/Cmd + B` | إظهار/إخفاء الـ sidebar |

> 💡 **نصيحة:** القائمة الكاملة للاختصارات موجودة في [الملاحق - اختصارات لوحة المفاتيح](../21-appendix/01-keyboard-shortcuts.md)

---

← [التثبيت](./02-installation.md) | [Bruno مقابل الأدوات التانية](./04-bruno-vs-others.md) →

</div>
