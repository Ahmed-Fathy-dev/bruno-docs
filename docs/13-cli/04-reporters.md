<div dir="rtl">

# الـ Reporters

## أنواع الـ Reporters

### 1. Default (Console)
بدون `--reporter` - بيطبع في الـ terminal:
```
✓ GET /posts         200  342ms
✓ POST /posts        201  156ms
✗ PUT /posts/999     404  89ms
```

### 2. JSON Reporter
```bash
bru run --env ci --reporter json --output results.json
```

### 3. JUnit Reporter
```bash
bru run --env ci --reporter junit --output results.xml
```

### 4. HTML Reporter
```bash
bru run --env ci --reporter html --output report.html
```

---

## JSON Reporter - الـ Output

```json
{
  "summary": {
    "total": 15,
    "passed": 13,
    "failed": 2,
    "skipped": 0,
    "duration": 2341
  },
  "results": [
    {
      "name": "Get All Posts",
      "status": "passed",
      "duration": 342,
      "tests": [
        {
          "name": "Status is 200",
          "status": "passed"
        },
        {
          "name": "Response is array",
          "status": "passed"
        }
      ]
    },
    {
      "name": "Update Nonexistent Post",
      "status": "failed",
      "duration": 89,
      "error": "AssertionError: expected 200 but got 404",
      "tests": [
        {
          "name": "Status is 200",
          "status": "failed",
          "error": "expected 404 to equal 200"
        }
      ]
    }
  ]
}
```

---

## JUnit Reporter - الـ Output

```xml
<?xml version="1.0" encoding="UTF-8"?>
<testsuites name="Bruno API Tests" tests="15" failures="2" time="2.341">
  <testsuite name="posts" tests="5" failures="1" time="1.234">
    <testcase name="Get All Posts - Status is 200" time="0.342">
    </testcase>
    <testcase name="Update Post - Status is 200" time="0.089">
      <failure message="AssertionError">
        expected 404 to equal 200
      </failure>
    </testcase>
  </testsuite>
</testsuites>
```

**ليه JUnit مهم؟** معظم الـ CI/CD tools (Jenkins, GitHub Actions, GitLab, Azure DevOps) بتفهم JUnit format وبتعرض النتائج بشكل مرئي.

---

## HTML Reporter

بيولّد report مرئي جميل بفتحه في أي browser. بيحتوي:
- Summary dashboard
- Pass/Fail statistics
- تفاصيل كل request
- Response times
- Error details

---

## استخدام أكتر من Reporter

```bash
# بيدعم reporter واحد بس في run واحد
# لو عايز الاتنين، شغّل مرتين
bru run --reporter junit --output results.xml --env ci
bru run --reporter html --output report.html --env ci
```

---

← [CLI Options](03-cli-options.md) | [CI/CD Integration](05-ci-cd-integration.md) →

</div>
