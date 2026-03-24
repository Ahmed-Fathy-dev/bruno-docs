<div dir="rtl">

# Variable Precedence (ترتيب الأولوية)

## المشكلة

لو عندك نفس اسم المتغير في أكتر من مستوى، Bruno بياخد منين؟

---

## الترتيب (من الأعلى أولوية للأقل)

```
  ┌─────────────────────────────────┐
  │  1. Runtime Variables            │  ← الأعلى أولوية
  │     bru.setVar("x", "runtime")  │
  ├─────────────────────────────────┤
  │  2. Request Variables            │
  │     vars { x: request }         │
  ├─────────────────────────────────┤
  │  3. Folder Variables             │
  │     vars { x: folder }          │
  ├─────────────────────────────────┤
  │  4. Collection Variables         │
  │     vars { x: collection }      │
  ├─────────────────────────────────┤
  │  5. Environment Variables        │
  │     vars { x: environment }     │
  ├─────────────────────────────────┤
  │  6. Global Variables             │
  │     Bruno Preferences            │
  ├─────────────────────────────────┤
  │  7. Process Env (.env)           │  ← الأقل أولوية
  │     x=process_env               │
  └─────────────────────────────────┘
```

**القاعدة:** الأقرب للـ request هو الأعلى أولوية.

---

## مثال عملي

**سيناريو:** `baseUrl` معرّف في أكتر من مكان:

**`environments/development.bru`:**
```
vars {
  baseUrl: http://localhost:3000
}
```

**`collection.bru`:**
```
vars {
  baseUrl: https://default-api.com
}
```

**`get-users.bru`:**
```
vars {
  baseUrl: https://special-api.com
}
```

**الـ request هيستخدم إيه؟**
→ `https://special-api.com` (Request Variable أعلى أولوية من Collection و Environment)

---

## مثال: Token Management

**`environments/dev.bru`:**
```
vars {
  authToken: static-dev-token
}
```

**Post-login script:**
```javascript
bru.setVar("authToken", res.getBody().token);
```

بعد الـ login، الـ Runtime Variable بياخد أولوية على الـ Environment Variable. يعني كل الـ requests هتستخدم الـ token الجديد اللي رجع من الـ login.

لما تعمل reset للـ runtime (أو تقفل Bruno)، يرجع للـ static token من الـ environment.

---

## Use Case شائع: Testing Override

بتستخدم هذا النمط لما بتعمل tests:

**Base setup في `environments/test.bru`:**
```
vars {
  userId: 1
  pageSize: 10
}
```

**Test-specific override في request vars:**
```
vars {
  userId: 999
}
```

الـ request هيستخدم `userId: 999` وهيرث `pageSize: 10` من الـ environment.

---

## كيف تعرف المتغير جاي منين؟

في Bruno، اضغط على أي request واضغط على **Vars** تاب. هتشوف:
- كل المتغيرات المتاحة
- قيمة كل متغير
- من أي مستوى جاية

ده بيساعدك تـ debug لو متغير بياخد قيمة غير متوقعة.

---

## خلاصة الفصل

| الموقف | الحل |
|--------|------|
| URL بيتغير بين environments | Environment Variables |
| Secrets (passwords, keys) | `.env` file |
| Token بيتحدث بعد login | Runtime Variables |
| Settings مشتركة في الـ collection | Collection Variables |
| إعدادات مجموعة requests معينة | Folder Variables |
| Input مختلف في كل مرة | Prompt Variables `{{?...}}` |
| Test data عشوائي | Dynamic Variables `{{$random...}}` |

---

← [Variable Interpolation](08-variable-interpolation.md) | [الفصل 09 - Scripting](../09-scripting/README.md) →

</div>
