<div dir="rtl">

# Proto Files و Server Reflection

## إيه هو الـ .proto File؟

الـ `.proto` file هو الـ Interface Definition Language (IDL) لـ gRPC. بيحدد:
- الـ **services**: المجموعات من الـ methods
- الـ **messages**: هيكل البيانات (مثل classes)
- الـ **methods**: الـ RPCs المتاحة

---

## صيغة الـ Proto File

```protobuf
// نوع الـ syntax (proto3 هو الأحدث والموصى بيه)
syntax = "proto3";

// اسم الـ package (لتجنب naming conflicts)
package product;

// استيراد types من ملفات تانية لو محتاج
import "google/protobuf/timestamp.proto";

// تعريف الـ service
service ProductService {
  // Unary RPC
  rpc GetProduct (GetProductRequest) returns (Product);

  // Server Streaming
  rpc ListProducts (ListProductsRequest) returns (stream Product);

  // Client Streaming
  rpc BulkCreateProducts (stream CreateProductRequest) returns (BulkCreateResponse);

  // Bidirectional Streaming
  rpc SyncProducts (stream SyncRequest) returns (stream SyncResponse);
}

// تعريف الـ messages
message GetProductRequest {
  string id = 1;          // field number 1
}

message Product {
  string id = 1;
  string name = 2;
  double price = 3;
  bool in_stock = 4;
  repeated string tags = 5;   // array
  google.protobuf.Timestamp created_at = 6;
}

message ListProductsRequest {
  int32 page = 1;
  int32 limit = 2;
  string category = 3;
}
```

---

## Field Numbers

كل field في الـ message ليه رقم فريد (1, 2, 3...). ده مهم جداً:
- الـ binary encoding بيعتمد على الأرقام مش الأسماء
- مرة ما تغيّرش field number لـ field موجود (هيكسّر الـ backwards compatibility)
- ممكن تضيف fields جديدة بأرقام جديدة

---

## أنواع البيانات

| النوع | الوصف |
|-------|-------|
| `string` | نص |
| `int32` / `int64` | أرقام صحيحة |
| `float` / `double` | أرقام عشرية |
| `bool` | true/false |
| `bytes` | بيانات ثنائية |
| `repeated T` | مصفوفة من النوع T |
| `map<K, V>` | key-value pairs |
| `oneof` | واحدة من عدة fields |

---

## تحميل Proto File في Bruno

### الطريقة

1. أنشئ gRPC request
2. في الـ **Proto** section، اضغط **Import .proto file**
3. اختار الملف من جهازك
4. Bruno هيقرأ كل الـ services والـ methods تلقائياً

---

## Server Reflection (الطريقة الأسهل)

لو الـ server بيدعم **gRPC Server Reflection** (كتير من servers بيفعلوها في development)، Bruno يقدر يكتشف الـ schema تلقائياً بدون ما تحتاج ملف `.proto`.

1. أنشئ gRPC request
2. ادخل الـ server address
3. اضغط **Use Server Reflection**
4. Bruno هيجيب كل الـ services والـ methods تلقائياً

**لو الـ reflection مش شغّالة:** الـ server بيرجع error، وهتحتاج تحمّل الـ proto file يدوياً.

---

## مثال proto file للاختبار

هنا proto file كاملة لـ hello service بسيطة - بتستخدمها للتجربة مع local gRPC server:

```protobuf
syntax = "proto3";

package hello;

service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply);
  rpc SayHelloStream (HelloRequest) returns (stream HelloReply);
}

message HelloRequest {
  string name = 1;
}

message HelloReply {
  string message = 1;
  int64 timestamp = 2;
}
```

---

## proto files في Git

الـ `.proto` files جزء من الـ codebase، بتتحفظ في Git جنب الـ collection:

```
my-collection/
├── collection.bru
├── proto/
│   ├── user.proto
│   ├── product.proto
│   └── order.proto
└── requests/
    ├── get-user.bru
    └── create-order.bru
```

---

← [نظرة عامة](01-grpc-overview.md) | [gRPC Requests](03-grpc-requests.md) →

</div>
