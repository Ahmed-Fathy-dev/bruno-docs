<div dir="rtl">

# Bruno مع الـ AI Agents

## الفكرة

Bruno CLI بيتكامل بسهولة مع الـ AI agents والـ automation workflows لأنه:
- Command-line first
- Output قابل للـ parsing (JSON, JUnit)
- مفيش GUI required

---

## سيناريو 1: AI بيكتب الـ Tests

### GitHub Copilot / ChatGPT

```
Prompt:
"Write a Bruno test for this endpoint:
POST /api/orders
Expected: 201, returns { id, status, total }
Validate that id is defined and total > 0"
```

**النتيجة:**
```
script:post-response {
  const body = res.getBody();

  test("should return 201", () => {
    expect(res.getStatus()).to.equal(201);
  });

  test("order id should be defined", () => {
    expect(body.id).to.be.a('string');
    expect(body.id).to.not.be.empty;
  });

  test("total should be positive", () => {
    expect(body.total).to.be.a('number');
    expect(body.total).to.be.above(0);
  });

  test("status should be pending initially", () => {
    expect(body.status).to.equal('pending');
  });
}
```

---

## سيناريو 2: AI Agent بيشغّل الـ Tests

```python
# agent.py
import subprocess
import json

def run_bruno_tests(collection_path, environment):
    """AI Agent بيشغّل Bruno tests ويحلل النتائج"""
    result = subprocess.run([
        'bru', 'run',
        '--env', environment,
        '--reporter', 'json',
        '--output', 'results.json',
        collection_path
    ], capture_output=True, text=True)

    with open('results.json') as f:
        results = json.load(f)

    # تحليل الـ failures
    failures = [
        test for test in results['tests']
        if test['status'] == 'failed'
    ]

    return {
        'total': len(results['tests']),
        'passed': results['stats']['passed'],
        'failed': len(failures),
        'failures': failures
    }

# AI بيشغّل الـ tests ويقرر
report = run_bruno_tests('./api-collection/tests', 'staging')
if report['failed'] > 0:
    # AI بيبعت alert أو بيفتح issue
    print(f"❌ {report['failed']} tests failed!")
    for f in report['failures']:
        print(f"  - {f['name']}: {f['error']}")
```

---

## سيناريو 3: Generate Collection من OpenAPI

```bash
# AI tool بيعمل convert من OpenAPI spec لـ Bruno collection
npx openapi-to-bruno \
  --input api-spec.yaml \
  --output ./generated-collection \
  --env development

# بعدين Bruno CLI بيشغّل الـ generated collection
bru run --env development ./generated-collection
```

---

## سيناريو 4: Automated API Discovery

```javascript
// مع Claude API مثلاً
const Anthropic = require('@anthropic-ai/sdk');
const { execSync } = require('child_process');

const client = new Anthropic();

async function analyzeApiFailures() {
  // شغّل الـ tests
  const results = JSON.parse(
    execSync('bru run --env staging --reporter json tests/')
  );

  const failedTests = results.tests.filter(t => t.status === 'failed');

  if (failedTests.length === 0) return "✅ All tests passed";

  // اطلب من Claude يحلل الـ failures
  const message = await client.messages.create({
    model: "claude-opus-4-6",
    max_tokens: 1024,
    messages: [{
      role: "user",
      content: `Analyze these API test failures and suggest fixes:
${JSON.stringify(failedTests, null, 2)}`
    }]
  });

  return message.content[0].text;
}

analyzeApiFailures().then(console.log);
```

---

## Bruno كـ Tool لـ AI Agent

لو بتبني AI agent ومحتاج يقدر يختبر APIs:

```python
# tool definition للـ AI agent
tools = [{
    "name": "run_api_tests",
    "description": "Run Bruno API tests and return results",
    "input_schema": {
        "type": "object",
        "properties": {
            "collection": {"type": "string", "description": "Path to Bruno collection"},
            "environment": {"type": "string", "description": "Environment name"},
            "filter": {"type": "string", "description": "Filter tests by name pattern"}
        },
        "required": ["collection", "environment"]
    }
}]

def run_api_tests(collection, environment, filter=None):
    cmd = ['bru', 'run', '--env', environment, '--reporter', 'json']
    if filter:
        cmd.extend(['--filter', filter])
    cmd.append(collection)

    result = subprocess.run(cmd, capture_output=True, text=True)
    return json.loads(result.stdout)
```

---

← [VS Code Extension](03-vscode-extension.md) | [Enterprise Features](05-enterprise-features.md) →

</div>
