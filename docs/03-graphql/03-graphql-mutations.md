<div dir="rtl">

# GraphQL Mutations

## إيه هي الـ Mutation؟

الـ Mutation هي الـ operation اللي بتغيّر البيانات على الـ server - مثل POST, PUT, DELETE في REST.

```graphql
# Query: بتقرأ بيانات
query {
  users { name }
}

# Mutation: بتعدل بيانات
mutation {
  createUser(name: "Ahmed", email: "ahmed@example.com") {
    id
    name
  }
}
```

---

## شكل الـ Mutation

```graphql
mutation {
  operationName(input: { field1: value1, field2: value2 }) {
    # الـ fields اللي عايز ترجع في الـ response
    id
    createdAt
  }
}
```

---

## الفرق بين Query و Mutation

| | Query | Mutation |
|--|-------|---------|
| الغرض | قراءة | كتابة |
| HTTP Method | POST | POST |
| يغيّر البيانات | ❌ | ✅ |
| يتنفذ بالتوازي | ✅ | ❌ (sequential) |
| معادل REST | GET | POST/PUT/DELETE |

**ملاحظة:** في GraphQL كل حاجة بتتبعت كـ POST. الفرق في الـ keyword (`query` vs `mutation`).

---

## مثال عملي

Countries API مش بتدعم mutations (read-only). هنستخدم مثال بالكود يوضح المفهوم:

**Create Post (مثال نظري):**
```graphql
mutation CreatePost($title: String!, $body: String!, $userId: Int!) {
  createPost(
    title: $title
    body: $body
    userId: $userId
  ) {
    id
    title
    createdAt
  }
}
```

**Variables:**
```json
{
  "title": "My First GraphQL Post",
  "body": "Learning GraphQL with Bruno",
  "userId": 1
}
```

---

## Mutation مع إرجاع بيانات

من مميزات GraphQL: الـ mutation بترجع البيانات اللي عايزها من الـ object المُنشأ/المُعدَّل:

```graphql
mutation {
  updateUser(id: 1, name: "Ahmed Mohamed") {
    # بترجع الـ user بعد التعديل
    id
    name
    updatedAt
  }
}
```

---

## Delete Mutation

```graphql
mutation {
  deletePost(id: 123) {
    success
    message
    deletedId
  }
}
```

---

## في ملف `.bru`

```
meta {
  name: Create Post (Mutation)
  type: graphql
  seq: 1
}

url: https://api.example.com/graphql

body:graphql {
  mutation CreatePost($title: String!, $userId: Int!) {
    createPost(title: $title, userId: $userId) {
      id
      title
      createdAt
    }
  }
}

body:graphql:vars {
  {
    "title": "Hello GraphQL",
    "userId": 1
  }
}
```

---

## Auth مع Mutations

معظم الـ APIs بتطلب authentication للـ mutations (مش للـ queries):

```
meta {
  name: Create Post (Authenticated)
  type: graphql
  seq: 1
}

url: https://api.example.com/graphql

auth: bearer

auth:bearer {
  token: {{accessToken}}
}

body:graphql {
  mutation {
    createPost(title: "My Post") {
      id
    }
  }
}
```

---

← [Queries](02-graphql-queries.md) | [Variables](04-graphql-variables.md) →

</div>
