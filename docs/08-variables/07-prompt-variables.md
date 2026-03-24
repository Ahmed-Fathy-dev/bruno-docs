<div dir="rtl">

# Prompt Variables

## إيه هي Prompt Variables؟

متغيرات بتسألك عن قيمتها وقت التشغيل. قبل ما Bruno يبعت الـ request، بيظهرلك dialog بيطلب منك تدخل القيمة.

---

## الصيغة

```
{{?Prompt Message Here}}
```

الـ `?` هي اللي بتقول لـ Bruno "اسأل المستخدم".

---

## مثال أساسي

```
meta {
  name: Get User by ID
  type: http
  seq: 1
}

get {
  url: {{baseUrl}}/users/{{?Enter User ID}}
  body: none
  auth: none
}
```

لما تشغل الـ request، Bruno هيسألك: "Enter User ID"، تكتب مثلاً `42`، وبيبعت الـ request على `/users/42`.

---

## أمثلة استخدام

### بحث مرن
```
get {
  url: {{baseUrl}}/search
  body: none
  auth: none
}

params:query {
  q: {{?Enter search keyword}}
  category: {{?Enter category (or leave empty)}}
}
```

### حذف مع تأكيد
```
delete {
  url: {{baseUrl}}/users/{{?Enter User ID to delete}}
  body: none
  auth: bearer
}
```

### Login تفاعلي
```
post {
  url: {{baseUrl}}/auth/login
  body: json
  auth: none
}

body:json {
  {
    "username": "{{?Username}}",
    "password": "{{?Password}}"
  }
}
```

---

## متى تستخدم Prompt Variables؟

**مناسبة لـ:**
- Requests بتحتاج input مختلف في كل مرة
- Destructive operations (delete, update) عشان تتأكد من الـ ID
- Quick testing بدون ما تعدل في الـ file
- Demo collections بتشاركها مع الفريق

**مش مناسبة لـ:**
- Automated collection runs (الـ prompt هيوقف الـ automation)
- CI/CD pipelines
- Regression testing

---

## Prompt مع قيمة افتراضية

مش موجودة في Bruno بشكل مباشر، بس تقدر تعمل workaround بالـ scripting:

```javascript
// Pre-request script
const userId = bru.getVar("userId") || "1"; // Default to 1
bru.setVar("userId", userId);
```

---

← [Process Env / .env](06-process-env-dotenv.md) | [Variable Interpolation](08-variable-interpolation.md) →

</div>
