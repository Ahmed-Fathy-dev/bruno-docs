<div dir="rtl">

# Changelog التوثيق

## إصدارات التوثيق

### v1.0.0 (مارس 2024)

الإصدار الأول من التوثيق العربي الشامل لـ Bruno.

#### الفصول المضافة

| الفصل | المحتوى |
|-------|---------|
| 00 - المقدمة | نظرة عامة على Bruno وفلسفته |
| 01 - البداية | التثبيت وأول request |
| 02 - إرسال الطلبات | HTTP methods, headers, body types |
| 03 - GraphQL | Queries, Mutations, Subscriptions |
| 04 - gRPC | Protobuf, Streaming |
| 05 - WebSocket | Connections, Messages, Scripting |
| 06 - SOAP | XML requests |
| 07 - المصادقة | Basic, Bearer, API Key, OAuth2, AWS, mTLS |
| 08 - المتغيرات | 7 أنواع والـ precedence order |
| 09 - Scripting | req/res/bru objects, libraries |
| 10 - Testing | Assertions, Chai tests, Data-driven |
| 11 - Secrets Management | .env, Vault, AWS, Azure |
| 12 - لغة Bru | الـ DSL الخاص بـ Bruno |
| 13 - CLI | Commands, Reporters, CI/CD |
| 14 - Git Integration | Setup, Collaboration, Platforms |
| 15 - OpenAPI | Import, Export, API-first |
| 16 - الهجرة | من Postman وInsomnia |
| 17 - التوثيق | Inline docs, Collection docs |
| 18 - Debugging | DevTools, Timeline, Troubleshooting |
| 19 - مواضيع متقدمة | Visualization, AI, Enterprise |
| 20 - مقارنة الأدوات | Bruno vs Postman, Insomnia, etc |
| 21 - الملاحق | Shortcuts, FAQ, Resources |

#### APIs المستخدمة في الأمثلة

- JSONPlaceholder (Posts, Users)
- ReqRes (Auth, CRUD)
- HTTPBin (Headers, Auth testing)
- Countries GraphQL API

---

## إزاي تساهم في التوثيق

### إضافة محتوى جديد

```bash
git clone <repo-url>
cd bruno-arabic-docs

# أنشئ branch جديد
git checkout -b docs/add-chapter-22

# أضف الملفات
# ...

# Commit
git commit -m "docs: add chapter 22 - advanced patterns"
git push origin docs/add-chapter-22
# افتح PR
```

### معايير الكتابة

- العامية المصرية الواضحة
- المصطلحات التقنية بالإنجليزية
- أمثلة من APIs مجانية وحقيقية
- الـ code comments بالإنجليزية
- `<div dir="rtl">` في بداية كل ملف

### أنواع المساهمات المرحب بها

- ✅ تصحيح أخطاء لغوية أو تقنية
- ✅ إضافة أمثلة جديدة
- ✅ فصول جديدة لمواضيع غير مغطاة
- ✅ ترجمة أفضل لمصطلح معين
- ✅ screenshots وصور توضيحية

---

## Bruno Versions المغطاة

التوثيق ده كُتب مع Bruno v1.x. بعض الـ features ممكن تتغير في إصدارات أحدث. دايماً راجع الـ [official docs](https://docs.usebruno.com) للأحدث.

---

← [الموارد والروابط](03-resources.md) | [الصفحة الرئيسية](../../README.md) →

</div>
