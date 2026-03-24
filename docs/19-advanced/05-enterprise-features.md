<div dir="rtl">

# Enterprise Features

## Bruno للـ Enterprise

Bruno مجاني ومفتوح المصدر للاستخدام الفردي والـ teams. البيزنس موديل بتاعه:
- **Bruno Free**: كل المميزات الأساسية (مجاني للأبد)
- **Bruno Pro**: ميزات إضافية للأفراد
- **Bruno Enterprise**: للشركات الكبيرة

---

## الميزات المتاحة للـ Enterprise

### 1. Self-Hosted Git Server

Bruno بيشتغل مع أي Git server، سواء:
- GitHub Enterprise (on-premise)
- GitLab self-managed
- Bitbucket Data Center
- Gitea / Gogs (مجاني كامل)

```bash
# مثال مع Gitea على الـ corporate network
git remote add origin https://git.company.internal/api-teams/collection.git
```

### 2. Environment Isolation

```
environments/
├── local.bru        # للـ developer machine
├── dev.bru          # shared development
├── qa.bru           # QA team
├── staging.bru      # pre-production
├── production.bru   # production (قيم سرية مش في الـ repo)
└── dr.bru           # disaster recovery
```

### 3. Collection Splitting per Team

```
company-api/
├── team-payments/
│   ├── collection.bru
│   └── environments/
├── team-users/
│   ├── collection.bru
│   └── environments/
└── team-products/
    ├── collection.bru
    └── environments/
```

كل team عندها collection مستقلة في repo منفصل، مع shared environments.

---

## Access Control عبر Git

Bruno مفيش فيه user management - بيعتمد على Git permissions:

```bash
# GitHub: إضافة team
gh api repos/company/api-collection/teams \
  -X PUT \
  -f team_id=123 \
  -f permission=push

# GitLab: إضافة group
gitlab project member add \
  --project-id 456 \
  --user-id 789 \
  --access-level 40  # Maintainer
```

### Branch Protection كـ Approval Process

```yaml
# branch protection rules
main:
  require_pull_request: true
  required_reviewers: 2
  dismiss_stale_reviews: true
  require_status_checks:
    - bruno-api-tests
    - bruno-lint
```

---

## Audit Trail

مع Git، عندك audit trail كامل مجاني:

```bash
# مين غيّر الـ production URL؟
git log --all --follow -p environments/production.bru

# كل التغييرات في آخر شهر
git log --since="1 month ago" --oneline

# مين أضف الـ endpoint ده؟
git blame payments/charge.bru
```

---

## CI/CD على Scale

```yaml
# .github/workflows/api-tests.yml
name: API Tests

on:
  pull_request:
    branches: [main]
  schedule:
    - cron: '0 */6 * * *'  # كل 6 ساعات

jobs:
  test:
    strategy:
      matrix:
        environment: [dev, staging]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm install -g @usebruno/cli
      - name: Run tests on ${{ matrix.environment }}
        run: |
          bru run \
            --env ${{ matrix.environment }} \
            --reporter junit \
            --output results-${{ matrix.environment }}.xml \
            tests/
      - uses: actions/upload-artifact@v4
        with:
          name: test-results-${{ matrix.environment }}
          path: results-*.xml
```

---

## Monitoring Integration

```bash
# شغّل smoke tests كل 5 دقايق وابعت alert لو فشل
#!/bin/bash
bru run --env production --bail tests/smoke/ --reporter json \
  > /tmp/result.json 2>&1

if [ $? -ne 0 ]; then
  # ابعت notification
  curl -X POST $SLACK_WEBHOOK \
    -H 'Content-type: application/json' \
    -d "{\"text\": \"🚨 API smoke tests failed! Check /tmp/result.json\"}"
fi
```

---

## خلاصة: ليه Bruno للـ Enterprise؟

| المشكلة | الحل مع Bruno |
|---------|--------------|
| غالي جداً (Postman $49/user) | Bruno مجاني |
| الـ secrets بتروح للـ cloud | كل حاجة local |
| مفيش real code review للـ APIs | Git PRs كاملة |
| Vendor lock-in | Open source + plain text |
| مفيش self-hosted | Git = كل حاجة self-hosted |

---

← [AI Agents](04-ai-agents.md) | [الفصل 20 - مقارنة الأدوات](../20-comparison/README.md) →

</div>
