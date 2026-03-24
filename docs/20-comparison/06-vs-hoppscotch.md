<div dir="rtl">

# Bruno vs Hoppscotch

## Hoppscotch إيه؟

Hoppscotch (اتعرف قبل كده بـ Postwoman) هو web-based API client مفتوح المصدر. بيشتغل في المتصفح أو self-hosted.

---

## الفرق الأساسي

Bruno = Desktop app | Hoppscotch = Web app

---

## مقارنة

### الـ Platform

| | Bruno | Hoppscotch |
|--|-------|-----------|
| نوع الـ app | Desktop (Electron) | Web / PWA |
| التثبيت | محتاج install | No install (web) |
| Offline | ✅ كامل | محدود (PWA) |
| Self-hosted | Git | Docker container |
| Mobile | ❌ | ✅ (web) |

### الميزات

| | Bruno | Hoppscotch |
|--|-------|-----------|
| REST | ✅ | ✅ |
| GraphQL | ✅ | ✅ |
| WebSocket | ✅ | ✅ |
| gRPC | ✅ | ✅ |
| SOAP | ✅ | محدود |
| Scripting | ✅ | محدود |
| Git integration | ✅ native | ❌ |
| CI/CD CLI | ✅ `bru run` | ❌ |

### الـ Collaboration

| | Bruno | Hoppscotch |
|--|-------|-----------|
| Team sharing | Git (مجاني) | Hoppscotch Teams ($) |
| Self-hosted teams | ✅ Git | ✅ Docker |
| Code review | ✅ | ❌ |

---

## متى تختار Hoppscotch؟

- بتشتغل على device مش عندك admin access عليه
- محتاج تشارك request مع حد بسرعة (بدون install)
- بتفضل web-based tools
- الـ mobile access مهم

## متى تختار Bruno؟

- بتشتغل يومياً على API development
- محتاج CI/CD integration
- Git workflow أساسي عندك
- Offline work ضروري

---

## Self-Hosted مقارنة

**Hoppscotch self-hosted:**
```bash
docker compose up -d
# بيشغّل: web app + database + API server
```

**Bruno self-hosted:**
```bash
# Bruno نفسه local. المشاركة عبر Git:
git remote add origin https://git.company.internal/collection.git
# مفيش servers إضافية تحتاجها
```

Bruno أبسط بكتير للـ self-hosting - مجرد Git repo.

---

← [Bruno vs Insomnia](05-vs-insomnia.md) | [مصفوفة المقارنة](07-comparison-matrix.md) →

</div>
