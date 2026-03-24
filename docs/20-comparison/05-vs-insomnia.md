<div dir="rtl">

# Bruno vs Insomnia

## Insomnia إيه؟

Insomnia كانت أداة مشهورة ومحبوبة كبديل Postman. Kong (الشركة) اشترتها في 2019. في 2023، غيّروا الـ business model وخلّوا كتير من الـ features محتاجة cloud account، وده سبّب جدل كبير وكتير من المستخدمين هربوا لـ Bruno.

---

## مقارنة

### الـ History

| | Bruno | Insomnia |
|--|-------|---------|
| بدأ | 2022 | 2016 |
| المطور | Anoop M D | Kong Inc |
| الـ ownership | مجتمع / مفتوح | شركة (Kong) |
| الـ controversy | لا | 2023 (forced cloud) |

### الميزات

| | Bruno | Insomnia |
|--|-------|---------|
| REST | ✅ | ✅ |
| GraphQL | ✅ | ✅ |
| gRPC | ✅ | ✅ |
| WebSocket | ✅ | ✅ |
| SOAP | ✅ | محدود |
| Scripting | ✅ | ✅ |
| Plugins | ✅ | ✅ |

### التخزين والـ Privacy

| | Bruno | Insomnia |
|--|-------|---------|
| Local storage | ✅ | اتغير في 2023 |
| Cloud sync | اختياري | كان إجباري (اتراجعوا بعدين) |
| بدون account | ✅ | ✅ (بعد الـ backlash) |
| Git native | ✅ | ❌ |

---

## الهجرة من Insomnia

```
Insomnia → Bruno:
1. Insomnia: Application → Export Data
2. Bruno: Import → Insomnia v4 Collection
3. Bruno بيحول تلقائياً
```

**إيه اللي بيتحول:**
- ✅ الـ requests (method, URL, headers, body)
- ✅ الـ environments
- ✅ الـ folders structure
- ⚠️ الـ scripts (ممكن تحتاج review)
- ❌ الـ plugins المخصصة

---

## ليه كتير اختاروا Bruno بعد أزمة Insomnia 2023؟

في سبتمبر 2023، Insomnia أعلنت إن كل الـ users لازم يعملوا account وتوافق على cloud sync. ده سبّب:

1. **Privacy concerns**: البيانات بتروح للـ cloud
2. **No offline**: مش ممكن تشغل بدون internet
3. **Vendor lock-in**: بيانات مش عندك

Bruno كان الحل الأوضح: local-first، Git-native، مفيش cloud required.

---

## الوضع الحالي

Insomnia راجعت بعض القرارات بعد الـ backlash، لكن الثقة اتكسرت. الـ community بتحت نحو open-source alternatives.

---

← [Bruno vs Swagger](04-vs-swagger.md) | [Bruno vs Hoppscotch](06-vs-hoppscotch.md) →

</div>
