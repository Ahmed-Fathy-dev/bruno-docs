<div dir="rtl">

# ملف .env

## إعداد ملف .env مع Bruno

Bruno بيقرأ ملف `.env` تلقائياً لو كان موجود في نفس مجلد الـ collection.

---

## إنشاء الملف

أنشئ ملف `.env` في مجلد الـ collection:

```env
# API Keys
OPENAI_API_KEY=sk-proj-abc123
STRIPE_SECRET_KEY=sk_test_xyz789
SENDGRID_API_KEY=SG.abc...

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=myapp_dev
DB_USER=postgres
DB_PASSWORD=dev_password_123

# Auth
JWT_SECRET=my-super-secret-jwt-key-256-bits
REFRESH_TOKEN_SECRET=another-secret-key

# External Services
AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCY
AWS_REGION=us-east-1
```

---

## الاستخدام في Requests

**صيغة `process.env.VARIABLE_NAME`:**

```
auth:bearer {
  token: {{process.env.JWT_SECRET}}
}

auth:apikey {
  key: X-API-Key
  value: {{process.env.OPENAI_API_KEY}}
  placement: header
}
```

---

## الاستخدام في Scripts

```javascript
script:pre-request {
  // الطريقة 1: process.env مباشرة
  const apiKey = process.env.OPENAI_API_KEY;

  // الطريقة 2: bru.getProcessEnv()
  const secret = bru.getProcessEnv("JWT_SECRET");

  req.setHeader("Authorization", `Bearer ${apiKey}`);
}
```

---

## .gitignore - الخطوة الأهم

```gitignore
# Secrets - NEVER commit these
.env
.env.local
.env.*.local
*.env

# But allow example files
!.env.example
```

---

## .env.example - Template للفريق

أنشئ `.env.example` ببيانات وهمية:

```env
# .env.example
# Copy this file to .env and fill in your values
# NEVER commit the actual .env file

# API Keys
OPENAI_API_KEY=your-openai-key-here
STRIPE_SECRET_KEY=sk_test_your-stripe-key

# Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=myapp_dev
DB_USER=postgres
DB_PASSWORD=your-db-password

# Auth
JWT_SECRET=generate-a-random-256-bit-secret
```

الفريق بيعمل:
```bash
cp .env.example .env
# ثم يملأ بقيمه الحقيقية
```

---

## ترتيب الأولوية مع البيئات

لو نفس المتغير موجود في `.env` وفي الـ environment file:

```
Environment File > .env
```

يعني لو في `environments/dev.bru`:
```
vars {
  DB_HOST: staging-db.example.com
}
```

وفي `.env`:
```
DB_HOST=localhost
```

Bruno هياخد `staging-db.example.com` من الـ environment file.

---

## أمان إضافي: .env في Shared Machines

لو بتشتغل على server أو machine مشتركة:
- استخدم environment variables على مستوى الـ OS بدل ملف `.env`
- أو استخدم secrets manager (الملفات الجاية)

---

← [Secret Variables](02-secret-variables.md) | [HashiCorp Vault](04-hashicorp-vault.md) →

</div>
