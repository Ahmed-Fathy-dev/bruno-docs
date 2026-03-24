<div dir="rtl">

# نظرة عامة على gRPC

## إيه هو gRPC؟

**gRPC** (Google Remote Procedure Call) هو framework لاستدعاء functions على server تاني كأنك بتستدعيها محلياً. بيستخدم:
- **HTTP/2** للنقل (أسرع من HTTP/1.1)
- **Protocol Buffers** للـ serialization (أسرع وأصغر من JSON)

---

## ليه gRPC أسرع من REST؟

| | REST + JSON | gRPC + Protobuf |
|--|------------|----------------|
| الصيغة | Text (JSON) | Binary |
| الحجم | أكبر | أصغر بـ 3-10x |
| الـ parsing | أبطأ | أسرع |
| الـ protocol | HTTP/1.1 | HTTP/2 |
| Code generation | يدوي | تلقائي |
| الـ schema | اختياري (OpenAPI) | إلزامي (.proto) |

---

## Protocol Buffers (Protobuf)

الـ proto file هو الـ "عقد" بين الـ client والـ server. بيحدد:
- الـ services المتاحة
- الـ methods في كل service
- نوع الـ request والـ response

**مثال على `.proto` file:**

```protobuf
syntax = "proto3";

package user;

service UserService {
  rpc GetUser (GetUserRequest) returns (User);
  rpc ListUsers (ListUsersRequest) returns (ListUsersResponse);
  rpc CreateUser (CreateUserRequest) returns (User);
}

message GetUserRequest {
  int32 id = 1;
}

message User {
  int32 id = 1;
  string name = 2;
  string email = 3;
  bool active = 4;
}

message ListUsersRequest {
  int32 page = 1;
  int32 limit = 2;
}

message ListUsersResponse {
  repeated User users = 1;
  int32 total = 2;
}
```

---

## أنواع الـ gRPC Calls

### 1. Unary RPC
أبسط نوع - مثل REST: request واحد → response واحد.
```
Client ──→ Request ──→ Server
       ←── Response ←──
```

### 2. Server Streaming
Client بيبعت request واحد، Server بيرجع stream من responses.
```
Client ──→ Request ──→ Server
       ←── Response 1 ←──
       ←── Response 2 ←──
       ←── Response N ←──
```
**مثال:** تحميل ملف كبير في chunks.

### 3. Client Streaming
Client بيبعت stream من requests، Server بيرجع response واحد.
```
Client ──→ Request 1 ──→ Server
       ──→ Request 2 ──→
       ──→ Request N ──→
       ←── Response ←──
```
**مثال:** رفع ملف كبير في chunks.

### 4. Bidirectional Streaming
الاتنين بيبعتوا streams في نفس الوقت.
```
Client ←─── Messages ───→ Server
```
**مثال:** chat application.

---

## متى تستخدم gRPC؟

**استخدم gRPC لو:**
- Microservices بتتكلم مع بعض (internal communication)
- Performance critical systems
- عايز strongly-typed API contracts
- Mobile apps + backend (تقليل البيانات المنقولة)

**مش مناسب لو:**
- Public APIs بتتعامل معها browsers (مش بتدعم HTTP/2 bidi streaming)
- فريق صغير مش متعود عليه
- APIs بسيطة محتاج تعملها سريعاً

---

## gRPC في Bruno

Bruno بيدعم gRPC requests بشكل أصلي:
1. أنشئ request جديد
2. غيّر الـ type لـ **gRPC**
3. ادخل الـ server address
4. حمّل الـ `.proto` file أو استخدم Server Reflection
5. اختار الـ method
6. اكتب الـ request message

---

← [الفهرس](README.md) | [Proto Files](02-proto-files.md) →

</div>
