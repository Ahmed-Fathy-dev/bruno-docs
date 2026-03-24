<div dir="rtl">

# CLI Options الكاملة

## جدول الـ Options

| Option | القيم | الوصف |
|--------|-------|-------|
| `--env` | اسم environment | البيئة المستخدمة |
| `--reporter` | `json`, `junit`, `html` | نوع التقرير |
| `--output` | path | ملف حفظ النتائج |
| `--bail` | - | وقف عند أول فشل |
| `--sandbox` | `safe`, `developer` | وضع الـ sandbox |
| `--insecure` | - | تجاهل SSL errors |
| `--cacert` | path | CA certificate |
| `--client-cert` | path | Client certificate |
| `--client-key` | path | Private key للـ certificate |
| `--env-var` | `KEY=VALUE` | متغير إضافي |
| `--path` | path | مسار الـ collection |
| `--delay` | milliseconds | تأخير بين الـ requests |

---

## `--delay` - التأخير بين الـ Requests

مفيد لو الـ API عنده rate limiting:

```bash
# انتظر ثانية بين كل request
bru run --env production --delay 1000

# انتظر نصف ثانية
bru run --env production --delay 500
```

---

## `--env-var` - Override متغيرات

بيضيف أو يعدّل متغيرات فوق الـ environment file:

```bash
# Override الـ base URL
bru run --env production --env-var "BASE_URL=https://canary.example.com"

# متغيرات متعددة
bru run --env ci \
  --env-var "API_KEY=$SECRET_API_KEY" \
  --env-var "USER_ID=test-user-123"
```

**مفيد في CI/CD** عشان تمرر الـ secrets من environment variables النظام من غير ما تحطهم في ملفات.

---

## `--path` - تحديد مسار الـ Collection

```bash
# لو مش داخل مجلد الـ collection
bru run --path /home/ahmed/projects/my-api/collection --env development
```

---

## `--client-cert` و `--client-key` - mTLS

```bash
bru run \
  --env production \
  --client-cert /certs/client.crt \
  --client-key /certs/client.key \
  --cacert /certs/ca.crt
```

---

## Proxy Settings

```bash
# HTTP Proxy
bru run --env production \
  --proxy-url http://proxy.company.com:8080

# Proxy with auth
bru run --env production \
  --proxy-url http://user:pass@proxy.company.com:8080

# No proxy for certain hosts
bru run --env production \
  --proxy-url http://proxy.company.com:8080 \
  --no-proxy-hosts "localhost,internal.example.com"
```

---

## Secrets Provider Options

```bash
# HashiCorp Vault
bru run --env production \
  --secret-provider hashicorp-vault \
  --vault-addr https://vault.company.com \
  --vault-token $VAULT_TOKEN

# AWS Secrets Manager
bru run --env production \
  --secret-provider aws-secrets-manager \
  --aws-region us-east-1

# Azure Key Vault
bru run --env production \
  --secret-provider azure-key-vault \
  --vault-url https://my-vault.vault.azure.net
```

---

← [أوامر CLI](02-cli-commands.md) | [Reporters](04-reporters.md) →

</div>
