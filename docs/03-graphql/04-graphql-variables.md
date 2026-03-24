<div dir="rtl">

# GraphQL Variables

## المشكلة بدون Variables

لو محتاج تبحث عن دول مختلفة، كل مرة بتغيّر الـ query يدوياً:

```graphql
query { country(code: "EG") { name } }  # مرة
query { country(code: "SA") { name } }  # مرة تانية
query { country(code: "US") { name } }  # مرة تالتة
```

---

## الحل: Variables

كتابة query مرة واحدة وبتغيّر القيم بس:

```graphql
query GetCountry($code: ID!) {
  country(code: $code) {
    name
    capital
    currency
  }
}
```

وبتبعت الـ variables منفصلة:
```json
{
  "code": "EG"
}
```

---

## صيغة الـ Variables

```graphql
query OperationName($varName: Type!, $optionalVar: Type) {
  field(argument: $varName) {
    subfield
  }
}
```

- `$varName`: اسم المتغير (لازم يبدأ بـ `$`)
- `Type`: نوع البيانات (`String`, `Int`, `Boolean`, `ID`, etc.)
- `!`: مطلوب (required) - بدونها = optional

---

## في Bruno

Bruno عنده قسمين للـ GraphQL:
1. **Query** - تكتب فيه الـ query/mutation
2. **Variables** - JSON بيحتوي قيم المتغيرات

---

## مثال 1: البحث عن دولة بالكود

**Query:**
```graphql
query GetCountry($code: ID!) {
  country(code: $code) {
    name
    capital
    currency
    emoji
    languages {
      name
    }
  }
}
```

**Variables:**
```json
{
  "code": "EG"
}
```

غيّر الـ `code` لـ `SA` أو `US` من غير ما تعدّل الـ query.

---

## مثال 2: دول بفلترة

**Query:**
```graphql
query GetCountriesByContinent($continentCode: String!) {
  countries(filter: { continent: { eq: $continentCode } }) {
    name
    capital
    currency
  }
}
```

**Variables:**
```json
{
  "continentCode": "AF"
}
```

غيّره لـ `EU` للأوروبية، `AS` للآسيوية.

---

## في ملف `.bru`

```
meta {
  name: Get Country by Code
  type: graphql
  seq: 1
}

url: https://countries.trevorblades.com/graphql

body:graphql {
  query GetCountry($code: ID!) {
    country(code: $code) {
      name
      capital
      currency
      languages {
        name
      }
    }
  }
}

body:graphql:vars {
  {
    "code": "EG"
  }
}
```

---

## استخدام Bruno Variables في GraphQL Variables

ممكن تربط Bruno variables مع GraphQL variables:

**Bruno Collection Variable:** `countryCode: EG`

**في الـ .bru file:**
```
body:graphql:vars {
  {
    "code": "{{countryCode}}"
  }
}
```

---

## أنواع البيانات في GraphQL

| النوع | المثال |
|-------|--------|
| `String` | `"Ahmed"` |
| `Int` | `42` |
| `Float` | `3.14` |
| `Boolean` | `true` / `false` |
| `ID` | `"abc123"` أو `1` |
| `[String]` | `["tag1", "tag2"]` |
| `String!` | مطلوب - مش ممكن null |

---

← [Mutations](03-graphql-mutations.md) | [Subscriptions](05-graphql-subscriptions.md) →

</div>
