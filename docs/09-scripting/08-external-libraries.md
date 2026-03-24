<div dir="rtl">

# المكتبات الخارجية (Developer Mode)

## متى تحتاج Developer Mode؟

لو محتاج مكتبة مش موجودة في الـ inbuilt libraries، محتاج تفعّل **Developer Mode**. ده بيديك وصول لـ `require()` لأي Node.js package.

---

## تفعيل Developer Mode

1. Bruno Settings (⚙️)
2. **Developer Mode** → فعّله

> **⚠️ تحذير:** Developer Mode بيسمح للـ scripts بتنفيذ أي كود Node.js على جهازك. استخدمه بس مع collections موثوقة.

---

## إضافة مكتبات خارجية

### الطريقة

1. أنشئ ملف `package.json` في مجلد الـ collection
2. نفّذ `npm install` للمكتبات اللي عايزها
3. استخدمها في الـ scripts

**`package.json`:**
```json
{
  "name": "my-collection",
  "version": "1.0.0",
  "dependencies": {
    "lodash": "^4.17.21",
    "ajv": "^8.12.0",
    "cheerio": "^1.0.0",
    "xml2js": "^0.6.2"
  }
}
```

---

## أمثلة

### lodash - Utility Functions

```javascript
const _ = require("lodash");

script:post-response {
  const users = res.getBody();

  // Group users by role
  const byRole = _.groupBy(users, "role");
  console.log("Admins:", byRole.admin?.length);

  // Get unique emails
  const emails = _.uniq(users.map(u => u.email));
  bru.setVar("uniqueEmailCount", emails.length);

  // Sort by name
  const sorted = _.sortBy(users, "name");
  console.log("First user:", sorted[0].name);
}
```

---

### ajv - JSON Schema Validation

```javascript
const Ajv = require("ajv");
const ajv = new Ajv();

script:post-response {
  const userSchema = {
    type: "object",
    required: ["id", "email", "name"],
    properties: {
      id: { type: "number" },
      email: { type: "string", format: "email" },
      name: { type: "string", minLength: 1 }
    }
  };

  const validate = ajv.compile(userSchema);
  const user = res.getBody();

  if (!validate(user)) {
    console.error("Schema validation failed:", validate.errors);
  } else {
    console.log("Schema validation passed!");
  }
}
```

---

### xml2js - XML Parsing

```javascript
const xml2js = require("xml2js");

script:post-response {
  // للـ SOAP APIs
  const xmlBody = res.getBody();

  xml2js.parseString(xmlBody, (err, result) => {
    if (err) {
      console.error("XML parse error:", err);
      return;
    }

    const data = result.envelope.body[0];
    bru.setVar("parsedData", JSON.stringify(data));
  });
}
```

---

### cheerio - HTML Parsing

```javascript
const cheerio = require("cheerio");

script:post-response {
  // لو الـ API بيرجع HTML
  const html = res.getBody();
  const $ = cheerio.load(html);

  const title = $("h1").text();
  const links = $("a").map((i, el) => $(el).attr("href")).get();

  console.log("Page title:", title);
  console.log("Links found:", links.length);
}
```

---

## متى تستخدم كل طريقة؟

| الموقف | الاختيار |
|--------|---------|
| مكتبة موجودة في الـ inbuilt list | Safe Mode ✅ |
| محتاج lodash أو ajv | Developer Mode + npm |
| بتشارك الـ collection مع فريق | Safe Mode (أأمن) |
| Internal tools أو personal use | Developer Mode مقبول |
| Production/shared collections | Safe Mode دايماً |

---

← [المكتبات المدمجة](07-inbuilt-libraries.md) | [الفصل 10 - Testing](../10-testing/README.md) →

</div>
