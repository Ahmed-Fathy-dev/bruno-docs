<div dir="rtl">

# التعاون عبر CLI

## سيناريو: بدون فتح Bruno UI

أحياناً محتاج تشغّل أو تشارك collections من غير ما تفتح Bruno. مثلاً في الـ CI/CD أو على server.

---

## الـ Workflow الكامل

```bash
# 1. Clone الـ collection
git clone git@github.com:company/api-collection.git
cd api-collection

# 2. أنشئ branch جديد
git checkout -b feature/new-endpoints

# 3. أضف الـ requests (ملفات .bru) يدوياً أو من Bruno
# إذا فتحت Bruno وعدّلت، الملفات بتتحفظ تلقائياً

# 4. شغّل الاختبارات
bru run --env development tests/

# 5. Commit وPush
git add .
git commit -m "feat: add new payment endpoints"
git push origin feature/new-endpoints

# 6. افتح PR من CLI
gh pr create --title "Add payment endpoints" --body "Adds charge, refund, and history endpoints"
```

---

## إنشاء .bru Files يدوياً

لو محتاج تضيف request من غير Bruno UI:

```bash
# أنشئ الملف
cat > payments/charge.bru << 'EOF'
meta {
  name: Charge Card
  type: http
  seq: 1
}

post {
  url: {{baseUrl}}/payments/charge
  body: json
  auth: bearer
}

auth:bearer {
  token: {{authToken}}
}

body:json {
  {
    "amount": 100,
    "currency": "USD"
  }
}

assert {
  res.status: equals 200
}
EOF

git add payments/charge.bru
git commit -m "feat: add charge endpoint"
```

---

## تحديث الـ Collection

```bash
# سحب آخر تعديلات
git pull origin main

# لو في conflicts في .bru files
git status
# بتظهر الملفات المتعارضة

# حل الـ conflict يدوياً أو بـ editor
# .bru files نصية - سهل تحل conflicts فيها

git add .
git commit -m "merge: resolve conflicts in users endpoints"
```

---

## Git Hooks لتشغيل Tests تلقائياً

```bash
# .git/hooks/pre-push
#!/bin/bash
echo "Running API tests before push..."
bru run --env ci --bail tests/smoke/

if [ $? -ne 0 ]; then
  echo "API tests failed! Push cancelled."
  exit 1
fi

echo "All tests passed. Pushing..."
exit 0
```

```bash
chmod +x .git/hooks/pre-push
```

دلوقتي كل مرة تعمل `git push`، Bruno بيشغّل الـ smoke tests الأول. لو فيه حاجة اتكسرت، الـ push بيتمنع.

---

## خلاصة فصل Git

Bruno + Git = تعاون مجاني وقوي:
- **مفيش fees** للـ team collaboration
- **Code review** حقيقي على الـ API requests
- **Version history** لكل تغيير
- **Branching** للـ feature development
- **CI/CD** integration تلقائي
- **Self-hosted** على أي Git platform

---

← [Git Platforms](04-platforms.md) | [الفصل 15 - OpenAPI](../15-openapi/README.md) →

</div>
