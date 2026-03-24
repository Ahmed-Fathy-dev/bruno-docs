<div dir="rtl">

# الـ Cookies

> 🟡 متوسط

---

## إيه هي الـ Cookies؟

الـ Cookies بيانات صغيرة السيرفر بيحفظها على جهازك وبتتبعت تلقائي مع كل request. بتستخدم عشان:
- حفظ session login
- تتبع preferences
- تخزين بيانات مؤقتة

---

## Bruno والـ Cookies

Bruno بيتعامل مع الـ cookies تلقائي:
- لما السيرفر يبعت `Set-Cookie` header → Bruno بيحفظ الـ cookie
- في الـ requests الجاية → Bruno بيبعت الـ cookies تلقائي

---

## Cookie Jar API

في الـ scripts تقدر تتحكم في الـ cookies برمجياً:

<div dir="ltr">

```javascript
// set cookie
bru.setCookie('session_id', 'abc123', 'httpbin.org');

// get cookie
const sessionId = bru.getCookie('session_id', 'httpbin.org');

// delete cookie
bru.deleteCookie('session_id', 'httpbin.org');
```

</div>

---

## مثال عملي: HTTPBin Cookies

### حفظ cookie:

<div dir="ltr">

```
GET https://httpbin.org/cookies/set/username/ahmed
```

</div>

### قراءة الـ cookies المحفوظة:

<div dir="ltr">

```
GET https://httpbin.org/cookies
```

</div>

الـ response:

<div dir="ltr">

```json
{
  "cookies": {
    "username": "ahmed"
  }
}
```

</div>

---

← [التعامل مع الـ Response](./07-response-handling.md) | [سجل الطلبات](./09-request-history.md) →

</div>
