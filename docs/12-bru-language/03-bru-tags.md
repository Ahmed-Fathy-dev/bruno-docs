<div dir="rtl">

# Bru Tags بالتفصيل

## collection.bru

ملف خاص بيوصف الـ collection:

```
meta {
  name: My API Collection
  type: collection
  version: 1
}

auth {
  mode: bearer
}

auth:bearer {
  token: {{authToken}}
}

vars {
  apiVersion: v2
  pageSize: 20
  timeout: 5000
}

vars:secret [
  apiKey,
  dbPassword
]

script:pre-request {
  // Runs before every request in the collection
  bru.setVar("requestId", Math.random().toString(36).substr(2, 9));
}

script:post-response {
  // Runs after every response
  if (res.getStatus() >= 500) {
    console.error("Server error on:", req.getUrl());
  }
}
```

---

## `meta` - خيارات type

```
meta {
  name: My Request
  type: http        ← HTTP request عادي
  seq: 1
}

meta {
  name: My GraphQL
  type: graphql     ← GraphQL request
  seq: 2
}

meta {
  name: My gRPC
  type: grpc        ← gRPC request
  seq: 3
}

meta {
  name: My Socket
  type: websocket   ← WebSocket connection
  seq: 4
}
```

---

## HTTP Method + Options

```
get {
  url: https://api.example.com/users
  body: none           ← none | json | text | xml | form | multipart | graphql
  auth: none           ← none | basic | bearer | digest | oauth2 | apikey | awsv4
}
```

**قيم `body`:**
- `none` - مفيش body
- `json` - JSON content
- `text` - Plain text
- `xml` - XML
- `form` - URL-encoded form
- `multipart` - Multipart form (بيدعم file upload)
- `graphql` - GraphQL query

**قيم `auth`:**
- `none` - مفيش auth
- `basic` - Basic Auth
- `bearer` - Bearer Token
- `digest` - Digest Auth
- `oauth2` - OAuth 2.0
- `apikey` - API Key
- `awsv4` - AWS Signature v4

---

## `vars:pre-request` و `vars:post-response`

```
# قبل الـ request - بيتم الـ interpolation
vars:pre-request {
  computedField: {{$timestamp}}-{{$randomUUID}}
}

# بعد الـ response - بيقرأ من الـ response
vars:post-response {
  savedToken: res.body.access_token
  savedId: res.body.data.id
  savedPage: res.body.meta.current_page
}
```

**ملاحظة:** `vars:post-response` بيقرأ قيم من الـ response مباشرة بدون JavaScript.

---

## `params:query` و `params:path`

```
params:query {
  page: 1
  limit: {{pageSize}}
  filter[status]: active
  sort: -createdAt
}
```

---

## `body:multipart` مع Files

```
body:multipart {
  name: Ahmed Mohamed
  email: ahmed@example.com
  avatar: @file(/Users/ahmed/profile.jpg)
  document: @file(./docs/contract.pdf)
}
```

---

## Disabled Tags

ممكن تعطّل أي section مؤقتاً:

```
headers {
  X-Debug: true          ← مفعّل
  ~X-Deprecated: old     ← معطّل (بـ ~)
}

params:query {
  page: 1
  ~debug: true           ← معطّل
}
```

الـ `~` قبل اسم الـ key بتعطّله بدون ما تحذفه.

---

## `docs` - توثيق الـ Request

```
docs {
  # Create New User

  Creates a new user account in the system.

  ## Authentication
  Requires Bearer token with `users:write` scope.

  ## Request Body
  - `name` (required): Full name
  - `email` (required): Valid email address
  - `role` (optional): user | admin (default: user)

  ## Response Codes
  - 201: User created successfully
  - 400: Validation error
  - 409: Email already exists
  - 401: Unauthorized
}
```

Bruno بيعرض الـ docs في تاب **Docs** مع الـ Markdown rendering.

---

← [صيغة Bru](02-bru-syntax.md) | [Bru vs YAML](04-bru-vs-yaml.md) →

</div>
