<div dir="rtl">

# GraphQL Queries

## إنشاء GraphQL Request في Bruno

1. اضغط **+** لإنشاء request جديد
2. غيّر الـ type من **HTTP** لـ **GraphQL**
3. ادخل الـ endpoint: `https://countries.trevorblades.com/graphql`
4. اكتب الـ query في الـ editor

---

## شكل الـ Query

```graphql
query {
  countries {
    name
    capital
    currency
    emoji
  }
}
```

Bruno بيبعتها كـ POST request بـ body:
```json
{
  "query": "{ countries { name capital currency emoji } }"
}
```

---

## مثال 1: كل الدول

```graphql
query {
  countries {
    name
    capital
    currency
    emoji
    continent {
      name
    }
  }
}
```

**Response:**
```json
{
  "data": {
    "countries": [
      {
        "name": "Egypt",
        "capital": "Cairo",
        "currency": "EGP",
        "emoji": "🇪🇬",
        "continent": { "name": "Africa" }
      },
      ...
    ]
  }
}
```

---

## مثال 2: دولة واحدة

```graphql
query {
  country(code: "EG") {
    name
    capital
    currency
    languages {
      name
    }
    states {
      name
    }
  }
}
```

**Response:**
```json
{
  "data": {
    "country": {
      "name": "Egypt",
      "capital": "Cairo",
      "currency": "EGP",
      "languages": [{ "name": "Arabic" }],
      "states": [
        { "name": "Alexandria" },
        { "name": "Aswan" }
      ]
    }
  }
}
```

---

## مثال 3: دول قارة بعينها

```graphql
query {
  continent(code: "AF") {
    name
    countries {
      name
      capital
      currency
    }
  }
}
```

---

## Query مسماة (Named Query)

مش إلزامي، بس best practice - بتديها اسم للـ documentation:

```graphql
query GetAfricanCountries {
  continent(code: "AF") {
    name
    countries {
      name
      capital
    }
  }
}
```

---

## Introspection - استكشاف الـ Schema

Bruno بيدعم **Schema Introspection** - بيجيب الـ schema من الـ server تلقائياً.

اضغط على **Schema** في البانيل الجانبي اللي جنب الـ query editor، Bruno هيستعلم عن الـ schema ويعرضلك:
- كل الـ types المتاحة
- كل الـ fields في كل type
- الـ arguments المطلوبة

---

## في ملف `.bru`

```
meta {
  name: Get All Countries
  type: graphql
  seq: 1
}

url: https://countries.trevorblades.com/graphql

body:graphql {
  query {
    countries {
      name
      capital
      currency
      emoji
    }
  }
}
```

---

## الـ Response

الـ GraphQL responses دايماً بيكون فيها:
- `data`: البيانات اللي طلبتها (لو النجاح)
- `errors`: مصفوفة من الأخطاء (لو في مشكلة)

**مثال على الخطأ:**
```json
{
  "errors": [
    {
      "message": "Cannot query field 'population' on type 'Country'.",
      "locations": [{ "line": 4, "column": 5 }]
    }
  ]
}
```

---

← [نظرة عامة](01-graphql-overview.md) | [Mutations](03-graphql-mutations.md) →

</div>
