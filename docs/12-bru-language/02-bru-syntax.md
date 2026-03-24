<div dir="rtl">

# صيغة Bru - الملف الكامل

## هيكل ملف `.bru` الكامل

```
meta {
  name: Create User
  type: http
  seq: 3
}

post {
  url: {{baseUrl}}/api/v2/users
  body: json
  auth: bearer
}

headers {
  X-Request-ID: {{$randomUUID}}
  X-Client-Version: 2.0.0
}

auth:bearer {
  token: {{authToken}}
}

body:json {
  {
    "name": "Ahmed Mohamed",
    "email": "ahmed@example.com",
    "role": "user"
  }
}

vars:pre-request {
  requestTime: {{$timestamp}}
}

assert {
  res.status: equals 201
  res.body.id: isDefined
  res.responseTime: lt 3000
}

script:pre-request {
  console.log("Creating user at:", new Date().toISOString());
}

script:post-response {
  if (res.getStatus() === 201) {
    bru.setVar("newUserId", res.getBody().id);
  }
}

tests {
  test("User created successfully", function() {
    expect(res.getStatus()).to.equal(201);
    expect(res.getBody()).to.have.property("id");
  });
}

docs {
  Creates a new user in the system.

  Required fields: name, email, role
  Returns the created user with an assigned ID.
}
```

---

## الـ Tags الأساسية

### `meta`
معلومات الـ request:
```
meta {
  name: Request Name       ← الاسم (بيظهر في Bruno)
  type: http               ← http | graphql | grpc | websocket
  seq: 1                   ← ترتيب في الـ collection runner
}
```

---

### HTTP Method Tags
```
get {
  url: https://api.example.com/users
  body: none
  auth: none
}

post {
  url: https://api.example.com/users
  body: json
  auth: bearer
}

put {
  url: https://api.example.com/users/{{id}}
  body: json
  auth: bearer
}

patch {
  url: https://api.example.com/users/{{id}}
  body: json
  auth: bearer
}

delete {
  url: https://api.example.com/users/{{id}}
  body: none
  auth: bearer
}
```

---

### `headers`
```
headers {
  Content-Type: application/json
  Accept: application/json
  X-API-Version: 2.0
  Authorization: Bearer {{token}}
}
```

---

### `auth` Tags

```
# Bearer Token
auth:bearer {
  token: {{accessToken}}
}

# Basic Auth
auth:basic {
  username: ahmed
  password: {{process.env.PASSWORD}}
}

# API Key
auth:apikey {
  key: X-API-Key
  value: {{process.env.API_KEY}}
  placement: header
}

# OAuth2
auth:oauth2 {
  grant_type: client_credentials
  access_token_url: https://auth.example.com/token
  client_id: {{CLIENT_ID}}
  client_secret: {{process.env.CLIENT_SECRET}}
}
```

---

### `body` Tags

```
# JSON
body:json {
  {
    "name": "Ahmed",
    "active": true
  }
}

# Form Data (URL-encoded)
body:form {
  username: ahmed
  password: {{process.env.PASSWORD}}
}

# Multipart Form
body:multipart {
  name: Ahmed
  avatar: @file(/path/to/image.jpg)
}

# Raw Text
body:text {
  Raw text content here
}

# XML
body:xml {
  <root>
    <name>Ahmed</name>
  </root>
}

# GraphQL
body:graphql {
  query {
    users { name }
  }
}
```

---

### `params` Tags

```
# Query Parameters
params:query {
  page: 1
  limit: 20
  status: active
}

# Path Parameters (في الـ URL مباشرة)
# مثلاً: /users/{{userId}} بدون tag خاص
```

---

### `vars` Tags

```
# Variables قبل الـ request
vars:pre-request {
  timestamp: {{$timestamp}}
  requestId: {{$randomUUID}}
}

# Variables بعد الـ response
vars:post-response {
  userId: res.body.id
  token: res.body.access_token
}
```

---

### `assert` و `tests`

```
assert {
  res.status: equals 200
  res.body.name: isString
}

tests {
  test("success", function() {
    expect(res.getStatus()).to.equal(200);
  });
}
```

---

### `docs`

```
docs {
  # Get All Users

  Returns a paginated list of users.

  ## Parameters
  - page: Page number (default: 1)
  - limit: Items per page (default: 20)

  ## Response
  Returns array of user objects.
}
```

---

← [نظرة عامة](01-bru-overview.md) | [Bru Tags بالتفصيل](03-bru-tags.md) →

</div>
