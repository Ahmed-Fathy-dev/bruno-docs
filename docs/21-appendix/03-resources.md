<div dir="rtl">

# الموارد والروابط

## الموارد الرسمية

### Bruno

| المورد | الرابط |
|--------|--------|
| الموقع الرسمي | usebruno.com |
| GitHub | github.com/usebruno/bruno |
| التوثيق الرسمي | docs.usebruno.com |
| Discord | discord.gg/KgcZUncpjq |
| Twitter/X | @use_bruno |

### تحميل Bruno

| النظام | الرابط |
|--------|--------|
| macOS | github.com/usebruno/bruno/releases |
| Windows | github.com/usebruno/bruno/releases |
| Linux (deb) | github.com/usebruno/bruno/releases |
| npm (CLI) | `npm install -g @usebruno/cli` |

---

## APIs مجانية للتمرين

### REST APIs

| الـ API | الاستخدام | الرابط |
|---------|-----------|--------|
| JSONPlaceholder | Posts, Users, Comments | jsonplaceholder.typicode.com |
| ReqRes | Login, CRUD, Pagination | reqres.in |
| HTTPBin | Headers, Auth, Status codes | httpbin.org |
| REST Countries | بيانات دول العالم | restcountries.com/v3.1 |
| Dog API | صور الكلاب | dog.ceo/dog-api |
| Open-Meteo | بيانات الطقس | api.open-meteo.com |

### GraphQL APIs

| الـ API | البيانات |
|---------|---------|
| Countries GraphQL | دول، قارات، لغات |
| GitHub GraphQL | Repos, Issues, PRs |
| SpaceX GraphQL | Rockets, Launches |

```
# Countries GraphQL
https://countries.trevorblades.com/

# GitHub GraphQL
https://api.github.com/graphql
```

---

## أدوات مكملة

| الأداة | الاستخدام |
|--------|-----------|
| `jq` | معالجة JSON في الـ terminal |
| Redoc CLI | عرض OpenAPI docs |
| Spectral | Linting الـ OpenAPI specs |
| Newman | Postman CLI (للهجرة) |
| httpie | HTTP client في الـ terminal |

---

## مراجع تقنية

### Authentication
- JWT.io - فك تشفير وفهم JWT tokens
- OAuth 2.0 RFC 6749
- OpenID Connect specs

### Protocols
- GraphQL Specification: spec.graphql.org
- gRPC Documentation: grpc.io/docs
- WebSocket RFC 6455
- SOAP W3C Specification

### Testing
- Chai Assertion Library: chaijs.com/api
- Mocha docs: mochajs.org

---

## Cheat Sheets من التوثيق ده

### المتغيرات

```
Runtime vars     → bru.setVar() / bru.getVar()
Environment vars → bru.setEnvVar() / bru.getEnvVar()
Global vars      → bru.setGlobalEnvVar() / bru.getGlobalEnvVar()
```

### الـ Assertions الشائعة

```
res.status: equals 200
res.body.id: isDefined
res.body.name: isString
res.body.items: isArray
res.responseTime: lessThan 500
```

### الـ CLI

```bash
bru run                     # كل الـ requests
bru run --env dev           # مع environment
bru run --bail              # وقّف عند أول failure
bru run --reporter junit    # JUnit report
bru run file.bru            # ملف واحد
```

---

← [الأسئلة الشائعة](02-faq.md) | [Changelog](04-changelog.md) →

</div>
