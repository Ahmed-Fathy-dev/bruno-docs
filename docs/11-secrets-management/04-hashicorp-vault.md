<div dir="rtl">

# HashiCorp Vault

## إيه هو HashiCorp Vault؟

Vault هو secrets management tool مفتوح المصدر من HashiCorp. بيخليك تخزن وتتحكم في الـ secrets بشكل مركزي:
- كل الـ secrets في مكان واحد
- Access control - مين يقدر يشوف إيه
- Audit log - مين وصل لإيه ومتى
- Dynamic secrets - بتتولد وبتنتهي تلقائياً

---

## Bruno + Vault

Bruno بيدعم جلب الـ secrets من Vault مباشرة في الـ CLI:

```bash
bru run --env production \
  --secret-provider hashicorp-vault \
  --vault-addr https://vault.company.com \
  --vault-token $VAULT_TOKEN
```

---

## إعداد Vault Provider في Bruno

### في الـ Collection

أنشئ ملف `bruno.json` في مجلد الـ collection:

```json
{
  "version": "1",
  "name": "My API Collection",
  "secretsProvider": {
    "type": "hashicorp-vault",
    "config": {
      "url": "https://vault.company.com",
      "namespace": "my-team",
      "path": "secret/api-keys"
    }
  }
}
```

---

## جلب الـ Secrets في الـ Script

```javascript
script:pre-request {
  // Bruno بيجيب الـ secret من Vault تلقائياً
  const apiKey = bru.getSecretVar("api_key");
  const dbPassword = bru.getSecretVar("db_password");

  req.setHeader("X-API-Key", apiKey);
}
```

Bruno بيعمل الـ Vault API call في الـ background وبيرجع القيمة.

---

## Vault Authentication Methods

Vault بيدعم أنواع مختلفة من الـ authentication:

### Token Auth (الأبسط)
```bash
bru run --vault-token $VAULT_TOKEN
```

### AppRole Auth (للـ CI/CD)
```bash
bru run \
  --vault-role-id $VAULT_ROLE_ID \
  --vault-secret-id $VAULT_SECRET_ID
```

### AWS IAM Auth
```bash
bru run --vault-auth-method aws
```

---

## Vault في CI/CD

```yaml
# GitHub Actions
- name: Run API Tests with Vault
  env:
    VAULT_ADDR: https://vault.company.com
    VAULT_TOKEN: ${{ secrets.VAULT_TOKEN }}
  run: |
    bru run \
      --env ci \
      --secret-provider hashicorp-vault \
      --reporter junit \
      --output results.xml
```

---

## Dynamic Secrets

من أقوى ميزات Vault - بيولّد credentials مؤقتة:

```javascript
script:pre-request {
  // Bruno بيطلب database credentials جديدة من Vault
  // بتنتهي صلاحيتها بعد ساعة تلقائياً
  const dbCreds = bru.getSecretVar("database/creds/my-role");
  bru.setVar("dbUser", dbCreds.username);
  bru.setVar("dbPass", dbCreds.password);
}
```

ده بيقلل مخاطر التسريب - حتى لو الـ credentials اتسرّبت، بتنتهي قريباً.

---

← [.env File](03-dotenv-file.md) | [AWS Secrets Manager](05-aws-secrets-manager.md) →

</div>
