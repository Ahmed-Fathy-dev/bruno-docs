<div dir="rtl">

# أوامر Bruno CLI

## `bru run` - الأمر الرئيسي

```bash
bru run [files/folders] [options]
```

---

## أمثلة أساسية

### تشغيل collection كامل
```bash
# من داخل مجلد الـ collection
cd my-collection
bru run --env development
```

### تشغيل request واحد
```bash
bru run posts/get-all.bru --env development
```

### تشغيل folder
```bash
bru run posts/ --env development
bru run tests/ --env ci
```

### تشغيل أكتر من file
```bash
bru run auth/login.bru users/get-all.bru --env development
```

---

## الـ Options الكاملة

### `--env` - اختيار البيئة
```bash
bru run --env development
bru run --env staging
bru run --env production
bru run --env ci
```

### `--reporter` - نوع التقرير
```bash
bru run --env ci --reporter json
bru run --env ci --reporter junit
bru run --env ci --reporter html
```

### `--output` - ملف النتائج
```bash
bru run --reporter json --output results.json
bru run --reporter junit --output test-results.xml
bru run --reporter html --output report.html
```

### `--bail` - إيقاف عند أول فشل
```bash
bru run --env ci --bail
```

### `--sandbox` - وضع الـ sandbox
```bash
bru run --sandbox safe       # Safe mode (default)
bru run --sandbox developer  # Developer mode
```

### `--insecure` - تجاهل SSL errors
```bash
# للـ development فقط!
bru run --env local --insecure
```

### `--cacert` - CA Certificate
```bash
bru run --cacert /path/to/ca-cert.pem
```

### `--env-var` - تمرير متغيرات من command line
```bash
bru run --env ci --env-var "API_KEY=sk-123" --env-var "BASE_URL=https://staging.example.com"
```

---

## مثال شامل

```bash
bru run \
  --env production \
  --reporter junit \
  --output test-results.xml \
  --bail \
  --env-var "API_KEY=$API_KEY" \
  tests/
```

---

## Exit Codes

| الكود | المعنى |
|-------|--------|
| `0` | كل الـ tests نجحت |
| `1` | في test واحد على الأقل فشل |
| `2` | خطأ في الـ configuration |

مهم للـ CI/CD - البايبلاين بيعرف ينجح أو يفشل حسب الـ exit code.

---

← [نظرة عامة](01-cli-overview.md) | [CLI Options](03-cli-options.md) →

</div>
