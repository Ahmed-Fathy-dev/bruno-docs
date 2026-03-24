<div dir="rtl">

# Git Platforms

## الخبر الكويس

Bruno مش محتاج integration خاصة مع أي platform. ما دام عندك Git، كل الـ platforms بتشتغل بنفس الطريقة:

```bash
# GitHub
git remote add origin https://github.com/org/collection.git

# GitLab
git remote add origin https://gitlab.com/org/collection.git

# Bitbucket
git remote add origin https://bitbucket.org/org/collection.git

# Azure DevOps
git remote add origin https://dev.azure.com/org/project/_git/collection

# Gitea (self-hosted)
git remote add origin https://gitea.company.com/org/collection.git
```

---

## GitHub

الأشيع والأسهل.

### إنشاء Repo

```bash
# من CLI مع GitHub CLI
gh repo create company/api-collection --private --clone
cd api-collection

# أو يدوياً من github.com ثم:
git clone git@github.com:company/api-collection.git
```

### Team Access

```bash
# إضافة collaborators
gh repo add-collaborator company/api-collection ahmed --permission write
```

### Branch Protection

1. روح Repository Settings → Branches
2. Add rule على `main`
3. فعّل:
   - ✅ Require pull request reviews
   - ✅ Require status checks (CI tests)
   - ✅ Prevent force pushes

---

## GitLab

مميز للـ self-hosted وللشركات.

```bash
# CI/CD متكامل مع .gitlab-ci.yml
# أكمل من GitHub Actions في بعض الـ enterprise features
```

### Protected Branches في GitLab
Settings → Repository → Protected Branches → add `main`

---

## Bitbucket

مناسب لو بتستخدم Jira وJira Software.

### Linking Issues
```bash
git commit -m "feat: add payment endpoints [PROJ-123]"
# بيربط الـ commit بـ Jira issue تلقائياً
```

---

## Azure DevOps

للـ enterprise environments المعتمدة على Microsoft stack.

```yaml
# azure-pipelines.yml للـ API tests
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

steps:
  - script: |
      npm install -g @usebruno/cli
      bru run --env ci --reporter junit --output results.xml
    displayName: 'Run Bruno API Tests'

  - task: PublishTestResults@2
    inputs:
      testResultsFormat: 'JUnit'
      testResultsFiles: 'results.xml'
```

---

## خلاصة: مفيش فرق

| Platform | Git Support | CI/CD | Free Private Repos | Self-hosted |
|---------|------------|-------|-------------------|-------------|
| GitHub | ✅ | Actions | ✅ | GitHub Enterprise |
| GitLab | ✅ | GitLab CI | ✅ | ✅ مجاني |
| Bitbucket | ✅ | Pipelines | محدود | Bitbucket Server |
| Azure DevOps | ✅ | Pipelines | ✅ | Azure DevOps Server |
| Gitea | ✅ | Actions | ✅ | ✅ مجاني |

Bruno بيشتغل مع الكل. اختار اللي فريقك بيستخدمه.

---

← [Collaboration Workflow](03-collaboration-workflow.md) | [CLI Collaboration](05-cli-collaboration.md) →

</div>
