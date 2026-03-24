<div dir="rtl">

# Collection / Folder / Request Variables

## الفكرة

الـ 3 أنواع دي بتشتغل بنفس الطريقة، الفرق الوحيد هو النطاق (scope):

| النوع | نطاق التأثير |
|-------|-------------|
| Collection Variables | كل الـ requests في الـ collection |
| Folder Variables | كل الـ requests في الـ folder |
| Request Variables | request واحد بس |

---

## Collection Variables

**أين تتخزن:** في ملف `collection.bru`

```
meta {
  name: My API Collection
  type: collection
  version: 1
}

vars {
  apiVersion: v2
  maxPageSize: 100
  defaultFormat: json
  retryCount: 3
}
```

**الاستخدام في أي request في الـ collection:**
```
get {
  url: {{baseUrl}}/api/{{apiVersion}}/users
}

params:query {
  limit: {{maxPageSize}}
  format: {{defaultFormat}}
}
```

**متى تستخدم Collection Variables:**
- قيم مشتركة بين كل الـ requests (API version, default pagination)
- إعدادات ثابتة مش بتتغير بين الـ environments

---

## Folder Variables

**أين تتخزن:** في مجلد الـ folder (Bruno بيعمل ملف metadata)

مثال: عندك folder اسمه `admin` فيه requests خاصة بالـ admin:

```
vars {
  adminRole: super-admin
  adminEndpoint: /admin/api
}
```

كل الـ requests جوه الـ folder ده هتلاقي `{{adminRole}}` و `{{adminEndpoint}}`.

**متى تستخدم Folder Variables:**
- لما مجموعة requests بتشارك configuration مختلفة عن باقي الـ collection
- Resource-specific variables (مثلاً كل الـ user requests بتستخدم `/users` prefix)

---

## Request Variables

**أين تتخزن:** في ملف الـ `.bru` نفسه

```
meta {
  name: Get Single User
  type: http
  seq: 1
}

get {
  url: {{baseUrl}}/users/{{userId}}
  body: none
  auth: none
}

vars {
  userId: 42
  includeDetails: true
}

params:query {
  details: {{includeDetails}}
}
```

**متى تستخدم Request Variables:**
- Default values خاصة بـ request معين
- Test data للـ request ده
- Documentation لـ parameters متوقعة

---

## مثال عملي شامل

هيكل collection للـ blog API:

```
blog-api/
├── collection.bru          ← apiVersion: v1, pageSize: 20
├── environments/
│   └── default.bru         ← baseUrl
├── posts/                  ← folder vars: resourcePath: /posts
│   ├── get-all.bru         ← request vars: status: published
│   ├── get-single.bru      ← request vars: postId: 1
│   └── create.bru
└── comments/               ← folder vars: resourcePath: /comments
    ├── get-all.bru
    └── create.bru
```

**`collection.bru`:**
```
vars {
  apiVersion: v1
  pageSize: 20
}
```

**`posts/get-all.bru`:**
```
meta {
  name: Get All Posts
  type: http
  seq: 1
}

get {
  url: {{baseUrl}}/api/{{apiVersion}}/posts
  body: none
  auth: none
}

vars {
  status: published
}

params:query {
  page: 1
  limit: {{pageSize}}
  status: {{status}}
}
```

---

## تعديل Variables من الـ UI

في Bruno، اختار الـ request → اضغط **Vars** تاب. هتلاقي كل الـ variables المتاحة وتقدر تعدل فيها.

---

← [Environment Variables](03-environment-variables.md) | [Runtime Variables](05-runtime-variables.md) →

</div>
