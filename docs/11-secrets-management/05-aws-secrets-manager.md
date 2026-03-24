<div dir="rtl">

# AWS Secrets Manager

## إيه هو AWS Secrets Manager؟

خدمة AWS لإدارة الـ secrets. بتخلي تخزن وتدير وتدور الـ secrets (API keys, passwords, tokens) بشكل آمن.

---

## Bruno + AWS Secrets Manager

### الإعداد

```json
// bruno.json
{
  "secretsProvider": {
    "type": "aws-secrets-manager",
    "config": {
      "region": "us-east-1"
    }
  }
}
```

### من الـ CLI

```bash
# Bruno بيستخدم الـ AWS credentials من بيئتك تلقائياً
bru run \
  --env production \
  --secret-provider aws-secrets-manager \
  --aws-region us-east-1
```

---

## AWS Credentials

Bruno بيستخدم الـ AWS credentials بالترتيب ده:

1. **Environment variables**: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`
2. **~/.aws/credentials** file
3. **IAM Role** (لو شغّال على EC2 أو Lambda)

---

## الاستخدام في الـ Scripts

```javascript
script:pre-request {
  // اسم الـ secret في AWS Secrets Manager
  const apiKey = bru.getSecretVar("myapp/production/api-key");
  const dbConfig = bru.getSecretVar("myapp/production/database");

  req.setHeader("X-API-Key", apiKey);
}
```

---

## هيكل الـ Secrets في AWS

الـ secret اسمه بيكون زي path:
```
myapp/development/api-keys
myapp/production/api-keys
myapp/staging/database
```

والقيمة ممكن تكون string عادي أو JSON:
```json
{
  "host": "db.example.com",
  "port": 5432,
  "username": "app_user",
  "password": "super-secret"
}
```

---

## في CI/CD مع OIDC

```yaml
# GitHub Actions مع OIDC (بدون static credentials)
- name: Configure AWS credentials
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: arn:aws:iam::123456789:role/GitHubActionsRole
    aws-region: us-east-1

- name: Run API Tests
  run: bru run --env ci --secret-provider aws-secrets-manager
```

---

# Azure Key Vault

## الإعداد

```json
// bruno.json
{
  "secretsProvider": {
    "type": "azure-key-vault",
    "config": {
      "vaultUrl": "https://my-vault.vault.azure.net"
    }
  }
}
```

### من الـ CLI

```bash
# Bruno بيستخدم Azure CLI credentials
az login

bru run \
  --env production \
  --secret-provider azure-key-vault \
  --vault-url https://my-vault.vault.azure.net
```

---

## الاستخدام

```javascript
script:pre-request {
  const apiKey = bru.getSecretVar("my-api-key");
  req.setHeader("X-API-Key", apiKey);
}
```

---

## متى تستخدم كل طريقة؟

| الحالة | الاختيار |
|--------|---------|
| Individual developer | `.env` file |
| Small team | Secret Variables في Bruno |
| Enterprise + AWS | AWS Secrets Manager |
| Enterprise + Azure | Azure Key Vault |
| Multi-cloud / On-premise | HashiCorp Vault |
| CI/CD pipelines | Environment secrets + Provider |

---

← [HashiCorp Vault](04-hashicorp-vault.md) | [الفصل 12 - لغة Bru](../12-bru-language/README.md) →

</div>
