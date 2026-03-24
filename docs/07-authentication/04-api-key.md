<div dir="rtl">

# API Key

## إيه هو API Key؟

مفتاح ثابت (string) بيعرّف الـ application أو الـ user اللي بيعمل الـ request. مختلف عن Bearer Token لأنه:
- مش بينتهي تلقائياً (إلا لو أنت إلغيته)
- مش بيمثل user session
- بيمثل الـ application نفسها

---

## طرق إرسال الـ API Key

### 1. في الـ Header (الأكثر شيوعاً)
```
X-API-Key: sk-1234567890abcdef
```
أو
```
Authorization: ApiKey sk-1234567890abcdef
```

### 2. في الـ Query Parameter
```
GET /weather?api_key=sk-1234567890abcdef&city=Cairo
```

---

## إزاي تعملها في Bruno

### في الـ UI

1. روح تاب **Auth**
2. اختار **API Key**
3. حدد:
   - **Key**: اسم الـ header أو parameter (مثلاً `X-API-Key`)
   - **Value**: قيمة الـ key
   - **Add To**: Header أو Query Param

### في ملف `.bru`

**API Key في الـ Header:**
```
get {
  url: https://api.example.com/data
  body: none
  auth: apikey
}

auth:apikey {
  key: X-API-Key
  value: sk-1234567890abcdef
  placement: header
}
```

**API Key في الـ Query:**
```
auth:apikey {
  key: api_key
  value: sk-1234567890abcdef
  placement: queryparams
}
```

---

## مثال عملي مع Open-Meteo

Open-Meteo مجانية ومش محتاجة API key للـ free plan، بس بتستخدم query parameters. ده مثال كويس لفهم الفكرة:

```
meta {
  name: Weather Forecast
  type: http
  seq: 1
}

get {
  url: https://api.open-meteo.com/v1/forecast
  body: none
  auth: none
}

params:query {
  latitude: 30.0626
  longitude: 31.2497
  current_weather: true
}
```

لو كان محتاج API key، كنت هتضيف:
```
params:query {
  latitude: 30.0626
  longitude: 31.2497
  current_weather: true
  apikey: {{myApiKey}}
}
```

---

## أمان الـ API Keys

> **⚠️ مهم جداً:** API keys أسرار. متحطهاش في:
> - ملفات `.bru` مباشرة
> - Git repository
> - Shared collections

**الطريقة الصح:**

```
auth:apikey {
  key: X-API-Key
  value: {{API_KEY}}
  placement: header
}
```

واحفظ الـ key في ملف `.env` أو في الـ environment variables.

بنشوف ده بالتفصيل في [فصل إدارة الأسرار](../11-secrets-management/README.md).

---

## أمثلة APIs بتستخدم API Key

| الـ API | اسم الـ Header |
|---------|---------------|
| OpenWeather | `X-RapidAPI-Key` |
| RapidAPI | `X-RapidAPI-Key` |
| NewsAPI | `X-Api-Key` |
| Stripe | `Authorization: Bearer sk_...` |
| Twilio | Query param |

---

← [Bearer Token](03-bearer-token.md) | [Digest Auth](05-digest-auth.md) →

</div>
