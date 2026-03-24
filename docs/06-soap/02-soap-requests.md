<div dir="rtl">

# SOAP Requests في Bruno

## إزاي تعمل SOAP Request

SOAP في Bruno هو HTTP POST request عادي مع:
- Header: `Content-Type: text/xml`
- Header: `SOAPAction: "operationName"` (مطلوب في SOAP 1.1)
- Body: XML الـ SOAP Envelope

---

## مثال 1: Number to Words

SOAP service مجانية تحوّل رقم لكلمات:

**الـ endpoint:** `https://www.dataaccess.com/webservicesserver/NumberConversion.wso`

```
meta {
  name: Number to Words
  type: http
  seq: 1
}

post {
  url: https://www.dataaccess.com/webservicesserver/NumberConversion.wso
  body: xml
  auth: none
}

headers {
  Content-Type: text/xml;charset=UTF-8
  SOAPAction: ""
}

body:xml {
  <?xml version="1.0" encoding="utf-8"?>
  <soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
    <soap:Body>
      <NumberToWords xmlns="http://www.dataaccess.com/webservicesserver/">
        <ubiNum>500</ubiNum>
      </NumberToWords>
    </soap:Body>
  </soap:Envelope>
}
```

**الـ Response:**
```xml
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <NumberToWordsResponse xmlns="http://www.dataaccess.com/webservicesserver/">
      <NumberToWordsResult>five hundred</NumberToWordsResult>
    </NumberToWordsResponse>
  </soap:Body>
</soap:Envelope>
```

---

## مثال 2: Currency Conversion

```
meta {
  name: Currency Conversion
  type: http
  seq: 2
}

post {
  url: https://www.dataaccess.com/webservicesserver/NumberConversion.wso
  body: xml
  auth: none
}

headers {
  Content-Type: text/xml;charset=UTF-8
  SOAPAction: ""
}

body:xml {
  <?xml version="1.0" encoding="utf-8"?>
  <soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
    <soap:Body>
      <NumberToDollars xmlns="http://www.dataaccess.com/webservicesserver/">
        <dNum>250.75</dNum>
      </NumberToDollars>
    </soap:Body>
  </soap:Envelope>
}
```

---

## SOAP مع Authentication

### Basic Auth في الـ Header
```
headers {
  Content-Type: text/xml
  Authorization: Basic {{base64Credentials}}
}
```

### WS-Security في الـ SOAP Header
```xml
<soap:Envelope>
  <soap:Header>
    <wsse:Security xmlns:wsse="http://...">
      <wsse:UsernameToken>
        <wsse:Username>ahmed</wsse:Username>
        <wsse:Password>password123</wsse:Password>
      </wsse:UsernameToken>
    </wsse:Security>
  </soap:Header>
  <soap:Body>
    <!-- ... -->
  </soap:Body>
</soap:Envelope>
```

---

## قراءة الـ SOAP Response

الـ response بيكون XML. في Bruno، بتلاقيه في الـ **Response** tاب كـ pretty-printed XML.

لو محتاج تستخرج قيمة منه بالـ script:

```javascript
script:post-response {
  const xml2js = require("xml2js");

  xml2js.parseString(res.getBody(), (err, result) => {
    const envelope = result["soap:Envelope"];
    const body = envelope["soap:Body"][0];
    const response = body["NumberToWordsResponse"][0];
    const result_text = response["NumberToWordsResult"][0];

    console.log("Result:", result_text);
    bru.setVar("wordResult", result_text);
  });
}
```

---

## SOAP 1.1 vs SOAP 1.2

| | SOAP 1.1 | SOAP 1.2 |
|--|---------|---------|
| Content-Type | `text/xml` | `application/soap+xml` |
| SOAPAction | في Header | في Content-Type |
| الانتشار | الأشيع | أحدث |

**SOAP 1.2 example:**
```
Content-Type: application/soap+xml;charset=UTF-8;action="myAction"
```

---

## خلاصة المرحلة 6: البروتوكولات

| البروتوكول | الاستخدام | Bruno support |
|-----------|---------|--------------|
| **REST** | معظم الـ APIs الحديثة | ✅ أصلي |
| **GraphQL** | Flexible data fetching | ✅ أصلي |
| **gRPC** | High-performance microservices | ✅ أصلي |
| **WebSocket** | Real-time communication | ✅ أصلي |
| **SOAP** | Legacy enterprise systems | ✅ عبر HTTP+XML |

---

← [نظرة عامة على SOAP](01-soap-overview.md) | [الفصل 07 - Authentication](../07-authentication/README.md) →

</div>
