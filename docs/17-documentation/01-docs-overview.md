<div dir="rtl">

# التوثيق داخل Bruno

## ليه Documentation داخل Bruno؟

Documentation جنب الـ request نفسه بيحل مشكلة حقيقية:

- مش محتاج تفتح Confluence أو Notion عشان تعرف إيه هذا الـ request
- الـ docs بتتحفظ في نفس Git repo مع الـ requests
- لما الـ request يتغير، الـ docs بتتغير معاه في نفس الـ commit
- الـ code reviewer بيشوف الـ docs تغيرت مع الـ request

---

## مستويات التوثيق

```
Workspace Level
  └── Collection Level      ← README للـ API كله
        └── Folder Level    ← وصف مجموعة endpoints
              └── Request Level ← تفاصيل كل endpoint
```

---

## Bruno بيدعم Markdown كامل

في الـ `docs` tag، بتكتب Markdown عادي:

```
docs {
  # Create User Endpoint

  Creates a new user account in the system.

  ## Authentication
  Requires Bearer token with `users:write` scope.

  ## Rate Limiting
  - 100 requests per minute per IP
  - 1000 requests per hour per token

  ## Example Response
  ```json
  {
    "id": 42,
    "name": "Ahmed Mohamed",
    "email": "ahmed@example.com"
  }
  ```

  ## Notes
  - Email must be unique
  - Password must be at least 8 characters
}
```

Bruno بيعرض الـ docs في تاب **Docs** مع Markdown rendering كامل.

---

## فائدة Git مع الـ Docs

لما تعمل commit:
```bash
git commit -m "feat: add rate limiting to create-user endpoint"
```

الـ diff بيشمل التغيير في الـ request والـ docs في نفس الوقت:
```diff
+ headers {
+   X-Rate-Limit-Policy: standard
+ }

 docs {
-  No rate limiting.
+  ## Rate Limiting
+  - 100 requests per minute per IP
 }
```

---

← [الفهرس](README.md) | [توثيق الـ Request](02-request-docs.md) →

</div>
