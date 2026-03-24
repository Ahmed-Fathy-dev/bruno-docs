<div dir="rtl">

# Bru vs YAML

## Bruno 3.0+ و YAML Support

من Bruno 3.0، بدأ Bruno يدعم صيغة YAML للـ collection.bru وللـ environments. الـ `.bru` request files لسه نفسها.

---

## collection.bru: Bru vs YAML

### صيغة Bru (الكلاسيكية)
```
meta {
  name: My Collection
  type: collection
  version: 1
}

vars {
  apiVersion: v2
  baseUrl: https://api.example.com
}
```

### صيغة YAML (Bruno 3.0+)
```yaml
meta:
  name: My Collection
  type: collection
  version: 1

vars:
  apiVersion: v2
  baseUrl: https://api.example.com
```

---

## مقارنة الصيغتين

| | Bru | YAML |
|--|-----|------|
| سهولة القراءة | عالية | عالية |
| منتشر في المشاريع الحالية | ✅ | Bruno 3.0+ |
| مألوف للمطورين | متوسط | عالي (YAML شائع) |
| Git-friendly | ✅ | ✅ |
| دعم التعليقات | ✅ | ✅ |

---

## الـ Request Files: مش اتغيرت

الـ `.bru` request files لسه نفس الصيغة في Bruno 3.0+. التغيير الأساسي في الـ collection metadata فقط.

---

## متى تستخدم إيه؟

**استخدم `.bru` الكلاسيكية لو:**
- مشروع موجود بالفعل
- الفريق متعود عليها
- Bruno 2.x

**استخدم YAML لو:**
- مشروع جديد على Bruno 3.0+
- الفريق متعود على YAML
- عندك infrastructure كلها YAML (Kubernetes, Docker Compose)

---

## خلاصة فصل لغة Bru

- **لغة Bru** مصممة خصيصاً لـ API requests
- أبسط وأوضح من JSON في الـ Git diffs
- كل tag له معنى واضح في الـ API request context
- الـ `~` prefix بيعطّل أي field مؤقتاً
- الـ `docs` tag بيخلي الـ collection self-documented

---

← [Bru Tags](03-bru-tags.md) | [الفصل 13 - CLI](../13-cli/README.md) →

</div>
