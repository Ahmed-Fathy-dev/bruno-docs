<div dir="rtl">

# API-First Development مع Bruno

## إيه هو API-First؟

بدل ما تكتب الكود الأول ثم تعمل documentation، بتكتب الـ spec الأول ثم تبني عليه.

```
API-First Flow:
1. كتابة OpenAPI Spec
2. مراجعة مع الفريق (Frontend + Backend + QA)
3. الاتفاق على الـ contract
4. Import في Bruno → Collection جاهزة للاختبار
5. Code Generation → Client SDKs
6. Backend يبني الـ implementation
7. Bruno Tests تتحقق من الـ implementation
```

---

## أدوات كتابة OpenAPI Spec

### Swagger Editor (مجاني أونلاين)
```
https://editor.swagger.io
```
بيعرضلك الـ Swagger UI في real-time وأنت بتكتب.

### Stoplight Studio (أفضل UI)
مجاني للـ personal use. بيدعم visual editor.

### VS Code Extension
```
ext install Arjun.swagger-viewer
ext install 42Crunch.vscode-openapi
```

---

## مثال: كتابة Spec بسيطة

```yaml
# blog-api.yaml
openapi: "3.0.3"
info:
  title: Blog API
  version: "1.0.0"
  description: Simple blog API for Bruno documentation examples

servers:
  - url: https://api.myblog.com/v1
    description: Production
  - url: http://localhost:3000/v1
    description: Development

paths:
  /posts:
    get:
      tags: [Posts]
      summary: Get all posts
      operationId: listPosts
      parameters:
        - name: page
          in: query
          schema: { type: integer, default: 1 }
        - name: status
          in: query
          schema:
            type: string
            enum: [published, draft, archived]
      responses:
        "200":
          description: List of posts
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      $ref: "#/components/schemas/Post"
                  meta:
                    $ref: "#/components/schemas/Pagination"

    post:
      tags: [Posts]
      summary: Create a post
      operationId: createPost
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/CreatePostRequest"
      responses:
        "201":
          description: Post created
        "401":
          description: Unauthorized

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer

  schemas:
    Post:
      type: object
      properties:
        id: { type: integer }
        title: { type: string }
        body: { type: string }
        status: { type: string, enum: [published, draft] }
        createdAt: { type: string, format: date-time }

    CreatePostRequest:
      type: object
      required: [title, body]
      properties:
        title: { type: string, minLength: 1, maxLength: 200 }
        body: { type: string }
        status: { type: string, enum: [published, draft], default: draft }

    Pagination:
      type: object
      properties:
        total: { type: integer }
        currentPage: { type: integer }
        lastPage: { type: integer }
```

---

## Spec → Bruno Collection

بعد كتابة الـ spec:
1. احفظه كـ `blog-api.yaml`
2. في Bruno: Import → OpenAPI → اختار الملف
3. Bruno بيولّد collection كاملة جاهزة

---

## OpenAPI Sync

لو الـ spec اتغير (endpoint جديد أو parameters اتغيرت):

1. عدّل الـ spec
2. في Bruno، اعمل import تاني
3. Bruno بيضيف الـ endpoints الجديدة ويحدّث الموجودة

---

← [تصدير OpenAPI](03-export-openapi.md) | [الفصل 16 - الهجرة](../16-migration/README.md) →

</div>
