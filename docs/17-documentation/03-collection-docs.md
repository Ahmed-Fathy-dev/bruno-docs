<div dir="rtl">

# توثيق الـ Collection

## الـ collection.bru كـ README

كل collection في Bruno عندها ملف `collection.bru` في الـ root. ده المكان الصح لتوثيق الـ collection ككلها.

```
meta {
  name: Company API
}

docs {
  # Company API Collection

  الـ collection دي بتغطي كل endpoints الـ Company API.
  بتستخدم REST مع JSON.

  ## المتطلبات
  - Bruno v1.x أو أحدث
  - حساب على company.dev للـ API key
  - بيئة (environment) مناسبة للشغل عليها

  ## البيئات المتاحة
  | البيئة | الاستخدام |
  |--------|-----------|
  | development | للتطوير المحلي |
  | staging | للاختبار قبل الـ release |
  | production | للـ production فقط |

  ## هيكل الـ Collection
  - **auth/** - تسجيل الدخول والحصول على tokens
  - **users/** - إدارة المستخدمين
  - **orders/** - إدارة الطلبات
  - **products/** - كتالوج المنتجات
  - **tests/** - test scenarios كاملة

  ## إزاي تبدأ
  1. افتح Bruno
  2. افتح الـ collection دي
  3. اختار بيئة `development`
  4. شغّل `auth/Login` الأول لتحديث الـ token
  5. بعد كده أي request تاني هيشتغل تمام

  ## الـ Authentication
  كل الـ requests (ماعدا /health وlogin) محتاجة Bearer token.
  الـ token بيتحدث تلقائياً من الـ pre-request script.

  ## روابط مفيدة
  - API Documentation: https://docs.company.dev
  - Changelog: https://changelog.company.dev
  - Support: api-support@company.dev
}
```

---

## توثيق الـ Folders

كل folder في الـ collection ممكن يكون عنده `folder.bru`:

```
# orders/folder.bru

meta {
  name: Orders
}

docs {
  # Orders API

  بيتعامل مع كل عمليات الطلبات.

  ## الـ Endpoints
  | Method | Path | الوظيفة |
  |--------|------|---------|
  | POST | /orders | إنشاء طلب جديد |
  | GET | /orders | قائمة الطلبات |
  | GET | /orders/:id | تفاصيل طلب |
  | PATCH | /orders/:id/status | تحديث الحالة |
  | DELETE | /orders/:id | إلغاء الطلب |

  ## Business Rules
  - الطلب مش ممكن يتلغى بعد الشحن
  - الـ total بيتحسب تلقائياً من الـ items
  - الـ VAT 15% بيتضاف تلقائياً
}
```

---

## README.md للـ Repo

لو الـ collection محفوظة في Git، ضيف `README.md` في الـ root:

```markdown
# Company API Collection

Bruno collection for the Company API.

## Quick Start

1. Install [Bruno](https://www.usebruno.com/)
2. Clone this repo
3. Open the collection in Bruno
4. Select `development` environment
5. Run `auth/Login` first

## Structure

```
company-api/
├── auth/           # Authentication
├── users/          # User management
├── orders/         # Order management
├── products/       # Product catalog
├── tests/          # Test scenarios
└── environments/   # Environment configs
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

MIT
```

---

← [توثيق الـ Request](02-request-docs.md) | [توليد الـ Docs تلقائياً](04-auto-generate-docs.md) →

</div>
