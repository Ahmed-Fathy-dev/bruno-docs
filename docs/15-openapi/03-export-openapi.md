<div dir="rtl">

# تصدير OpenAPI من Bruno

## التصدير

Bruno بيقدر يصدّر الـ collection كـ OpenAPI spec:

1. افتح الـ collection
2. اضغط على الـ menu (النقاط الثلاث)
3. اختار **Export**
4. اختار **OpenAPI v3**
5. اختار مكان الحفظ

---

## الـ Output

Bruno بيولّد ملف `openapi.json` أو `openapi.yaml` من الـ collection:

```yaml
openapi: "3.0.0"
info:
  title: My API Collection
  version: "1.0.0"

paths:
  /users:
    get:
      operationId: get-all-users
      summary: Get All Users
      parameters:
        - name: page
          in: query
          schema:
            type: string
        - name: limit
          in: query
          schema:
            type: string
      responses:
        "200":
          description: Success

  /users/{id}:
    get:
      operationId: get-single-user
      summary: Get Single User
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
```

---

## استخدامات التصدير

### 1. مشاركة Documentation
بعد التصدير، ارفع الـ spec على Swagger UI أو Redoc:

```bash
# تشغيل Swagger UI محلياً
docker run -p 8080:8080 \
  -e SWAGGER_JSON=/spec/openapi.yaml \
  -v $(pwd):/spec \
  swaggerapi/swagger-ui
```

### 2. Code Generation
```bash
# توليد client SDK
npx @openapitools/openapi-generator-cli generate \
  -i openapi.json \
  -g typescript-fetch \
  -o ./generated-client
```

### 3. Contract Testing
مشاركة الـ spec مع فريق الـ frontend عشان يبنوا على نفس الـ contract.

---

## حدود التصدير

Bruno بيصدّر المعلومات الموجودة في الـ `.bru` files. بعض الحاجات مش بتتصدّر تلقائياً:
- الـ response schemas التفصيلية (لو مش موثقة في الـ docs tag)
- الـ authentication schemes المعقدة
- الـ examples التفصيلية

**الأفضل:** لو بتشتغل API-first، اكتب الـ spec الأول ثم استورد في Bruno.

---

← [استيراد OpenAPI](02-import-openapi.md) | [إنشاء OpenAPI Spec](04-create-openapi.md) →

</div>
