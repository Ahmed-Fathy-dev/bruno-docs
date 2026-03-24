<div dir="rtl">

# سجل الطلبات

> 🟢 مبتدئ

---

## إيه هو الـ Request History؟

كل مرة بتبعت request، Bruno بيحفظ **سجل** فيه:
- الـ request اللي اتبعت (URL, method, headers, body)
- الـ response اللي رجع (status, body, time)
- التوقيت

---

## الاستخدام

### مفيد في:
- **مقارنة responses** - الـ response اتغير عن المرة اللي فاتت؟
- **التصحيح** - إيه اللي بعتته بالظبط وإيه اللي رجع
- **الرجوع لطلب قديم** - بعتت request قبل كده ومش فاكر إيه

### من الواجهة:
- في الـ Response panel هتلاقي الـ history
- تقدر تنقل بين الـ responses السابقة

---

## ملاحظة

الـ history بيتحفظ **محلياً** ومش بيتحفظ في ملفات الـ `.bru`. يعني مش بيتعمله git commit ومش بيتشاف في الـ pull request.

---

← [الـ Cookies](./08-cookies.md) | [توليد الكود](./10-code-generator.md) →

</div>
