<div dir="rtl">

# نظرة عامة على إدارة الأسرار

## المشكلة

لو حطيت الـ API key أو الـ password مباشرة في الـ collection:

```
auth:bearer {
  token: sk-1234567890abcdef
}
```

وعملت commit، الـ token اتحفظ في Git history للأبد. حتى لو بعدين حذفته، لسه موجود في الـ history.

**ده حصل مع شركات كبيرة وكلّفهم millions.**

---

## المخاطر

- **Git History**: الـ secrets بتفضل في الـ history حتى بعد الحذف
- **Shared Repos**: أي حد عنده access للـ repo يشوف الـ secrets
- **Public Repos**: لو الـ repo اتعمل public بالغلط، الـ secrets بتتسرب
- **Screenshots/Logs**: الـ values بتظهر في screenshots والـ logs

---

## 3 طرق لإدارة الأسرار في Bruno

### الطريقة 1: `.env` File (للـ local development)
```env
API_KEY=sk-1234567890
DB_PASSWORD=super-secret
```
- مش بيتحفظ في Git (في `.gitignore`)
- خاص بجهازك
- مناسب للـ individual developers

### الطريقة 2: Secret Variables (للـ teams)
- Bruno بيمسكها بـ `*****` في الـ UI
- مش بتتحفظ في الـ `.bru` files
- مش بتتحفظ في Git
- مناسب لـ shared collections

### الطريقة 3: External Secret Providers (للـ Enterprise)
- **HashiCorp Vault**
- **AWS Secrets Manager**
- **Azure Key Vault**
- مركزية، منظمة، قابلة للـ audit
- مناسب للـ enterprise environments

---

## القاعدة الذهبية

> **أي قيمة حساسة: مش تتحفظ في Git. أبداً.**

```
✅ baseUrl: https://api.example.com     ← ليست سرية، في Git
✅ apiVersion: v2                        ← ليست سرية، في Git
❌ apiKey: sk-1234567890                 ← سرية، مش في Git
❌ dbPassword: my-password               ← سرية، مش في Git
❌ jwtSecret: super-secret-key          ← سرية، مش في Git
```

---

← [الفهرس](README.md) | [Secret Variables](02-secret-variables.md) →

</div>
