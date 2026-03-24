<div dir="rtl">

# Declarative Assertions

## إزاي تكتب Assertions

في Bruno، افتح أي request واضغط تاب **Assert**. بتضيف assertion بالشكل:

```
[Expression]  [Operator]  [Expected Value]
```

---

## كل الـ Operators

### المساواة

| Operator | المعنى | مثال |
|----------|--------|------|
| `equals` | يساوي تماماً | `res.status equals 200` |
| `notEquals` | لا يساوي | `res.status notEquals 404` |

```
assert {
  res.status: equals 200
  res.body.active: equals true
  res.body.role: notEquals "guest"
}
```

---

### المقارنة الرقمية

| Operator | المعنى |
|----------|--------|
| `gt` | أكبر من |
| `gte` | أكبر من أو يساوي |
| `lt` | أقل من |
| `lte` | أقل من أو يساوي |

```
assert {
  res.body.count: gt 0
  res.body.page: gte 1
  res.responseTime: lt 5000
  res.body.rating: lte 5
}
```

---

### النصوص

| Operator | المعنى |
|----------|--------|
| `contains` | يحتوي على |
| `notContains` | لا يحتوي على |
| `startsWith` | يبدأ بـ |
| `endsWith` | ينتهي بـ |
| `matches` | يطابق Regex |

```
assert {
  res.body.email: contains "@"
  res.body.url: startsWith "https"
  res.body.filename: endsWith ".pdf"
  res.body.phone: matches /^\+20\d{10}$/
}
```

---

### نوع البيانات

| Operator | المعنى |
|----------|--------|
| `isNull` | قيمة null |
| `isNotNull` | مش null |
| `isDefined` | موجود (حتى لو فاضي) |
| `isUndefined` | غير موجود |
| `isNotEmpty` | موجود ومش فاضي |
| `isNumber` | رقم |
| `isString` | نص |
| `isBoolean` | true أو false |
| `isArray` | مصفوفة |
| `isJson` | JSON صالح |

```
assert {
  res.body.id: isNumber
  res.body.name: isString
  res.body.tags: isArray
  res.body.deletedAt: isNull
  res.body.email: isDefined
}
```

---

### القوائم والمجالات

| Operator | المعنى | المثال |
|----------|--------|--------|
| `in` | ضمن قائمة | `res.body.status in (active,pending)` |
| `notIn` | مش ضمن قائمة | `res.body.role notIn (banned,deleted)` |
| `between` | بين قيمتين | `res.body.age between (18,65)` |
| `length` | طول محدد | `res.body.name length 50` |

```
assert {
  res.body.status: in (active, pending, completed)
  res.body.priority: between (1, 5)
  res.body.username: length 20
}
```

---

## الـ Expressions المتاحة

### Response Status
```
res.status       ← status code رقمي
res.responseTime ← بالـ milliseconds
```

### Response Body
```
res.body               ← الـ body كله
res.body.name          ← field مباشر
res.body.user.email    ← nested field
res.body[0].id         ← عنصر في array
res.body.data.length   ← طول array
```

### Response Headers
```
res.headers.content-type
res.headers.x-rate-limit-remaining
```

---

## مثال شامل: JSONPlaceholder

```
assert {
  res.status: equals 200
  res.responseTime: lt 3000
  res.body: isArray
  res.body[0].id: isNumber
  res.body[0].title: isString
  res.body[0].userId: isDefined
  res.headers.content-type: contains "application/json"
}
```

---

## في ملف `.bru`

```
assert {
  res.status: equals 200
  res.body.data: isArray
  res.body.data[0].email: contains "@"
  res.responseTime: lt 5000
}
```

---

← [نظرة عامة](01-testing-overview.md) | [Test Scripts](03-test-scripts.md) →

</div>
