<div dir="rtl">

# الهجرة من Postman

## الخطوات

### الخطوة 1: تصدير من Postman

1. افتح Postman
2. اختار الـ collection اللي عايز تنقلها
3. اضغط على الـ **...** (الثلاث نقاط) بجانب اسم الـ collection
4. اختار **Export**
5. اختار **Collection v2.1** (الأهم - مش v2.0)
6. احفظ الملف (`.json`)

**تصدير الـ Environments:**
1. روح Environments في Postman
2. اختار كل environment
3. اضغط Export

---

### الخطوة 2: استيراد في Bruno

1. افتح Bruno
2. من القايمة الرئيسية: **Import Collection**
3. اختار **Postman Collection v2 / v2.1**
4. ارفع الـ JSON file
5. اضغط **Import**

Bruno بيحوّل تلقائياً:
- كل request → ملف `.bru`
- الـ folders محفوظة
- الـ variables محفوظة
- الـ auth settings محفوظة

---

### الخطوة 3: استيراد الـ Environments

1. في Bruno، افتح الـ collection المستوردة
2. اضغط على **Environments**
3. **Import** → ارفع الـ environment JSON من Postman
4. Bruno بيحوّله لـ `.bru` file

---

### الخطوة 4: مراجعة الـ Scripts

Scripts في Postman بتستخدم `pm` object:

```javascript
// Postman
pm.environment.set("token", pm.response.json().token);
pm.test("Status is 200", function() {
  pm.response.to.have.status(200);
});
```

Bruno بيحاول يترجمها تلقائياً، لكن محتاج تراجع:

```javascript
// Bruno (مترجم)
bru.setEnvVar("token", res.getBody().token);
test("Status is 200", function() {
  expect(res.getStatus()).to.equal(200);
});
```

---

## جدول ترجمة الـ Scripts

| Postman | Bruno |
|---------|-------|
| `pm.response.json()` | `res.getBody()` |
| `pm.response.code` | `res.getStatus()` |
| `pm.environment.get("x")` | `bru.getEnvVar("x")` |
| `pm.environment.set("x", v)` | `bru.setEnvVar("x", v)` |
| `pm.variables.get("x")` | `bru.getVar("x")` |
| `pm.variables.set("x", v)` | `bru.setVar("x", v)` |
| `pm.globals.get("x")` | `bru.getGlobalVar("x")` |
| `pm.collectionVariables.get("x")` | `bru.getCollectionVar("x")` |
| `pm.request.url.toString()` | `req.getUrl()` |
| `pm.request.headers.get("x")` | `req.getHeader("x")` |
| `pm.test("name", fn)` | `test("name", fn)` |
| `pm.expect(x).to.equal(y)` | `expect(x).to.equal(y)` |

---

## Postman Variables الخاصة

| Postman | Bruno |
|---------|-------|
| `{{$randomInt}}` | `{{$randomInt}}` |
| `{{$randomEmail}}` | `{{$randomEmail}}` |
| `{{$timestamp}}` | `{{$timestamp}}` |
| `{{$guid}}` | `{{$randomUUID}}` |

---

## المشاكل الشائعة والحلول

### مشكلة: Scripts مش اتترجمت صح
**الحل:** راجع الـ scripts يدوياً باستخدام جدول الترجمة فوق.

### مشكلة: Environments Values مش موجودة
**الحل:** Postman بيصدّر الـ initial values بس مش الـ current values. هتحتاج تعبيهم يدوياً.

### مشكلة: Auth settings مش صح
**الحل:** راجع الـ collection-level auth في Bruno وأعد ضبطها.

### مشكلة: Pre-request scripts في الـ collection level
**الحل:** Bruno بيدعم collection-level scripts. راجع `collection.bru`.

---

← [نظرة عامة](01-migration-overview.md) | [الهجرة من Insomnia](03-from-insomnia.md) →

</div>
