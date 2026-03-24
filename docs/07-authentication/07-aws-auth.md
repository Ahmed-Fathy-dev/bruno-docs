<div dir="rtl">

# AWS Signature Authentication

## إيه هي AWS Signature؟

لما بتتعامل مع AWS services مباشرة (S3, Lambda, API Gateway, وغيرهم)، AWS بتستخدم نظام authentication خاص بيها: **AWS Signature Version 4**.

الـ signature بيتعمل من:
- الـ request details (method, URL, headers, body)
- الـ timestamp
- الـ AWS credentials (Access Key + Secret Key)
- الـ region والـ service

الناتج header بيبدو كده:
```
Authorization: AWS4-HMAC-SHA256 Credential=AKIAIOSFODNN7EXAMPLE/20240315/us-east-1/s3/aws4_request, SignedHeaders=host;x-amz-date, Signature=...
```

Bruno بيعمل كل الحسابات دي تلقائياً.

---

## إزاي تعملها في Bruno

### في الـ UI

1. روح **Auth** تاب
2. اختار **AWS Sig v4**
3. ادخل:
   - **Access Key ID**: من AWS Console
   - **Secret Access Key**: سر، خزّنه في متغيرات
   - **AWS Region**: مثلاً `us-east-1`
   - **Service Name**: مثلاً `s3`, `execute-api`, `lambda`

### في ملف `.bru`

```
get {
  url: https://s3.us-east-1.amazonaws.com/my-bucket
  body: none
  auth: awsv4
}

auth:awsv4 {
  accessKeyId: {{AWS_ACCESS_KEY_ID}}
  secretAccessKey: {{AWS_SECRET_ACCESS_KEY}}
  sessionToken: {{AWS_SESSION_TOKEN}}
  service: s3
  region: us-east-1
  profileName:
}
```

> **ملاحظة:** الـ `sessionToken` مطلوب فقط لو بتستخدم temporary credentials (AWS STS).

---

## أماكن تلاقي الـ Credentials

### من AWS Console
1. روح **IAM** → **Users**
2. اختار الـ user
3. **Security Credentials** تاب
4. **Create Access Key**

### من Environment Variables
الـ best practice هو خزن الـ credentials في ملف `.env`:

```env
AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE
AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
AWS_REGION=us-east-1
```

وفي الـ `.bru` file:
```
auth:awsv4 {
  accessKeyId: {{AWS_ACCESS_KEY_ID}}
  secretAccessKey: {{AWS_SECRET_ACCESS_KEY}}
  service: s3
  region: {{AWS_REGION}}
}
```

---

## مثال: S3 Bucket Listing

```
meta {
  name: List S3 Bucket
  type: http
  seq: 1
}

get {
  url: https://{{bucket}}.s3.{{region}}.amazonaws.com/
  body: none
  auth: awsv4
}

auth:awsv4 {
  accessKeyId: {{AWS_ACCESS_KEY_ID}}
  secretAccessKey: {{AWS_SECRET_ACCESS_KEY}}
  service: s3
  region: {{region}}
}
```

---

## أهم النقاط

- **متحفظش الـ credentials في الـ .bru files** أبداً
- استخدم `.env` file وضيفه في `.gitignore`
- الـ Session Token مطلوب فقط مع assumed roles أو temporary credentials
- الـ Service Name لازم يكون صح حرفياً (`s3`, `execute-api`, `sts`, etc.)

---

← [OAuth 2.0](06-oauth2.md) | [Certificates](08-certificates.md) →

</div>
