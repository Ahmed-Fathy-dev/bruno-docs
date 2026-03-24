<div dir="rtl">

# Dev Tools في Bruno

## فتح الـ Developer Tools

Bruno مبني على Electron، يعني عنده Chromium DevTools كاملة.

```
Mac:    Cmd + Option + I
Win:    Ctrl + Shift + I
Linux:  Ctrl + Shift + I
```

أو من القائمة: **Help → Toggle Developer Tools**

---

## الـ Network Tab

أهم tab للـ debugging.

### مشاهدة الـ Requests

لما بتبعت request من Bruno:
1. افتح DevTools → Network
2. ابعت الـ request
3. اضغط على الـ request في الـ network list
4. شوف:
   - **Headers**: الـ request headers الفعلية اللي اتبعتت
   - **Payload**: الـ body الفعلي
   - **Response**: الـ raw response
   - **Preview**: الـ JSON formatted

### فايدته إيه؟

ممكن Bruno يعرض response بشكل معين في الـ UI، لكن الـ Network tab بيعرض الـ raw data:
- لو في encoding غريب
- لو الـ headers مش ظاهرة صح
- لو في redirect مش واضح

---

## الـ Console Tab

للـ debugging في الـ scripts.

### استخدام console.log في الـ Scripts

```javascript
// pre-request script
const token = bru.getEnvVar("authToken");
console.log("Token:", token);        // ← هيظهر في Console
console.log("Headers:", req.getHeaders());

// لو عايز تشوف الـ response
console.log("Status:", res.getStatus());
console.log("Body:", res.getBody());
```

كل الـ `console.log()` في الـ pre/post scripts بتظهر في الـ DevTools Console.

---

## الـ Application Tab

للـ Bruno app state:
- **Local Storage**: الـ settings والـ preferences
- **Session Storage**: الـ temporary data
- **Cookies**: لو في cookies

مفيد لو عايز تشوف إيه البيانات اللي Bruno بيخزنها.

---

## تقنية مفيدة: Breakpoints في Scripts

```javascript
// pre-request script
debugger; // ← بيوقف التنفيذ هنا

const token = bru.getEnvVar("authToken");
req.setHeader("Authorization", `Bearer ${token}`);
```

مع DevTools مفتوح وتشغيل الـ request، التنفيذ هيوقف عند `debugger` وتقدر تعمل step-through للكود.

---

## مثال: تشخيص مشكلة في الـ Auth

**المشكلة:** الـ request بيرجع 401 مع إن الـ token موجود.

**الخطوات:**

```javascript
// pre-request script - add debugging
const token = bru.getEnvVar("authToken");
console.log("=== AUTH DEBUG ===");
console.log("Token exists:", !!token);
console.log("Token length:", token?.length);
console.log("Token starts with:", token?.substring(0, 20));
console.log("Current headers:", req.getHeaders());
```

افتح DevTools Console → ابعت الـ request → شوف الـ output.

---

← [الفصل 17 - التوثيق](../17-documentation/04-auto-generate-docs.md) | [Timeline](02-timeline.md) →

</div>
