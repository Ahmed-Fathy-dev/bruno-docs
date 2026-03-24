<div dir="rtl">

# CI/CD Integration

## GitHub Actions

```yaml
# .github/workflows/api-tests.yml
name: API Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  api-tests:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install Bruno CLI
        run: npm install -g @usebruno/cli

      - name: Run API Tests
        env:
          API_KEY: ${{ secrets.API_KEY }}
          BASE_URL: ${{ vars.STAGING_URL }}
        run: |
          bru run \
            --env ci \
            --env-var "API_KEY=$API_KEY" \
            --env-var "BASE_URL=$BASE_URL" \
            --reporter junit \
            --output test-results.xml \
            --bail \
            tests/

      - name: Publish Test Results
        uses: dorny/test-reporter@v1
        if: always()
        with:
          name: Bruno API Tests
          path: test-results.xml
          reporter: java-junit
```

---

## GitLab CI

```yaml
# .gitlab-ci.yml
api-tests:
  image: node:20
  stage: test
  before_script:
    - npm install -g @usebruno/cli
  script:
    - bru run
        --env ci
        --env-var "API_KEY=$API_KEY"
        --reporter junit
        --output test-results.xml
        tests/
  artifacts:
    when: always
    reports:
      junit: test-results.xml
  variables:
    API_KEY: $API_KEY
```

---

## Jenkins Pipeline

```groovy
pipeline {
  agent any

  environment {
    API_KEY = credentials('api-key-secret')
  }

  stages {
    stage('Install Bruno CLI') {
      steps {
        sh 'npm install -g @usebruno/cli'
      }
    }

    stage('Run API Tests') {
      steps {
        dir('api-tests') {
          sh '''
            bru run \
              --env ci \
              --env-var "API_KEY=${API_KEY}" \
              --reporter junit \
              --output test-results.xml \
              tests/
          '''
        }
      }
      post {
        always {
          junit 'api-tests/test-results.xml'
        }
      }
    }
  }
}
```

---

## Azure DevOps

```yaml
# azure-pipelines.yml
trigger:
  - main

pool:
  vmImage: 'ubuntu-latest'

steps:
  - task: NodeTool@0
    inputs:
      versionSpec: '20.x'

  - script: npm install -g @usebruno/cli
    displayName: 'Install Bruno CLI'

  - script: |
      bru run \
        --env ci \
        --env-var "API_KEY=$(API_KEY)" \
        --reporter junit \
        --output $(Build.ArtifactStagingDirectory)/test-results.xml \
        tests/
    displayName: 'Run API Tests'
    env:
      API_KEY: $(API_KEY)

  - task: PublishTestResults@2
    condition: always()
    inputs:
      testResultsFormat: 'JUnit'
      testResultsFiles: '$(Build.ArtifactStagingDirectory)/test-results.xml'
      testRunTitle: 'Bruno API Tests'
```

---

## إعداد CI Environment

أنشئ environment خاص للـ CI في الـ collection:

**`environments/ci.bru`:**
```
vars {
  baseUrl: https://staging.myapp.com
  timeout: 10000
  retries: 0
}
```

القيم الحساسة بتيجي من CI secrets:
```bash
bru run --env ci --env-var "API_KEY=$CI_API_KEY"
```

---

## Smoke Tests vs Full Test Suite

**Smoke Tests** (بعد كل deploy - سريعة):
```bash
bru run tests/smoke/ --env production --bail
```

**Full Suite** (scheduled - شاملة):
```bash
bru run tests/ --env staging --reporter junit --output results.xml
```

---

← [Reporters](04-reporters.md) | [CLI Proxy و mTLS](06-cli-proxy-mtls.md) →

</div>
