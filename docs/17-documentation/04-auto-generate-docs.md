<div dir="rtl">

# توليد الـ Docs تلقائياً

## الفكرة

Bruno مش عنده أداة "Generate Docs" بضغطة زرار - لكن الـ docs اللي بتكتبها في الـ `.bru` files بتكون جاهزة تلقائياً في أي tool تستخدمه.

---

## الطريقة 1: Export كـ OpenAPI

الأسرع. Bruno يقدر يعمل export للـ collection كـ OpenAPI spec، وبعدين تستخدم أي OpenAPI viewer.

### الخطوات

في Bruno:
1. افتح الـ collection
2. اضغط على الـ ⋮ menu
3. اختار **Export**
4. اختار **OpenAPI 3.0**
5. احفظ كـ `api-docs.json`

### عرض الـ Docs

```bash
# باستخدام Swagger UI (local)
npx @stoplight/spectral-cli serve api-docs.json

# أو Redoc
npx @redocly/cli preview-docs api-docs.json

# أو Swagger UI Docker
docker run -p 8080:8080 -e SWAGGER_JSON=/api.json \
  -v $(pwd)/api-docs.json:/api.json swaggerapi/swagger-ui
```

---

## الطريقة 2: قراءة الـ .bru Files برمجياً

لو عايز تعمل docs site مخصص:

```javascript
// generate-docs.js
const fs = require('fs');
const path = require('path');

function parseBruFile(filePath) {
  const content = fs.readFileSync(filePath, 'utf8');

  // استخرج الـ meta
  const nameMatch = content.match(/meta \{[\s\S]*?name:\s*(.+)/);
  const name = nameMatch ? nameMatch[1].trim() : 'Unknown';

  // استخرج الـ docs block
  const docsMatch = content.match(/docs \{([\s\S]*?)\n\}/);
  const docs = docsMatch ? docsMatch[1].trim() : '';

  // استخرج الـ method و URL
  const methodMatch = content.match(/(get|post|put|patch|delete) \{[\s\S]*?url:\s*(.+)/);
  const method = methodMatch ? methodMatch[1].toUpperCase() : '';
  const url = methodMatch ? methodMatch[2].trim() : '';

  return { name, docs, method, url };
}

function generateDocs(collectionPath) {
  const bruFiles = [];

  function scanDir(dir) {
    const items = fs.readdirSync(dir);
    for (const item of items) {
      const fullPath = path.join(dir, item);
      if (fs.statSync(fullPath).isDirectory()) {
        scanDir(fullPath);
      } else if (item.endsWith('.bru')) {
        bruFiles.push(parseBruFile(fullPath));
      }
    }
  }

  scanDir(collectionPath);
  return bruFiles;
}

// استخدام
const docs = generateDocs('./my-collection');
console.log(JSON.stringify(docs, null, 2));
```

---

## الطريقة 3: Markdown تلقائي

```bash
#!/bin/bash
# generate-docs.sh

OUTPUT="API_DOCS.md"
echo "# API Documentation" > $OUTPUT
echo "" >> $OUTPUT

for file in $(find . -name "*.bru" -not -path "./.git/*"); do
  name=$(grep -m1 "name:" "$file" | sed 's/.*name: //')

  if grep -q "docs {" "$file"; then
    echo "## $name" >> $OUTPUT
    # استخرج محتوى الـ docs block
    awk '/^docs \{/,/^\}/' "$file" | \
      grep -v "docs {" | grep -v "^}" >> $OUTPUT
    echo "" >> $OUTPUT
  fi
done

echo "✅ Generated: $OUTPUT"
```

---

## الطريقة 4: Bruno CLI + Reporter

الـ CLI بيعمل HTML report تلقائي بعد كل run:

```bash
bru run --env development \
  --reporter html \
  --output docs/test-report.html
```

الـ report ده بيتضمن:
- كل الـ requests اللي اتشغلت
- الـ responses
- نتايج الـ tests
- الـ timings

---

## الـ Workflow الأمثل

```
.bru files (docs block)
        ↓
  Export to OpenAPI
        ↓
  Redoc / Swagger UI
        ↓
  Team يقرأ الـ docs
```

الجميل إن الـ docs والـ requests في نفس الملف = مفيش docs قديمة مش محدثة.

---

← [توثيق الـ Collection](03-collection-docs.md) | [الفصل 18 - Debugging](../18-debugging/README.md) →

</div>
