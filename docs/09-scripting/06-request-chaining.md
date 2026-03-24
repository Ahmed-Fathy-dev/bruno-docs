<div dir="rtl">

# Request Chaining

## إيه هو Request Chaining؟

ربط الـ requests ببعض - نتيجة request بتكون input للـ request الجاي. المثال الكلاسيكي:

```
1. POST /login        → بيرجع token
2. POST /posts        → بيبعت بالـ token + بيرجع post ID
3. GET  /posts/{id}   → بيجيب الـ post بالـ ID المحفوظ
4. DELETE /posts/{id} → بيحذف نفس الـ post
```

---

## الطريقة الأساسية: setVar + getVar

### خطوة 1: احفظ البيانات بعد كل request

```javascript
// في login request - script:post-response
script:post-response {
  bru.setVar("authToken", res.getBody().token);
}
```

```javascript
// في create post request - script:post-response
script:post-response {
  bru.setVar("postId", res.getBody().id);
}
```

### خطوة 2: استخدم المتغيرات في الـ requests التالية

```
// في verify post request
get {
  url: {{baseUrl}}/posts/{{postId}}
  auth: bearer
}

auth:bearer {
  token: {{authToken}}
}
```

---

## مثال كامل: CRUD Workflow

### `01-create-post.bru`
```
meta {
  name: 01 - Create Post
  type: http
  seq: 1
}

post {
  url: {{baseUrl}}/posts
  body: json
  auth: bearer
}

auth:bearer {
  token: {{authToken}}
}

body:json {
  {
    "title": "My New Post",
    "body": "Post content here",
    "userId": 1
  }
}

script:post-response {
  if (res.getStatus() === 201) {
    const post = res.getBody();
    bru.setVar("createdPostId", post.id);
    console.log("Post created with ID:", post.id);
  }
}
```

---

### `02-verify-post.bru`
```
meta {
  name: 02 - Verify Post
  type: http
  seq: 2
}

get {
  url: {{baseUrl}}/posts/{{createdPostId}}
  body: none
  auth: none
}

script:post-response {
  const post = res.getBody();
  console.log("Verified post title:", post.title);
}
```

---

### `03-delete-post.bru`
```
meta {
  name: 03 - Delete Post
  type: http
  seq: 3
}

delete {
  url: {{baseUrl}}/posts/{{createdPostId}}
  body: none
  auth: bearer
}

auth:bearer {
  token: {{authToken}}
}

script:post-response {
  if (res.getStatus() === 200) {
    console.log("Post deleted successfully");
    bru.deleteVar("createdPostId");
  }
}
```

---

## `bru.setNextRequest()` - التحكم في الترتيب

بدل ما تعتمد على الـ `seq` فقط، ممكن تحدد الـ request التالي ديناميكياً:

```javascript
script:post-response {
  if (res.getStatus() === 404) {
    console.log("Resource not found, skipping to cleanup");
    bru.setNextRequest("Cleanup");  // اسم الـ request
  }
}
```

**لإيقاف الـ collection run:**
```javascript
bru.setNextRequest(null);
```

---

## Retry Logic

```javascript
script:post-response {
  const retries = bru.getVar("retryCount") || 0;

  if (res.getStatus() === 429 && retries < 3) {
    // Rate limited - retry after delay
    bru.setVar("retryCount", retries + 1);
    console.log(`Rate limited. Retry ${retries + 1}/3...`);
    bru.setNextRequest("My Request Name");
  } else {
    bru.deleteVar("retryCount");
  }
}
```

---

## تشغيل Request من Script

```javascript
script:pre-request {
  // لو مفيش token، خذه أول
  const token = bru.getVar("authToken");
  if (!token) {
    console.log("No token, getting one first...");
    await bru.runRequest("Login");
  }
}
```

---

← [Bruno Object](05-bru-object.md) | [المكتبات المدمجة](07-inbuilt-libraries.md) →

</div>
