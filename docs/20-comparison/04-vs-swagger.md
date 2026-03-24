<div dir="rtl">

# Bruno vs Swagger UI

## الفرق الأساسي

Swagger UI مش API client - هو documentation viewer. المقارنة دي بتوضح متى تستخدم كل واحد.

---

## إيه هو Swagger UI؟

Swagger UI بياخد OpenAPI specification ويحولها لـ interactive documentation. بتقدر ترسل requests من الـ UI، لكن ده مش الغرض الأساسي منه.

---

## مقارنة

| | Bruno | Swagger UI |
|--|-------|-----------|
| الغرض | API Testing & Development | API Documentation |
| الـ source | Collection files (.bru) | OpenAPI Spec (yaml/json) |
| Team collaboration | Git | Hosted documentation |
| CI/CD testing | ✅ `bru run` | ❌ |
| Pre/Post scripts | ✅ | ❌ |
| Environments | ✅ | محدود |
| Authentication UI | ✅ كاملة | أساسية |
| Self-hosted | ✅ | ✅ |
| تكلفة | مجاني | مجاني |

---

## الاستخدام المتكامل

الأفضل هو استخدام الاتنين مع بعض:

```
Bruno (للتطوير والـ testing)
    ↓
Export كـ OpenAPI Spec
    ↓
Swagger UI (للـ documentation والـ sharing مع العملاء)
```

```bash
# Bruno export
# Collection → Export → OpenAPI 3.0 → api-docs.yaml

# نشر الـ docs
docker run -p 8080:8080 \
  -e SWAGGER_JSON=/api.yaml \
  -v $(pwd)/api-docs.yaml:/api.yaml \
  swaggerapi/swagger-ui

# المطورين بيستخدمون Bruno
# العملاء والـ stakeholders بيشوفوا Swagger UI
```

---

## متى تستخدم كل واحد؟

**Bruno:**
- التطوير اليومي
- كتابة الـ tests
- الـ CI/CD pipeline
- Code review على الـ API changes

**Swagger UI:**
- Share الـ API مع العملاء
- Public documentation
- Onboarding للـ developers الجدد
- API portal

---

← [Bruno vs Apidog](03-vs-apidog.md) | [Bruno vs Insomnia](05-vs-insomnia.md) →

</div>
