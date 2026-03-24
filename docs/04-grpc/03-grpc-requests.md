<div dir="rtl">

# إنشاء gRPC Requests

## خطوات إنشاء gRPC Request في Bruno

1. اضغط **+** لإنشاء request جديد
2. غيّر الـ type لـ **gRPC**
3. ادخل الـ server address (بدون `http://`) مثلاً: `localhost:50051`
4. حمّل الـ `.proto` file أو استخدم Server Reflection
5. اختار الـ **Service** ثم الـ **Method**
6. اكتب الـ request message كـ JSON
7. اضغط **Invoke**

---

## الـ gRPC URL

الـ gRPC مش بيستخدم `http://` أو `https://` - بيستخدم:
```
localhost:50051          ← بدون TLS
grpc.example.com:443     ← مع TLS
```

لو بيستخدم TLS، فعّل الـ **TLS** option في Bruno.

---

## كتابة الـ Request Message

الـ message بتكتبها كـ JSON في Bruno، وهو بيحولها لـ protobuf:

```json
{
  "id": "user-123"
}
```

مقابل الـ proto:
```protobuf
message GetUserRequest {
  string id = 1;
}
```

---

## مثال: Unary Call

**الـ proto:**
```protobuf
service UserService {
  rpc GetUser (GetUserRequest) returns (User);
}

message GetUserRequest {
  int32 id = 1;
}

message User {
  int32 id = 1;
  string name = 2;
  string email = 3;
}
```

**الـ request في Bruno:**
```json
{
  "id": 1
}
```

**الـ response:**
```json
{
  "id": 1,
  "name": "Ahmed Mohamed",
  "email": "ahmed@example.com"
}
```

---

## gRPC Metadata (Headers)

gRPC بيستخدم **metadata** بدل headers:

في Bruno، اضغط **Metadata** تاب وضيف:
```
authorization: Bearer my-token
x-request-id: req-12345
```

---

## Authentication

```
meta {
  name: Get User
  type: grpc
  seq: 1
}

url: grpc.example.com:443

body {
  {
    "id": 1
  }
}

headers {
  authorization: Bearer {{authToken}}
}
```

---

## في ملف `.bru`

```
meta {
  name: Get User by ID
  type: grpc
  seq: 1
}

url: localhost:50051

headers {
  authorization: Bearer {{authToken}}
}

body {
  {
    "id": 42
  }
}
```

---

## قراءة الـ Response

Bruno بيعرض الـ response كـ JSON:

```json
{
  "id": 42,
  "name": "Ahmed Mohamed",
  "email": "ahmed@example.com",
  "role": "ADMIN",
  "createdAt": "2024-01-15T10:30:00Z"
}
```

---

## gRPC Status Codes

مختلفة عن HTTP status codes:

| الكود | المعنى |
|-------|--------|
| `OK` (0) | نجح |
| `NOT_FOUND` (5) | مش موجود |
| `INVALID_ARGUMENT` (3) | بيانات غلط |
| `UNAUTHENTICATED` (16) | مش مسجل دخول |
| `PERMISSION_DENIED` (7) | مش عنده صلاحية |
| `INTERNAL` (13) | خطأ في الـ server |
| `UNAVAILABLE` (14) | الـ server مش متاح |

---

← [Proto Files](02-proto-files.md) | [gRPC Streaming](04-grpc-streaming.md) →

</div>
