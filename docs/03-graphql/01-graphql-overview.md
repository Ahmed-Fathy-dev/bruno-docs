<div dir="rtl">

# نظرة عامة على GraphQL

## المشكلة مع REST

### Over-fetching
بتجيب بيانات أكتر من اللي محتاجه.

**مثال:** عايز اسم المستخدم بس، بس الـ API بيرجع كل حاجة:
```json
GET /users/1
{
  "id": 1,
  "name": "Ahmed",
  "email": "ahmed@example.com",
  "phone": "01012345678",
  "address": { "street": "...", "city": "Cairo" },
  "company": { "name": "...", "department": "..." },
  "preferences": { "theme": "dark", "language": "ar" },
  "createdAt": "2024-01-01",
  "updatedAt": "2024-03-24"
}
```

انت عايز `name` بس، بتجيب 15 field مش محتاجها.

---

### Under-fetching
محتاج بيانات من أكتر من endpoint.

**مثال:** عايز تعرض profile page فيها: user info + posts + followers

```
GET /users/1          ← request 1
GET /users/1/posts    ← request 2
GET /users/1/followers ← request 3
```

3 requests عشان صفحة واحدة.

---

## الحل: GraphQL

مع GraphQL، بتطلب بالظبط اللي عايزه في request واحد:

```graphql
query {
  user(id: 1) {
    name
    posts {
      title
    }
    followers {
      count
    }
  }
}
```

Request واحد، ترجع بالظبط اللي طلبته - لا أكتر ولا أقل.

---

## المفاهيم الأساسية

### Schema
الـ schema هو "عقد" بين الـ client والـ server. بيحدد:
- إيه الـ types الموجودة
- إيه الـ fields في كل type
- إيه الـ operations المتاحة

### Query
لقراءة البيانات (مثل GET في REST).

### Mutation
لتعديل البيانات (مثل POST/PUT/DELETE في REST).

### Subscription
للـ real-time updates (مثل WebSocket).

### Resolver
الكود على الـ server اللي بيجيب البيانات لكل field.

---

## Endpoint واحد

في REST: كل resource عنده endpoint:
```
/users
/posts
/comments
/products
```

في GraphQL: endpoint واحد بس:
```
POST /graphql
```

وبتحدد اللي عايزه في الـ body.

---

## متى تستخدم GraphQL؟

**استخدم GraphQL لو:**
- بياناتك متشابكة (users → posts → comments → likes)
- عندك clients مختلفة (mobile, web, tablet) بتحتاج بيانات مختلفة
- عايز تقلل عدد الـ API requests
- عندك team كبير ومحتاج schema documentation واضحة

**استخدم REST لو:**
- API بسيطة
- Caching مهم جداً (REST caching أسهل)
- فريق مش متعود على GraphQL
- Simple CRUD operations

---

## GraphQL في Bruno

Bruno بيدعم GraphQL بشكل أصلي:

1. أنشئ request جديد
2. غيّر الـ type من **HTTP** لـ **GraphQL**
3. ادخل الـ endpoint URL
4. اكتب الـ query في الـ editor

Bruno بيعمل كل حاجة تلقائياً:
- بيبعت `POST` request
- بيحط `Content-Type: application/json`
- بيبعت الـ query في الـ body بالصيغة الصح

---

## الـ API اللي هنستخدمها

**Countries GraphQL API** (مجانية، بدون auth):
```
https://countries.trevorblades.com/graphql
```

بتديك بيانات عن الدول (الاسم، العاصمة، العملة، القارة، اللغات).

---

← [الفهرس](README.md) | [Queries](02-graphql-queries.md) →

</div>
