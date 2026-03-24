<div dir="rtl">

# أنواع المتغيرات

## الـ 7 أنواع بالترتيب من الأعلى للأقل أولوية

```
┌─────────────────────────────────────────┐
│  1. Runtime Variables      (الأعلى)     │ ← بتتعمل بالـ script
├─────────────────────────────────────────┤
│  2. Request Variables                   │ ← vars block في الـ request
├─────────────────────────────────────────┤
│  3. Folder Variables                    │ ← vars block في الـ folder
├─────────────────────────────────────────┤
│  4. Collection Variables                │ ← vars block في collection.bru
├─────────────────────────────────────────┤
│  5. Environment Variables               │ ← الـ environment المختار
├─────────────────────────────────────────┤
│  6. Global Variables                    │ ← Bruno Preferences
├─────────────────────────────────────────┤
│  7. Process Environment (.env)  (الأقل) │ ← ملف .env
└─────────────────────────────────────────┘
```

**القاعدة:** لو نفس اسم المتغير موجود في أكتر من مكان، المستوى الأعلى بياخد الأسبقية.

---

## 1. Runtime Variables

**النطاق:** مؤقت - بيختفي لما تقفل Bruno أو تعمل reset
**كيف تعملها:**

```javascript
// في Pre/Post Request Script
bru.setVar("userId", "42");
bru.setVar("authToken", res.getBody().token);

// كيف تقرأها
const token = bru.getVar("authToken");
```

**الاستخدام الشائع:** حفظ token من response الـ login واستخدامه في requests تانية.

---

## 2. Request Variables

**النطاق:** request واحد بس
**كيف تعملها في `.bru`:**

```
vars {
  userId: 42
  format: json
}
```

وتستخدمها في نفس الـ request:
```
get {
  url: {{baseUrl}}/users/{{userId}}
}
```

---

## 3. Folder Variables

**النطاق:** كل الـ requests في الـ folder
**كيف تعملها:** Bruno بيخليك تضيف vars للـ folder من الـ UI

في ملف الـ folder (لو موجود):
```
vars {
  resourceType: posts
  pageSize: 10
}
```

---

## 4. Collection Variables

**النطاق:** كل الـ requests في الـ collection
**كيف تعملها في `collection.bru`:**

```
vars {
  apiVersion: v2
  maxRetries: 3
}
```

أو من الـ UI: Collections panel → النقاط الثلاث → Settings → Variables

---

## 5. Environment Variables

**النطاق:** حسب الـ environment المختار
**كيف تعملها:**

في ملف `environments/production.bru`:
```
vars {
  baseUrl: https://api.myapp.com
  debug: false
}
```

في ملف `environments/development.bru`:
```
vars {
  baseUrl: http://localhost:3000
  debug: true
}
```

**الاستخدام:** اختار الـ environment من الـ dropdown في Bruno.

---

## 6. Global Variables

**النطاق:** كل الـ collections على جهازك
**كيف تعملها:** Bruno Settings → Preferences → Global Variables

أو بالـ script:
```javascript
bru.setGlobalVar("myGlobalSetting", "value");
```

**استخدمها بحذر** - بتتأثر على كل الـ collections.

---

## 7. Process Environment (.env)

**النطاق:** متغيرات النظام وملف `.env`
**كيف تعملها:**

1. أنشئ ملف `.env` في مجلد الـ collection:
```env
DB_URL=postgresql://localhost:5432/mydb
API_SECRET=super-secret-key
```

2. استخدمها في الـ requests:
```
{{process.env.API_SECRET}}
```

**أو بالـ script:**
```javascript
const secret = process.env.API_SECRET;
```

> **مهم:** الـ `.env` files مش بتتحفظ في Git. دايماً ضيفها في `.gitignore`.

---

## مثال شامل

```
collection.bru:
  vars { apiVersion: v2 }              ← Collection Variable

environments/dev.bru:
  vars { baseUrl: http://localhost }   ← Environment Variable

requests/get-user.bru:
  vars { userId: 123 }                 ← Request Variable

.env:
  API_SECRET=sk-abc123                 ← Process Env
```

Request:
```
GET {{baseUrl}}/api/{{apiVersion}}/users/{{userId}}
Authorization: Bearer {{process.env.API_SECRET}}
```

---

← [نظرة عامة](01-variables-overview.md) | [Environment Variables](03-environment-variables.md) →

</div>
