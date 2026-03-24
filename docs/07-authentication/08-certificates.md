<div dir="rtl">

# Client Certificates و mTLS

## إيه هو mTLS؟

في الـ TLS العادي، الـ client بيتحقق من هوية الـ server (بيشوف شهادته). في **mTLS (Mutual TLS)**، الاتنين بيتحققوا من بعض:
- الـ server بيقدم شهادته للـ client
- الـ client بيقدم شهادته للـ server

**بيستخدم في:**
- Enterprise APIs بأمان عالي
- Microservices communication
- Financial systems
- Government APIs

---

## إزاي تضيف Client Certificate في Bruno

### من الـ Settings

1. افتح Bruno Settings (**Preferences**)
2. روح **Client Certificates**
3. اضغط **Add Certificate**
4. ادخل:
   - **Domain**: اسم الـ domain (مثلاً `api.example.com`)
   - **Certificate File** (`.crt` أو `.pem`)
   - **Private Key File** (`.key`)
   - **Passphrase**: لو الـ key محمي بكلمة سر

Bruno هيستخدم الشهادة دي تلقائياً لأي request بيروح لـ domain ده.

---

## أنواع الشهادات

### PFX / P12
ملف واحد بيحتوي على الـ certificate والـ private key.
```
Certificate File: my-cert.p12
Passphrase: (لو موجودة)
```

### PEM + KEY
ملفين منفصلين.
```
Certificate File: client.crt
Private Key: client.key
Passphrase: (لو الـ key encrypted)
```

---

## Custom CA Certificates

لو الـ server بيستخدم شهادة موقّعة من CA غير معروف (self-signed أو enterprise CA)، Bruno هيرفضها.

**الحل:** أضف الـ CA certificate في Bruno Settings → **CA Certificates**.

---

## إيقاف التحقق من الشهادات (للـ Development فقط)

أحياناً في الـ development environment، الـ certificate مش صالح أو self-signed.

**⚠️ للـ development فقط، مش للـ production أبداً:**

في Bruno Settings → **Proxy** → فعّل **Disable SSL Verification**.

أو على مستوى الـ collection في `collection.bru`:
```
settings {
  disableSslVerification: true
}
```

---

## في ملف `.bru`

Client certificates مش بتتكتب في الـ `.bru` file، بتتعمل في الـ Settings. ده عشان:
1. الشهادات حساسة ومش المفروض تتحفظ في Git
2. هي بتتطبق على مستوى الـ domain مش الـ request

---

## خلاصة الفصل

| النوع | الاستخدام | الأمان |
|-------|---------|--------|
| Basic Auth | Internal tools | مع HTTPS ✅ |
| Bearer Token | Modern REST APIs | عالي ✅ |
| API Key | Third-party APIs | متوسط (حسب الحفظ) |
| Digest Auth | Legacy systems | متوسط |
| OAuth 2.0 | Social login, delegated access | عالي جداً ✅ |
| AWS Signature | AWS services | عالي جداً ✅ |
| mTLS | Enterprise / High-security | الأعلى ✅✅ |

---

← [AWS Auth](07-aws-auth.md) | [الفصل 08 - المتغيرات](../08-variables/README.md) →

</div>
