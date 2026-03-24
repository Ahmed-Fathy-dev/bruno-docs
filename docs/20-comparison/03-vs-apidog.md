<div dir="rtl">

# Bruno vs Apidog

## Apidog إيه؟

Apidog أداة صينية الأصل بتجمع API design + testing + documentation + mocking في مكان واحد. بقت شائعة جداً كبديل Postman.

---

## مقارنة

### الـ All-in-One مقابل Single Purpose

| | Bruno | Apidog |
|--|-------|--------|
| API Design (OAS Editor) | ❌ | ✅ |
| API Testing | ✅ | ✅ |
| API Documentation | محدود (inline) | ✅ كاملة |
| Mock Server | ❌ | ✅ |
| API Debugging | ✅ | ✅ |

### التكلفة

| | Bruno | Apidog |
|--|-------|--------|
| للأفراد | مجاني | مجاني |
| للفرق | مجاني (Git) | $9/user/month |
| Self-hosted | ✅ | Enterprise only |

### التخزين والـ Privacy

| | Bruno | Apidog |
|--|-------|--------|
| الـ data | Local | Apidog cloud |
| Self-hosted option | Git | Enterprise |
| Offline كامل | ✅ | محدود |

### Git Integration

| | Bruno | Apidog |
|--|-------|--------|
| Plain text format | ✅ .bru files | ❌ proprietary |
| Git native | ✅ | ❌ |
| Code review | ✅ | ❌ |

---

## متى تختار كل واحد؟

**اختار Bruno لو:**
- عايز Git-native workflow
- Privacy مهمة
- Testing بس (مش محتاج design أو mocking)
- مجاني للفريق

**اختار Apidog لو:**
- محتاج design + test + mock + docs في مكان واحد
- فريقك مش بيستخدم Git workflow
- الـ all-in-one UI أهم من الـ openness

---

## الـ Workflow المختلف

```
Bruno Workflow:
OpenAPI Spec → Bruno Import → Test → Git → CI/CD

Apidog Workflow:
Design in Apidog → Generate Docs → Generate Mocks → Test
```

كل واحد بيخدم use case مختلف. مش "أحسن" أو "أسوأ" - مختلف.

---

← [Bruno vs Postman](02-vs-postman.md) | [Bruno vs Swagger](04-vs-swagger.md) →

</div>
