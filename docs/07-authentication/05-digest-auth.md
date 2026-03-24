<div dir="rtl">

# Digest Auth

## إيه هو Digest Auth؟

نسخة أأمن من Basic Auth. بدل ما تبعت الـ password مباشرة (حتى مع التشفير بـ Base64)، بيحصل الآتي:

1. الـ client بيبعت request من غير credentials
2. الـ server بيرجع **challenge** (nonce - رقم عشوائي)
3. الـ client بيعمل **hash** من الـ username + password + nonce + تفاصيل تانية
4. الـ client بيبعت الـ hash بس (مش الـ password الأصلي)
5. الـ server بيعمل نفس الـ hash ويقارن

**المميزة:** حتى لو حد عمل intercept للـ request، مش هيقدر يعمل replay attack لأن كل request بيستخدم nonce مختلف.

---

## إزاي تعملها في Bruno

### في الـ UI

1. روح تاب **Auth**
2. اختار **Digest Auth**
3. ادخل Username و Password

### في ملف `.bru`

```
get {
  url: https://httpbin.org/digest-auth/auth/ahmed/password123
  body: none
  auth: digest
}

auth:digest {
  username: ahmed
  password: password123
}
```

---

## مثال عملي مع HTTPBin

HTTPBin عنده endpoint للـ Digest Auth:
```
GET /digest-auth/{qop}/{user}/{passwd}
```

حيث `qop` (Quality of Protection) ممكن تكون `auth` أو `auth-int`.

```
meta {
  name: Digest Auth Test
  type: http
  seq: 1
}

get {
  url: {{baseUrl}}/digest-auth/auth/ahmed/password123
  body: none
  auth: digest
}

auth:digest {
  username: ahmed
  password: password123
}
```

**Response ناجح:**
```json
{
  "authenticated": true,
  "user": "ahmed"
}
```

---

## متى تستخدم Digest Auth؟

**استخدمه لو:**
- الـ API القديم بيطلبه تحديداً
- بتشتغل مع systems enterprise قديمة

**مش مستحسن للـ new systems لأن:**
- OAuth 2.0 و JWT أحسن وأكثر انتشاراً
- الـ implementation معقدة أكتر
- HTTPS مع Basic Auth كفاية في معظم الحالات

---

## الفرق بين الأنواع الثلاثة

| | Basic Auth | Digest Auth | Bearer Token |
|--|-----------|------------|-------------|
| الـ Password على الشبكة | Base64 (قابل للفك) | Hash (مش قابل للفك) | مش موجود |
| Replay Attack | ممكن بدون HTTPS | صعب | مش ممكن |
| الانتشار | Common | نادر | الأشيع |
| مع HTTPS | آمن | آمن | آمن |

---

← [API Key](04-api-key.md) | [OAuth 2.0](06-oauth2.md) →

</div>
