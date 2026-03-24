<div dir="rtl">

# الإعدادات

> 🟢 مبتدئ

---

## الوصول للإعدادات

- **macOS:** Bruno → Preferences
- **Windows/Linux:** File → Preferences

---

## الإعدادات الأساسية

### المظهر

| الإعداد | الوصف |
|---------|-------|
| **Theme** | فاتح (Light) أو غامق (Dark) |
| **Font Size** | حجم الخط في الـ editor |

### الشبكة

| الإعداد | الوصف | القيمة الافتراضية |
|---------|-------|-------------------|
| **Request Timeout** | أقصى وقت انتظار للـ response | 30 ثانية |
| **SSL/TLS Certificate Verification** | التحقق من شهادة الـ server | مفعّل |
| **Max Redirects** | أقصى عدد لعمليات التحويل | 25 |

### Proxy

لو شغال ورا proxy في الشغل:

| الإعداد | الوصف |
|---------|-------|
| **HTTP Proxy** | عنوان الـ proxy لطلبات HTTP |
| **HTTPS Proxy** | عنوان الـ proxy لطلبات HTTPS |
| **No Proxy** | domains مش بتمر من الـ proxy |

---

## JavaScript Sandbox

ده إعداد مهم جداً بيأثر على الـ scripts:

### Safe Mode (الافتراضي)
- الـ scripts بتشتغل في **بيئة معزولة**
- مش بتقدر تستخدم `require()` أو توصل لملفات على جهازك
- أأمن - مناسب لأغلب الاستخدامات
- المكتبات المتاحة: axios, chai, moment, uuid, crypto-js, jsonwebtoken

### Developer Mode
- الـ scripts بتقدر تعمل كل حاجة (وصول كامل للنظام)
- تقدر تستخدم `require()` وتحمّل مكتبات إضافية
- مكتبات إضافية: node-fetch, lodash, ajv, cheerio, xml2js
- **استخدمه بس لما تكون محتاج فعلاً**

### تفعيل Developer Mode:

من الإعدادات:
- غيّر الـ **JavaScript Sandbox** لـ `Developer`

أو من الـ CLI:

<div dir="ltr">

```bash
bru run --sandbox=developer
```

</div>

> ⚠️ **تحذير:** Developer Mode بيدي الـ scripts صلاحيات كاملة. متفعلهوش إلا لما تكون فاهم إيه اللي الـ scripts بتعمله.

---

## إعدادات الـ Collection

كل collection ليه إعدادات خاصة بيه:

1. كليك يمين على الـ Collection
2. **Settings**

### إعدادات متاحة:

| الإعداد | الوصف |
|---------|-------|
| **Collection Name** | اسم الـ collection |
| **Base URL** | الـ URL الأساسي (اختياري) |
| **Auth** | authentication مشترك لكل الـ requests |
| **Headers** | headers مشتركة لكل الـ requests |
| **Script** | scripts بتشتغل قبل/بعد كل request في الـ collection |
| **Proxy** | إعدادات proxy خاصة بالـ collection |
| **Client Certificates** | شهادات SSL خاصة |

> 💡 **نصيحة:** الإعدادات اللي بتحطها على مستوى الـ Collection بتتطبق على كل الـ requests جواه. ده بيوفر عليك إنك تكرر نفس الإعدادات في كل request.

---

## ملخص الفصل

في الفصل ده اتعلمت:
- ✅ إنشاء Workspace و Collection
- ✅ إنشاء وإرسال أول Request
- ✅ تنظيم الـ Requests في Folders
- ✅ استخدام Environments والمتغيرات
- ✅ تشغيل Collection Runner
- ✅ ضبط الإعدادات

**الفصل الجاي** هندخل في التفاصيل: كل HTTP methods، أنواع الـ Body، الـ Headers، الـ Query/Path parameters، والـ Response handling.

---

← [تشغيل Collection](./06-first-collection-run.md) | [الفصل التالي: إرسال الطلبات](../02-sending-requests/) →

</div>
