<div dir="rtl">

# OpenCollection YAML

## إيه هو OpenCollection؟

OpenCollection هو format بديل لحفظ الـ Bruno collections. بدل الـ `.bru` files، الـ collection كلها في ملف YAML واحد.

> **ملاحظة:** ده feature تجريبي - الـ `.bru` format هو الـ standard الرسمي.

---

## الفرق

| | .bru files | OpenCollection YAML |
|--|-----------|---------------------|
| الملفات | ملف لكل request | ملف YAML واحد |
| Git diffs | سهل | صعب نسبياً |
| التنظيم | folders وfiles | nested YAML |
| الدعم | رسمي كامل | تجريبي |
| الاستخدام | الأساسي | حالات خاصة |

---

## الشكل

```yaml
# collection.yaml
name: My API Collection
version: "1"

environments:
  - name: development
    variables:
      - name: baseUrl
        value: https://dev.api.example.com
  - name: production
    variables:
      - name: baseUrl
        value: https://api.example.com

requests:
  - name: Get Users
    type: http
    method: GET
    url: "{{baseUrl}}/users"
    headers:
      - name: Authorization
        value: "Bearer {{token}}"
    assertions:
      - expr: res.status
        operator: equals
        value: 200

  - name: Create User
    type: http
    method: POST
    url: "{{baseUrl}}/users"
    body:
      type: json
      content: |
        {
          "name": "Ahmed",
          "email": "ahmed@example.com"
        }
    assertions:
      - expr: res.status
        operator: equals
        value: 201
```

---

## متى تستخدمه؟

- لو بتنشئ Bruno collections برمجياً
- لو عندك tool بتعمل generate collections من spec
- لو المشروع بيفضل ملف واحد على مجلد كامل

---

## توصية

للاستخدام العادي، ابقى مع الـ `.bru` files. أوضح، أسهل في Git، ومدعوم 100%.

---

← [Response Visualization](01-response-visualization.md) | [VS Code Extension](03-vscode-extension.md) →

</div>
