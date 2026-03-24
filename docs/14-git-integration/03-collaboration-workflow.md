<div dir="rtl">

# سيناريو التعاون في الفريق

## الفريق

- **Team Lead (Sara)**: تنشئ الـ collection وتضبط الإعدادات
- **Backend Developer (Ahmed)**: يضيف endpoints جديدة
- **QA Engineer (Omar)**: يكتب test cases
- **DevOps (Mona)**: تضبط الـ CI/CD pipeline

---

## الخطوة 1: Team Lead تنشئ الـ Collection

```bash
# Sara
mkdir company-api && cd company-api

# أنشئت الـ collection في Bruno وضبطت:
# - environments (dev, staging, prod)
# - collection variables
# - collection-level auth

git init
git add .
git commit -m "feat: initialize API collection with base structure"

git remote add origin git@github.com:company/api-collection.git
git push -u origin main
```

---

## الخطوة 2: Ahmed يضيف Endpoints

```bash
# Ahmed
git clone git@github.com:company/api-collection.git
cd api-collection

# يفتح الـ collection في Bruno
# يضيف requests للـ payments API

git checkout -b feature/payment-endpoints

# Bruno بيحفظ الملفات تلقائياً لما تضيف requests
git add payments/
git commit -m "feat: add payment endpoints (charge, refund, history)"

git push origin feature/payment-endpoints
# يفتح PR على GitHub
```

---

## الخطوة 3: Code Review في GitHub

في الـ PR، Sara بتشوف:

```diff
# payments/charge.bru  ← ملف جديد
+ meta {
+   name: Charge Card
+   type: http
+   seq: 1
+ }
+
+ post {
+   url: {{baseUrl}}/payments/charge
+   body: json
+   auth: bearer
+ }
+
+ body:json {
+   {
+     "amount": {{amount}},
+     "currency": "USD",
+     "cardToken": "{{cardToken}}"
+   }
+ }
+
+ assert {
+   res.status: equals 200
+   res.body.transactionId: isDefined
+ }
```

Sara بتعلق: "ضيف timeout للـ payment requests - ممكن تاخد وقت أطول"

Ahmed بيعدّل ويضيف الـ timeout:
```diff
+ headers {
+   X-Timeout: 30000
+ }
```

---

## الخطوة 4: Omar يضيف Tests

```bash
# Omar
git checkout main && git pull
git checkout -b test/payment-test-cases

# يضيف test scenarios في Bruno
# payments/tests/charge-success.bru
# payments/tests/charge-declined.bru
# payments/tests/charge-invalid-card.bru

git add payments/tests/
git commit -m "test: add payment charge test scenarios"
git push origin test/payment-test-cases
```

---

## الخطوة 5: Mona تضيف CI/CD

```bash
# Mona
git checkout main && git pull
git checkout -b ci/add-payment-tests

# تضيف environments/ci.bru
# تضيف .github/workflows/api-tests.yml

git add .github/ environments/ci.bru
git commit -m "ci: add automated payment API tests"
git push origin ci/add-payment-tests
```

---

## Best Practices للتعاون

### 1. اتفق على Convention للأسماء
```
feat/add-user-endpoints
fix/update-auth-header
test/add-product-tests
refactor/reorganize-payment-folder
```

### 2. Collections مش للـ Secrets
```
✅ في الـ repo:     environments/production.bru (بدون قيم سرية)
✅ في الـ repo:     .env.example
❌ في الـ repo:     .env (فيه secrets حقيقية)
```

### 3. Request Names واضحة
```
✅ "Create User - Success Case"
✅ "Login - Invalid Password"
❌ "test1"
❌ "new request"
```

### 4. Docs في كل Request مهم
```
docs {
  Creates a new payment charge.
  Requires: valid card token from /tokenize endpoint
  Side effects: charges the customer immediately
}
```

---

← [إعداد Git](02-gui-setup.md) | [Git Platforms](04-platforms.md) →

</div>
