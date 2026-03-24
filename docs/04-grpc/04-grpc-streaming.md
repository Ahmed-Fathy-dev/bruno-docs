<div dir="rtl">

# gRPC Streaming

## Server Streaming

الـ client بيبعت request واحد، والـ server بيرجع stream من responses.

**الـ proto:**
```protobuf
service FileService {
  rpc DownloadFile (DownloadRequest) returns (stream FileChunk);
}

message DownloadRequest {
  string file_id = 1;
}

message FileChunk {
  bytes data = 1;
  int32 chunk_number = 2;
  bool is_last = 3;
}
```

**في Bruno:**
- اختار الـ method `DownloadFile`
- اكتب الـ request:
```json
{
  "file_id": "doc-123"
}
```
- اضغط **Invoke**
- Bruno هيعرض الـ responses وهي بتيجي واحدة واحدة

**Use cases:**
- تحميل ملفات كبيرة
- Live logs streaming
- Real-time data feeds (أسعار، أحوال الطقس)

---

## Client Streaming

الـ client بيبعت stream من requests، والـ server بيرجع response واحد.

**الـ proto:**
```protobuf
service UploadService {
  rpc UploadFile (stream FileChunk) returns (UploadResult);
}

message UploadResult {
  string file_id = 1;
  int64 total_bytes = 2;
  bool success = 3;
}
```

**في Bruno:**
- اختار الـ method `UploadFile`
- Bruno بيعرضلك stream input
- بتضيف messages واحدة واحدة
- لما تضغط **End Stream**، الـ server بيرجع response

**Use cases:**
- رفع ملفات كبيرة في chunks
- Batch data processing
- Log collection

---

## Bidirectional Streaming

الـ client والـ server بيبعتوا streams في نفس الوقت.

**الـ proto:**
```protobuf
service ChatService {
  rpc Chat (stream ChatMessage) returns (stream ChatMessage);
}

message ChatMessage {
  string user_id = 1;
  string content = 2;
  int64 timestamp = 3;
}
```

**في Bruno:**
- اضغط **Connect**
- الاتصال بيفتح
- بتكتب messages وبتبعتهم
- الـ server responses بتظهر في نفس الوقت

**Use cases:**
- Chat applications
- Online gaming
- Collaborative tools

---

## Streaming في Bruno

Bruno بيدعم كل أنواع الـ streaming:

```
Server Streaming:
  - بيعرض الـ responses في real-time
  - لحد ما الـ server يوقف الـ stream

Client Streaming:
  - بيديك interface لبعت messages متعددة
  - زرار "Send Message" لكل message
  - زرار "End Stream" لإنهاء الـ stream

Bidirectional:
  - بانيل send + بانيل receive
  - بتبعت وبتستقبل في نفس الوقت
```

---

## خلاصة الفصل: gRPC

| النوع | Client يبعت | Server يرجع | الاستخدام |
|-------|------------|------------|---------|
| Unary | message واحد | message واحد | CRUD عادي |
| Server Streaming | message واحد | stream | تحميل، live data |
| Client Streaming | stream | message واحد | رفع، batch |
| Bidirectional | stream | stream | chat, gaming |

---

← [gRPC Requests](03-grpc-requests.md) | [الفصل 05 - WebSocket](../05-websocket/README.md) →

</div>
