<div dir="rtl">

# Data-Driven Testing

## إيه هو Data-Driven Testing؟

بدل ما تكتب request لكل user أو كل حالة اختبار، بتكتب request واحد وبتشغله على ملف بيانات (CSV أو JSON). كل صف في الملف = تشغيلة واحدة للـ request.

**مثال:** عندك 50 user بتعمل import لهم وعايز تختبر إن كل واحد اتحفظ صح. بدل 50 request، كتابة واحدة + ملف CSV.

---

## إعداد Data-Driven Test

### الخطوات

1. أنشئ ملف البيانات (CSV أو JSON)
2. في Bruno، افتح Collection Runner
3. اختار ملف البيانات
4. Bruno هيشغل الـ request مرة لكل صف

---

## ملف CSV

**`users-data.csv`:**
```csv
name,email,role,expectedStatus
Ahmed Mohamed,ahmed@example.com,user,201
Sara Ali,sara@example.com,admin,201
Invalid User,,user,400
Duplicate,ahmed@example.com,user,409
```

---

## ملف JSON

**`test-users.json`:**
```json
[
  { "name": "Ahmed Mohamed", "email": "ahmed@example.com", "role": "user", "expectedStatus": 201 },
  { "name": "Sara Ali", "email": "sara@example.com", "role": "admin", "expectedStatus": 201 },
  { "name": "Invalid User", "email": "", "role": "user", "expectedStatus": 400 }
]
```

---

## الـ Request

```
meta {
  name: Create User (Data-Driven)
  type: http
  seq: 1
}

post {
  url: {{baseUrl}}/users
  body: json
  auth: none
}

body:json {
  {
    "name": "{{name}}",
    "email": "{{email}}",
    "role": "{{role}}"
  }
}

script:post-response {
  const { expect } = require("chai");

  // expectedStatus بييجي من ملف البيانات
  const expected = parseInt(bru.getVar("expectedStatus"));

  test(`Create user ${bru.getVar("name")} - status ${expected}`, function() {
    expect(res.getStatus()).to.equal(expected);
  });
}
```

---

## تشغيل الـ Data-Driven Test

1. افتح **Collection Runner** (الأيقونة في الـ toolbar)
2. اختار الـ requests اللي عايز تشغّلها
3. في **Data** section، اضغط **Select File** واختار الـ CSV أو JSON
4. اضغط **Run**

Bruno هيشغل الـ request مرة لكل صف في الملف.

---

## مثال: اختبار Login مع Cases مختلفة

**`login-cases.csv`:**
```csv
email,password,expectedStatus,scenario
eve.holt@reqres.in,cityslicka,200,Valid credentials
invalid@email.com,wrongpass,400,Invalid credentials
eve.holt@reqres.in,,400,Missing password
,cityslicka,400,Missing email
```

**`test-login.bru`:**
```
meta {
  name: Login Test Cases
  type: http
  seq: 1
}

post {
  url: {{baseUrl}}/api/login
  body: json
  auth: none
}

body:json {
  {
    "email": "{{email}}",
    "password": "{{password}}"
  }
}

script:post-response {
  const { expect } = require("chai");

  const scenario = bru.getVar("scenario");
  const expected = parseInt(bru.getVar("expectedStatus"));

  test(`[${scenario}] Status is ${expected}`, function() {
    expect(res.getStatus()).to.equal(expected);
  });

  // Log result
  const status = res.getStatus() === expected ? "✅ PASS" : "❌ FAIL";
  console.log(`${status} - ${scenario}`);
}
```

---

## المتغيرات في Data-Driven Tests

كل column في الـ CSV بيبقى متغير متاح بـ `bru.getVar("columnName")` أو مباشرة كـ `{{columnName}}` في الـ request.

---

## متى تستخدم Data-Driven Testing؟

✅ **مناسب لـ:**
- Import operations (users, products)
- Boundary testing (min/max values)
- Validation testing (valid/invalid inputs)
- Regression testing مع بيانات حقيقية

❌ **مش مناسب لـ:**
- Requests بتعتمد على بعض (chaining) - استخدم collection runner بالترتيب
- Complex business logic - استخدم scripting

---

← [Test Scripts](03-test-scripts.md) | [Collection Runner Testing](05-collection-runner-testing.md) →

</div>
