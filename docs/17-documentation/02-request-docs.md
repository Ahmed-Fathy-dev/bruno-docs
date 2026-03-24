<div dir="rtl">

# توثيق الـ Requests

## إضافة docs لـ Request

في Bruno، افتح الـ request واضغط تاب **Docs**. اكتب الـ Markdown هناك أو ضيف `docs` block في ملف `.bru` مباشرة.

---

## مثال: توثيق endpoint كامل

```
meta {
  name: Create Order
  type: http
  seq: 1
}

post {
  url: {{baseUrl}}/orders
  body: json
  auth: bearer
}

auth:bearer {
  token: {{authToken}}
}

body:json {
  {
    "items": [
      { "productId": "{{productId}}", "quantity": 1 }
    ],
    "shippingAddress": {
      "street": "123 Main St",
      "city": "Cairo"
    }
  }
}

docs {
  # Create Order

  Creates a new order for the authenticated user.

  ## Authentication
  Requires Bearer token. The order is associated with the token owner.

  ## Request Body

  | Field | Type | Required | Description |
  |-------|------|----------|-------------|
  | items | array | ✅ | List of order items |
  | items[].productId | string | ✅ | Product UUID |
  | items[].quantity | integer | ✅ | Must be > 0 |
  | shippingAddress | object | ✅ | Delivery address |
  | couponCode | string | ❌ | Optional discount code |

  ## Response Codes

  | Code | Meaning |
  |------|---------|
  | 201 | Order created successfully |
  | 400 | Invalid request body |
  | 401 | Missing or invalid token |
  | 404 | Product not found |
  | 409 | Insufficient stock |

  ## Side Effects
  - Deducts items from inventory
  - Sends confirmation email to user
  - Creates payment intent (not charged yet)

  ## Example Success Response
  ```json
  {
    "id": "ord-abc123",
    "status": "pending",
    "total": 149.99,
    "createdAt": "2024-03-24T10:30:00Z"
  }
  ```
}
```

---

## Template مختصر لكل Request

```
docs {
  # [اسم الـ Endpoint]

  [جملة واحدة توصف الـ endpoint]

  ## Prerequisites
  - [ما يحتاجه الـ request]

  ## Notes
  - [أي ملاحظات مهمة]
}
```

---

## الـ Docs في الـ UI

في Bruno، تاب **Docs** بيعرض:
- الـ Markdown بشكل جميل
- Headers، tables، code blocks
- Links قابلة للضغط

---

← [نظرة عامة](01-docs-overview.md) | [توثيق الـ Collection](03-collection-docs.md) →

</div>
