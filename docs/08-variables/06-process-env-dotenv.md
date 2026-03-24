<div dir="rtl">

# Process Environment Variables و .env

## المشكلة

عندك secrets (API keys, passwords, tokens) محتاج تستخدمها في الـ requests. لو حطيتها في الـ `.bru` files، هتتحفظ في Git وكل الناس هتشوفها.

**الحل:** ملف `.env`

---

## إزاي يشتغل الـ .env

1. أنشئ ملف `.env` في نفس مجلد الـ collection
2. Bruno بيقراه تلقائياً
3. استخدم المتغيرات في الـ requests

---

## إنشاء ملف .env

```env
# API Credentials
API_KEY=sk-1234567890abcdef
API_SECRET=my-super-secret-value

# Database
DB_URL=postgresql://localhost:5432/mydb
DB_PASSWORD=dev-password-123

# Third-party Services
STRIPE_SECRET_KEY=sk_test_...
SENDGRID_API_KEY=SG.abc123...

# Environment-specific
APP_ENV=development
DEBUG_MODE=true
```

---

## الاستخدام في الـ Requests

```
auth:bearer {
  token: {{process.env.API_KEY}}
}
```

أو في الـ body:
```json
{
  "stripeKey": "{{process.env.STRIPE_SECRET_KEY}}"
}
```

أو في الـ headers:
```
X-API-Key: {{process.env.API_KEY}}
```

---

## أهم قاعدة: .gitignore

ملف `.env` **لازم** يكون في `.gitignore`:

```gitignore
# في .gitignore
.env
*.env
.env.local
.env.*.local
```

---

## .env.example للتوثيق

بدل ما تحفظ الـ `.env` في Git، احفظ `.env.example` بنفس المتغيرات بس بقيم وهمية:

```env
# .env.example - نسخة للتوثيق، بدون قيم حقيقية
API_KEY=your-api-key-here
API_SECRET=your-api-secret-here
DB_URL=postgresql://localhost:5432/yourdb
DB_PASSWORD=your-db-password
```

الناس اللي بتـ clone الـ repo بتعمل:
```bash
cp .env.example .env
# ثم بتعبوا بقيمهم الحقيقية
```

---

## الاستخدام في الـ Scripts

```javascript
// Pre-request script
const apiKey = process.env.API_KEY;
const secret = process.env.API_SECRET;

// Use them to build custom headers or signatures
bru.setVar("computedAuth", computeSignature(apiKey, secret));
```

---

## الفرق بين .env وEnvironment Variables

| | .env | Environment Variables |
|--|-----|----------------------|
| محفوظة في Git | ❌ | ✅ |
| للـ secrets | ✅ | ❌ |
| بتتغير بين environments | من غير Bruno | ✅ |
| الصيغة في Bruno | `{{process.env.KEY}}` | `{{KEY}}` |

**الـ best practice:** استخدم الاتنين معاً:
- Environment Variables للإعدادات العادية (URLs, API versions)
- `.env` للـ secrets والـ credentials

---

## مثال: Collection كاملة

**`environments/default.bru`:**
```
vars {
  baseUrl: https://api.example.com
  apiVersion: v1
}
```

**`.env`:**
```env
API_KEY=sk-1234567890
CLIENT_SECRET=super-secret
```

**Request:**
```
post {
  url: {{baseUrl}}/api/{{apiVersion}}/orders
  auth: apikey
}

auth:apikey {
  key: X-API-Key
  value: {{process.env.API_KEY}}
  placement: header
}
```

---

← [Runtime Variables](05-runtime-variables.md) | [Prompt Variables](07-prompt-variables.md) →

</div>
