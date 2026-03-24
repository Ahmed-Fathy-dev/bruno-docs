<div dir="rtl">

# Collection Runner و Testing

## إيه هو Collection Runner؟

بدل ما تشغّل الـ requests واحدة واحدة يدوياً، Collection Runner بيشغّل كل الـ collection (أو جزء منها) تلقائياً بالترتيب.

---

## تشغيل Collection Runner

1. اضغط على الـ collection في القايمة الجانبية
2. اضغط **Run** (أيقونة الـ play)
3. اختار الـ requests اللي عايز تشغّلها
4. اضبط الـ settings
5. اضغط **Run Collection**

---

## الـ Runner Settings

| الإعداد | الوصف |
|---------|-------|
| **Delay** | وقت الانتظار بين كل request (بالـ ms) |
| **Iterations** | كام مرة تشغّل الـ collection |
| **Environment** | الـ environment المستخدم |
| **Data File** | ملف CSV أو JSON للـ data-driven |

---

## قراءة نتائج الـ Runner

بعد الانتهاء، Bruno بيعرض:

```
Collection Run Summary
───────────────────────
✅ Passed:  12
❌ Failed:   2
⏭ Skipped:  1
Total:      15 requests

─ Details ──────────────────────────
✅ GET /posts          200  342ms  3 tests passed
✅ POST /posts         201  156ms  2 tests passed
❌ PUT /posts/999      404  89ms   1 test failed
   └ Expected: 200, Got: 404
✅ DELETE /posts/1     200  71ms   1 test passed
```

---

## Skip Request حسب شروط

لو عايز تتخطى request معين حسب نتيجة request قبله:

```javascript
// في get-user.bru - script:pre-request
script:pre-request {
  const userId = bru.getVar("testUserId");
  if (!userId) {
    console.log("No user ID, skipping this request");
    bru.setNextRequest(null); // skip والخطوة اللي بعدها
  }
}
```

---

## إيقاف الـ Run عند فشل Test

```javascript
script:post-response {
  const { expect } = require("chai");

  test("Auth token received", function() {
    expect(res.getStatus()).to.equal(200);
    expect(res.getBody()).to.have.property("token");
  });

  // لو الـ login فشل، وقّف كل حاجة
  if (res.getStatus() !== 200) {
    console.error("Login failed! Stopping collection run.");
    bru.setNextRequest(null);
  } else {
    bru.setVar("authToken", res.getBody().token);
  }
}
```

---

## تشغيل Collection Runner من الـ CLI

بدل الـ UI، ممكن تشغّل الـ tests من command line (مفيد للـ CI/CD):

```bash
bru run --env default --reporter json
```

الـ reporters المتاحة:
- `json` - JSON report
- `junit` - JUnit XML (للـ CI systems)
- `html` - HTML report

بنشوف ده بالتفصيل في [فصل CLI](../13-cli/README.md).

---

## GitHub Actions مثال

```yaml
name: API Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Install Bruno CLI
        run: npm install -g @usebruno/cli

      - name: Run API Tests
        run: bru run --env ci --reporter junit
        working-directory: ./api-tests

      - name: Publish Test Results
        uses: dorny/test-reporter@v1
        if: always()
        with:
          name: Bruno API Tests
          path: results.xml
          reporter: java-junit
```

---

## خلاصة الفصل

| الحالة | الاختيار |
|--------|---------|
| فحص بسيط (status, field) | Declarative Assertions |
| Logic معقدة | Test Scripts (Chai) |
| نفس الاختبار ببيانات مختلفة | Data-Driven Testing |
| تشغيل كل الـ collection | Collection Runner |
| CI/CD integration | Bruno CLI + Reporter |

---

← [Data-Driven Testing](04-data-driven-testing.md) | [الفصل 11 - Secrets Management](../11-secrets-management/README.md) →

</div>
