<div dir="rtl">

# OAuth 2.0

## إيه هو OAuth 2.0؟

OAuth 2.0 هو **authorization framework** مش authentication protocol. الفرق مهم:
- **Authentication**: التحقق من هوية المستخدم (من أنت؟)
- **Authorization**: التحقق من صلاحيات المستخدم (إيه اللي تقدر تعمله؟)

**السيناريو الشائع:** لما تدخل موقع وتشوف "Login with Google" — ده OAuth 2.0.

موقع X بيطلب منك إذن يقدر يقرأ إيميلك من Google، من غير ما Google تقولك الـ password.

---

## المصطلحات الأساسية

| المصطلح | المعنى |
|---------|--------|
| **Resource Owner** | المستخدم (أنت) |
| **Client** | التطبيق اللي بيطلب الإذن |
| **Authorization Server** | الـ server اللي بيصدر الـ tokens (مثلاً Google) |
| **Resource Server** | الـ API اللي فيها البيانات |
| **Access Token** | الـ token المؤقت للوصول |
| **Refresh Token** | token لتجديد الـ Access Token |
| **Scope** | إيه اللي التطبيق عايز يوصله (email, profile, etc.) |

---

## الـ Flows (Grant Types)

### 1. Authorization Code Flow (الأشيع)

بيستخدمه: Web apps + Mobile apps

```
User → Click "Login with Google"
     → Redirect to Google's login page
     → User approves: "Allow app to read email"
     → Google redirects back with authorization code
     → App exchanges code for access_token + refresh_token
     → App uses access_token for API calls
```

**إزاي تعملها في Bruno:**

1. روح Auth تاب → اختار **OAuth 2.0**
2. اختار **Grant Type**: Authorization Code
3. ادخل:
   - **Authorization URL**: رابط صفحة الـ authorization
   - **Access Token URL**: endpoint لأخذ الـ token
   - **Client ID**: بتاخده من provider
   - **Client Secret**: سر بيتخزن بأمان
   - **Redirect URL**: عادةً `http://localhost`
   - **Scope**: الصلاحيات المطلوبة

4. اضغط **Get Access Token** → Bruno هيفتح browser للـ authorization
5. بعد الموافقة، Bruno هياخد الـ token تلقائياً

**في ملف `.bru`:**
```
auth: oauth2

auth:oauth2 {
  grant_type: authorization_code
  callback_url: http://localhost
  authorization_url: https://accounts.google.com/o/oauth2/auth
  access_token_url: https://oauth2.googleapis.com/token
  client_id: your-client-id
  client_secret: {{OAUTH_CLIENT_SECRET}}
  scope: email profile
  pkce: true
}
```

---

### 2. Client Credentials Flow

بيستخدمه: Server-to-server (مش فيه user)

```
App Server → Request token with client_id + client_secret
           → Authorization Server returns access_token
           → App Server uses access_token for API calls
```

**متى تستخدمه:**
- Background jobs
- Microservices communication
- Machine-to-machine APIs

**في ملف `.bru`:**
```
auth:oauth2 {
  grant_type: client_credentials
  access_token_url: https://auth.example.com/token
  client_id: {{CLIENT_ID}}
  client_secret: {{CLIENT_SECRET}}
  scope: read:data write:data
}
```

---

### 3. Password Credentials Flow

**⚠️ مش مستحسن.** الـ app بياخد username + password من المستخدم مباشرة وبيبعتهم للـ authorization server.

بيستخدمه: فقط لو الـ client والـ authorization server نفس الـ party (first-party apps).

```
auth:oauth2 {
  grant_type: password
  access_token_url: https://auth.example.com/token
  client_id: my-app
  username: {{USERNAME}}
  password: {{PASSWORD}}
  scope: read
}
```

---

## إدارة الـ Tokens في Bruno

### Refresh Token
لما الـ access token ينتهي، Bruno ممكن يجدده تلقائياً لو عنده refresh token:

في الـ Auth settings، فعّل **Auto Fetch Using Refresh Token**.

### Token Expiry
Bruno بيحتفظ بالـ token ويعرفك لما بينتهي. ممكن تحدده يعمل refresh تلقائياً.

---

## OAuth 2.0 على مستوى الـ Collection

الأحسن إنك تحط الـ OAuth config على مستوى الـ collection مش على كل request:

1. افتح الـ Collection settings (النقاط الثلاث بجانب اسم الـ collection)
2. روح **Auth** تاب
3. اضبط الـ OAuth 2.0 config
4. كل الـ requests هتاخد الـ token تلقائياً

---

## PKCE (Proof Key for Code Exchange)

للـ mobile apps والـ SPAs، لازم تستخدم **PKCE** مع Authorization Code flow عشان تأمن الـ code exchange.

في Bruno، فقط فعّل **PKCE** checkbox وهو بيعمل كل حاجة تلقائياً.

---

← [Digest Auth](05-digest-auth.md) | [AWS Auth](07-aws-auth.md) →

</div>
