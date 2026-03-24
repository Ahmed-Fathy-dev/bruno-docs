<div dir="rtl">

# الأسئلة الشائعة (FAQ)

## الأسئلة الأكثر تكراراً

---

### ❓ Bruno مجاني فعلاً؟ ولا في حاجات مدفوعة خفية؟

**Bruno Free بيتضمن:**
- كل الـ core features (requests, environments, scripting, testing)
- Git integration
- CLI
- كل الـ protocols (REST, GraphQL, gRPC, WebSocket, SOAP)

**Bruno Pro بيضيف:**
- Git GUI داخل Bruno (Commit, Push, Branch management)
- بعض visual features

الاستخدام اليومي كـ developer؟ Bruno Free أكثر من كافي.

---

### ❓ الـ data بتاعتي بتروح فين؟

**مكانها:** على جهازك بس.

Bruno مش بيعمل أي cloud sync. الـ collections عندك في مجلد على جهازك. مفيش analytics، مفيش tracking.

إذا استخدمت Git، الـ data بتروح للـ Git server اللي اخترته أنت (GitHub, GitLab, جهازك, etc.).

---

### ❓ مقدرش أشتغل بدون account?

صح. Bruno مش محتاج account خالص. افتح البرنامج واشتغل.

---

### ❓ ليه الـ .bru files plain text؟

لأنها:
1. **Git friendly**: الـ diff واضح ومفهوم
2. **Human readable**: تقدر تقراها وتعدلها بأي text editor
3. **No vendor lock-in**: مش محتاج Bruno نفسه تقرأها
4. **Simple**: مفيش complexity زيادة

---

### ❓ مينفعش أعمل import من Postman؟

ينفع. Bruno بيدعم import من:
- Postman Collections (v2, v2.1)
- Insomnia v4
- OpenAPI 3.0
- Swagger 2.0

الـ import مش 100%، خصوصاً الـ scripts المعقدة، بس الـ structure والـ requests الأساسية بتتحول تمام.

---

### ❓ Bruno بيدعم WebSocket Secure (wss://)?

نعم. Bruno بيدعم `ws://` و `wss://`.

---

### ❓ مقدرش أشغّل collection كاملة بدون CLI؟

تقدر. في Bruno UI:
- اضغط على الـ ▶ بجانب الـ collection
- أو استخدم **Collection Runner**

لكن الـ CLI `bru run` أقوى وأنسب للـ automation.

---

### ❓ Bruno بيشتغل على Linux؟

نعم. Bruno متاح لـ:
- macOS (Intel + Apple Silicon)
- Windows (x64)
- Linux (deb, rpm, AppImage, Snap)

---

### ❓ ممكن أستخدم Bruno في الـ Docker للـ CI/CD؟

نعم. Bruno CLI بيشتغل في Docker:

```dockerfile
FROM node:20-alpine
RUN npm install -g @usebruno/cli
COPY ./api-collection /collection
CMD ["bru", "run", "--env", "ci", "/collection"]
```

---

### ❓ فين أبلّغ عن bug أو أقترح feature؟

- GitHub Issues: `github.com/usebruno/bruno/issues`
- Discord: `discord.gg/KgcZUncpjq`

---

### ❓ Bruno بيدعم proxy؟

نعم:
- HTTP Proxy
- HTTPS Proxy
- SOCKS5

من **Preferences → Network → Proxy**.

---

### ❓ الـ scripts بتشتغل في أي environment؟

Bruno بيشغّل الـ scripts في Node.js sandbox:
- **Safe mode**: Node.js APIs محدودة (الافتراضي)
- **Developer mode**: Node.js كامل مع إمكانية require أي library

---

← [اختصارات لوحة المفاتيح](01-keyboard-shortcuts.md) | [الموارد والروابط](03-resources.md) →

</div>
