<div dir="rtl">

# نظرة عامة على SOAP

## إيه هو SOAP؟

**SOAP** (Simple Object Access Protocol) هو بروتوكول لـ web services بيستخدم **XML** لتبادل البيانات. اتعمل في أواخر التسعينيات وكان الـ standard الرئيسي قبل ما REST يظهر.

---

## ليه لازم تعرفه رغم إنه قديم؟

لأنه لسه موجود في:
- **البنوك والمؤسسات المالية** - كتير من الـ core banking systems
- **الأنظمة الحكومية** - legacy integrations
- **شركات Insurance** - القديمة
- **SAP / Oracle ERP** systems

لو بتشتغل في enterprise environment، على الأرجح هتقابله.

---

## SOAP vs REST

| | SOAP | REST |
|--|------|------|
| الصيغة | XML فقط | JSON, XML, أي حاجة |
| الـ transport | HTTP, SMTP, JMS | HTTP فقط |
| الـ standard | صارم جداً | مرن |
| الـ schema | WSDL (إلزامي) | OpenAPI (اختياري) |
| الـ error handling | SOAP Fault (موحد) | HTTP status codes |
| التعقيد | عالي | منخفض |
| الـ performance | أبطأ (XML أكبر) | أسرع |

---

## مكونات SOAP

### SOAP Envelope
الـ wrapper الخارجي لكل message:

```xml
<soap:Envelope
  xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
  xmlns:tns="http://example.com/">

  <soap:Header>
    <!-- Optional: authentication, routing info -->
  </soap:Header>

  <soap:Body>
    <!-- The actual request/response -->
  </soap:Body>

</soap:Envelope>
```

---

### SOAP Fault
لما بيحصل خطأ، الـ response بيكون:

```xml
<soap:Envelope>
  <soap:Body>
    <soap:Fault>
      <faultcode>soap:Client</faultcode>
      <faultstring>Invalid input parameter</faultstring>
      <detail>
        <errorCode>400</errorCode>
        <message>Field 'userId' is required</message>
      </detail>
    </soap:Fault>
  </soap:Body>
</soap:Envelope>
```

---

## WSDL

**WSDL** (Web Services Description Language) هو الـ XML document اللي بيوصف الـ SOAP service:
- إيه الـ operations المتاحة
- إيه الـ input والـ output لكل operation
- فين الـ endpoint

مثل OpenAPI spec ولكن بـ XML وأكتر تعقيداً.

---

## Bruno و SOAP

Bruno بيدعم SOAP كـ HTTP request عادي مع XML body. مفيش special SOAP mode - ببساطة:
- Method: **POST**
- Content-Type: `text/xml` أو `application/soap+xml`
- Body: SOAP Envelope كـ XML

---

← [الفهرس](README.md) | [SOAP Requests](02-soap-requests.md) →

</div>
