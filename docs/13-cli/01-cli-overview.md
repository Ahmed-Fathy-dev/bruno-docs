<div dir="rtl">

# نظرة عامة على Bruno CLI

## إيه هو Bruno CLI؟

Bruno CLI بيخليك تشغّل الـ collections من command line من غير ما تفتح الـ UI. ضروري لـ:
- **CI/CD pipelines**: تشغيل API tests تلقائياً مع كل commit
- **Automation scripts**: دمج API tests في workflows
- **Headless servers**: تشغيل على servers من غير GUI
- **Scheduled testing**: تشغيل كل X دقايق عن طريق cron jobs

---

## التثبيت

```bash
npm install -g @usebruno/cli
```

للتحقق من التثبيت:
```bash
bru --version
```

---

## الاستخدام الأساسي

```bash
# تشغيل collection كامل
bru run

# تشغيل مع environment
bru run --env development

# تشغيل request واحد
bru run posts/get-all.bru

# تشغيل folder
bru run posts/

# تشغيل من مجلد collection معين
bru run --env production --path /path/to/collection
```

---

## الـ Output الافتراضي

```
Running collection...

✓ GET /posts         200  342ms
✓ POST /posts        201  156ms
✗ PUT /posts/999     404  89ms
  AssertionError: expected 200 but got 404
✓ DELETE /posts/1    200  71ms

---
Tests: 4 passed, 1 failed
Duration: 658ms
```

---

## ليه CLI مش بس UI؟

| الموقف | CLI | UI |
|--------|-----|-----|
| CI/CD pipeline | ✅ ضروري | ❌ مش ممكن |
| Automated testing | ✅ | ❌ |
| Scheduled runs | ✅ | ❌ |
| Developer testing | ✅ | ✅ |
| Debugging | محدود | ✅ أفضل |
| Visual response | ❌ | ✅ |

---

← [الفهرس](README.md) | [أوامر CLI](02-cli-commands.md) →

</div>
