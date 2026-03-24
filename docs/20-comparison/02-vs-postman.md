<div dir="rtl">

# Bruno vs Postman

## الفرق الجوهري

Postman اتحول من tool لـ platform كاملة مع cloud-sync إجباري. Bruno ثابت على الـ approach الـ local-first.

---

## مقارنة تفصيلية

### السعر

| | Bruno | Postman |
|--|-------|---------|
| للأفراد | مجاني | مجاني (محدود) |
| للفرق | مجاني (عبر Git) | $14/user/month |
| Enterprise | على حسب الاتفاق | $49/user/month |
| Self-hosted | ✅ (Git) | ❌ (cloud only) |

### التخزين

| | Bruno | Postman |
|--|-------|---------|
| مكان الـ data | جهازك | Postman cloud |
| offline | ✅ كامل | ❌ محدود |
| بدون account | ✅ | ❌ |
| الـ data privacy | 100% عندك | Postman servers |

### Git Integration

| | Bruno | Postman |
|--|-------|---------|
| .bru files في Git | ✅ طبيعي | ❌ مش مباشر |
| Code review على الـ requests | ✅ | ❌ |
| Branching للـ features | ✅ | ❌ |
| Version history | ✅ Git history | Postman history (cloud) |

### الـ Protocols

| | Bruno | Postman |
|--|-------|---------|
| REST/HTTP | ✅ | ✅ |
| GraphQL | ✅ | ✅ |
| gRPC | ✅ | ✅ |
| WebSocket | ✅ | ✅ |
| SOAP | ✅ | ✅ |

### Scripting

| | Bruno | Postman |
|--|-------|---------|
| Pre-request | ✅ | ✅ |
| Post-response | ✅ | ✅ |
| اللغة | JavaScript | JavaScript |
| الـ sandbox | Safe + Developer | Postman sandbox |
| External libraries | ✅ (Developer mode) | محدود |

---

## ترجمة pm→bru

كود Postman:
```javascript
// Postman
pm.environment.set("token", pm.response.json().token);
pm.test("Status is 200", () => {
  pm.expect(pm.response.code).to.equal(200);
});
```

مكافئه في Bruno:
```javascript
// Bruno
bru.setEnvVar("token", res.getBody().token);
test("Status is 200", () => {
  expect(res.getStatus()).to.equal(200);
});
```

---

## هجرة الـ Collections

```
Postman → Bruno:
1. Postman: Settings → Export → Collection v2.1
2. Bruno: Import → Postman Collection
3. Bruno بيحول تلقائياً
```

> الـ conversion مش 100% - خصوصاً الـ scripts المعقدة ممكن تحتاج review.

---

## خلاصة

**اختار Bruno لو:**
- Privacy أولوية
- بتستخدم Git وعايز free team collaboration
- Open source مهم ليك

**ابقى مع Postman لو:**
- فريقك معتاد عليه بالفعل
- محتاج الـ Postman-specific features (mock servers, monitoring)
- الـ cloud sync ضروري للشغل

---

← [نظرة عامة](01-overview.md) | [Bruno vs Apidog](03-vs-apidog.md) →

</div>
