<div dir="rtl">

# Environment Variables

## إيه هي الـ Environments؟

الـ Environment هو مجموعة متغيرات بتتغير حسب السياق. مثلاً:
- **Development**: بتشتغل على جهازك المحلي
- **Staging**: Server اختبار قبل الـ production
- **Production**: السيرفر الحقيقي

بدل ما تغير الـ URL في كل request يدوياً لما تتبدل بين الـ environments، بتغير الـ environment من dropdown واحد.

---

## إنشاء Environments

### من الـ UI

1. افتح الـ collection
2. اضغط على **Environment** dropdown (فوق يمين)
3. اختار **Configure**
4. اضغط **+** لإضافة environment جديد
5. ادخل الاسم والمتغيرات

### بإنشاء ملفات يدوياً

أنشئ مجلد `environments` داخل الـ collection، وكل environment ملف `.bru`:

**`environments/development.bru`:**
```
vars {
  baseUrl: http://localhost:3000
  dbName: myapp_dev
  debug: true
  logLevel: verbose
}
```

**`environments/staging.bru`:**
```
vars {
  baseUrl: https://staging.myapp.com
  dbName: myapp_staging
  debug: true
  logLevel: info
}
```

**`environments/production.bru`:**
```
vars {
  baseUrl: https://api.myapp.com
  dbName: myapp_prod
  debug: false
  logLevel: error
}
```

---

## التبديل بين الـ Environments

1. في Bruno، في الـ toolbar اللي فوق يمين
2. اختار الـ environment من الـ dropdown
3. كل الـ requests هتستخدم متغيرات الـ environment ده تلقائياً

---

## مثال عملي مع JSONPlaceholder

**`environments/development.bru`:**
```
vars {
  baseUrl: https://jsonplaceholder.typicode.com
  timeout: 5000
}
```

**`environments/local.bru`:**
```
vars {
  baseUrl: http://localhost:3000
  timeout: 30000
}
```

**Request:**
```
meta {
  name: Get All Posts
  type: http
  seq: 1
}

get {
  url: {{baseUrl}}/posts
  body: none
  auth: none
}
```

لو اخترت environment `development`: بيروح لـ JSONPlaceholder.
لو اخترت environment `local`: بيروح لـ localhost.

---

## متغيرات سرية في الـ Environments

بعض المتغيرات حساسة (API keys, passwords). عندك خيارين:

### 1. Secret Variables
في Bruno، ممكن تعمل متغير كـ **secret** - بيظهر كـ `*****` في الـ UI وما بيتحفظش في الـ `.bru` file.

### 2. متغيرات من `.env`
الأحسن للـ secrets إنها تيجي من ملف `.env`:

```env
# .env
DB_PASSWORD=super-secret
API_KEY=sk-1234567890
```

وفي الـ request:
```
{{process.env.DB_PASSWORD}}
```

---

## الـ Environment مش موجود (No Environment)

Bruno ممكن يشتغل من غير environment. الـ requests هتستخدم بس الـ collection variables والـ runtime variables.

مفيد لـ simple collections مش محتاجة تتنقل بين environments.

---

## Secrets في Git

> **⚠️ قاعدة أساسية:** الـ secrets (passwords, API keys) **مش بتتحفظ في Git**.

الـ solution المتفق عليها:
- المتغيرات العادية (URLs, versions): في ملفات `.bru` → بتتحفظ في Git ✅
- الـ secrets: في ملف `.env` → في `.gitignore` ❌ (مش في Git)
- مثال على `.env.example` بيتحفظ في Git كـ template بدون قيم حقيقية ✅

---

← [أنواع المتغيرات](02-variable-types.md) | [Collection/Folder/Request Variables](04-collection-folder-request-vars.md) →

</div>
