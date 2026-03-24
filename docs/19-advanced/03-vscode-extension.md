<div dir="rtl">

# Bruno VS Code Extension

## التثبيت

من VS Code Marketplace:

```
Name: Bruno
Publisher: Bruno
ID: brunoapi.bruno
```

أو من الـ terminal:
```bash
code --install-extension brunoapi.bruno
```

---

## الميزات

### 1. Syntax Highlighting للـ .bru Files

لما بتفتح ملف `.bru` في VS Code، بتلاقي:
- الـ keywords ملونة (meta, get, post, headers, body, etc.)
- الـ variables `{{variableName}}` ملونة بشكل مختلف
- الـ JSON body مع syntax highlighting

### 2. IntelliSense

بيقترح الـ keywords الصح لما بتكتب:

```
me  →  meta {
ge  →  get {
po  →  post {
he  →  headers {
bo  →  body:json {
```

### 3. Snippets

اكتب snippet shortcut وبيكمل الـ template تلقائياً:

| Snippet | النتيجة |
|---------|---------|
| `bru-get` | GET request كامل |
| `bru-post` | POST request مع body |
| `bru-auth-bearer` | Bearer auth block |
| `bru-assert` | assert block |
| `bru-script-pre` | pre-request script |
| `bru-script-post` | post-response script |

---

## مثال: استخدام Snippet

```
// اكتب في .bru file:
bru-post

// ينتج:
meta {
  name: |cursor here|
  type: http
  seq: 1
}

post {
  url: {{baseUrl}}/
  body: json
  auth: none
}

body:json {
  {

  }
}
```

---

## إعداد الـ Extension

في VS Code Settings (Ctrl+,):

```json
{
  "bruno.formatOnSave": true,
  "bruno.defaultEnvironment": "development",
  "bruno.collectionPath": "./api-collection"
}
```

---

## الاستخدام مع Git

الـ Extension بيدعم Git integration تلقائياً:
- الـ diff بيتعرض صح لـ .bru files
- الـ merge conflicts بتتحل بـ VS Code merge editor

---

## مقارنة: Bruno App vs VS Code Extension

| الاستخدام | Bruno App | VS Code Extension |
|-----------|-----------|-------------------|
| إرسال requests | ✅ | ❌ |
| تعديل الملفات | ✅ | ✅ (أفضل) |
| Syntax highlighting | محدود | ✅ |
| Git integration | Pro | ✅ مجاني |
| Terminal commands | ❌ | ✅ |

**الأفضل:** الاتنين مع بعض - Bruno للـ testing، VS Code للـ editing.

---

← [OpenCollection YAML](02-opencollection-yaml.md) | [AI Agents](04-ai-agents.md) →

</div>
