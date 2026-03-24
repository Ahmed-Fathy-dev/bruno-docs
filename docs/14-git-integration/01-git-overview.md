<div dir="rtl">

# نظرة عامة على Git Integration

## المشكلة مع Postman

في Postman، التعاون في الفريق يحتاج:
- Postman account لكل شخص
- Workspace مشترك (مدفوع في الـ plans الكبيرة)
- المعلومات محفوظة على سيرفرات Postman
- مفيش code review حقيقي للـ API requests

في مارس 2026، Postman ألغى الـ free team collaboration وبدأ يطلب خطة مدفوعة لأي تعاون فريق.

---

## الحل في Bruno: Git-Native

Bruno بيحفظ كل حاجة كملفات نصية عادية على جهازك:

```
my-api-collection/
├── collection.bru
├── .gitignore
├── environments/
│   ├── development.bru
│   └── production.bru
├── posts/
│   ├── get-all.bru
│   └── create.bru
└── users/
    ├── login.bru
    └── get-profile.bru
```

هذه الملفات = Git repository عادي.

---

## ليه ده أفضل؟

### تعاون مجاني
```bash
git push origin main    # بتشارك مع الفريق
git pull                # بتاخد آخر تعديلات
```
استخدم GitHub/GitLab/Bitbucket المجاني.

### Code Review حقيقي
```diff
# PR على GitHub - بتشوف التغيير بوضوح
- url: {{baseUrl}}/users
+ url: {{baseUrl}}/api/v2/users

- body: none
+ body: json
+
+ body:json {
+   { "active": true }
+ }
```

### تاريخ كامل
```bash
git log --oneline posts/get-all.bru
# a3f2c1 feat: add pagination to get-all-posts
# b1d4e9 fix: update timeout for slow endpoint
# c2f5a3 feat: add auth header
```

### Branching
```bash
git checkout -b feature/add-payment-api
# تطوّر الـ API في branch منفصل
# ثم PR → review → merge
```

---

## Bruno Pro vs الطريقة العادية

Bruno عنده **Git GUI** داخل الـ app نفسه (في النسخة Pro)، لكن مش محتاجه:

| الميزة | Bruno Free + Git CLI | Bruno Pro |
|--------|---------------------|-----------|
| Init repo | `git init` | ✅ من الـ UI |
| Clone | `git clone` | ✅ من الـ UI |
| Pull | `git pull` | ✅ من الـ UI |
| Push | `git push` | ✅ Pro فقط |
| Commit | `git commit` | ✅ Pro فقط |
| Conflict Resolution | editor/CLI | ✅ Pro visual |

**للمطورين:** الـ CLI أسرع وأسهل. الـ Pro UI مفيد للناس غير المتعودين على Git.

---

← [الفهرس](README.md) | [إعداد Git](02-gui-setup.md) →

</div>
