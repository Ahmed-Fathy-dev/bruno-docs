<div dir="rtl">

# نظرة عامة على Testing

## ليه Testing مهم في APIs؟

لو بتشتغل على API وعندك 50 request، وبعدين الـ backend team غيّر حاجة في الـ response structure، إزاي تعرف الـ requests اللي اتأثرت؟

بدون tests: بتشغل كل request يدوياً وتشوف بعينك
مع tests: بتشغل collection run واحد وBruno بيقولك مين عمل fail ومين عمل pass

---

## طريقتين للاختبار في Bruno

### 1. Declarative Assertions (بدون كود) 🟢

من الـ **Assert** tab في كل request. بتختار:
- الـ value اللي عايز تختبرها
- الـ operator
- الـ expected value

```
res.status    equals        200
res.body.id   isDefined
res.body.name isString
res.time      lt            3000
```

**متى تستخدمها:**
- الحالات البسيطة (status code, field existence)
- لو مش عايز تكتب كود
- Quick sanity checks

---

### 2. Test Scripts (JavaScript + Chai) 🟠

في الـ **Script** tab، في الـ post-response script:

```javascript
test("Status is 200", function() {
  expect(res.getStatus()).to.equal(200);
});

test("Response has users array", function() {
  const body = res.getBody();
  expect(body.data).to.be.an("array");
  expect(body.data).to.have.length.greaterThan(0);
});
```

**متى تستخدمها:**
- Assertions معقدة (شرط بيعتمد على حاجة تانية)
- التحقق من structure متداخلة
- Business logic tests
- عايز error message واضحة

---

## إزاي Bruno بيعرض نتائج الـ Tests

بعد تشغيل الـ request، Bruno بيعرض:

```
✅ Status is 200                (1ms)
✅ Response has users array     (2ms)
❌ User has email field          Expected property 'email' to exist
✅ Response time < 3 seconds   (342ms)
```

في الـ **Test Results** panel في أسفل الشاشة.

---

## الفرق بين Assertion و Test

| | Assertion | Test |
|--|-----------|------|
| الصيغة | لا كود | JavaScript |
| التعقيد | بسيط | معقد |
| Error messages | تلقائية | قابلة للتخصيص |
| Conditional logic | ❌ | ✅ |
| الاستخدام مع CI/CD | ✅ | ✅ |

ممكن تستخدم الاتنين في نفس الـ request.

---

← [الفهرس](README.md) | [Assertions](02-assertions.md) →

</div>
