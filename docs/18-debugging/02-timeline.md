<div dir="rtl">

# Request Timeline

## إيه هو الـ Timeline؟

بعد كل request، Bruno بيعرض timeline بيوضح إزاي الوقت اتقسم:

```
DNS Lookup    ████ 12ms
TCP Connect   ██ 8ms
TLS/SSL       ████████ 45ms
Sending       █ 2ms
Waiting       ████████████████ 180ms  ← الـ TTFB
Receiving     ███ 15ms
─────────────────────────────
Total         262ms
```

---

## مكونات الـ Timeline

### DNS Lookup
وقت تحويل الـ domain name لـ IP address.
- **طبيعي:** 1-30ms
- **بطيء (>100ms):** مشكلة في الـ DNS server أو الـ network

### TCP Connect
وقت تأسيس الـ TCP connection.
- **طبيعي:** يساوي تقريباً الـ latency للسيرفر
- **بطيء:** مشكلة في الـ network أو الـ firewall

### TLS/SSL Handshake
بس في HTTPS requests.
- **طبيعي:** 20-100ms
- **بطيء:** certificate chain طويل أو مشكلة في الـ TLS config

### Sending
وقت إرسال الـ request body.
- **طبيعي جداً:** أقل من 5ms للـ small requests
- **بطيء:** upload bandwidth مشكلة أو body كبير جداً

### Waiting (TTFB - Time To First Byte)
الوقت من بعد الإرسال لحد ما السيرفر يرد أول byte.
- ده الـ metric الأهم لأداء الـ API
- **جيد:** أقل من 200ms
- **مقبول:** 200-500ms
- **بطيء:** أكثر من 500ms → مشكلة في السيرفر

### Receiving
وقت استلام الـ response body.
- **طبيعي:** سريع جداً لـ small responses
- **بطيء:** response body كبير جداً

---

## تشخيص المشاكل بالـ Timeline

### المشكلة: كل الـ requests بطيئة

```
DNS Lookup    ██████████████████████ 800ms  ← المشكلة هنا
TCP Connect   ██ 5ms
```

**السبب:** DNS server بطيء
**الحل:** غيّر DNS server أو استخدم IP مباشرةً في الـ testing

---

### المشكلة: الـ API بطيء لكن الـ infra تمام

```
DNS Lookup    █ 5ms
TCP Connect   █ 8ms
TLS/SSL       ██ 20ms
Waiting       ████████████████████ 2000ms  ← المشكلة هنا
```

**السبب:** الـ server processing بطيء
**الحل:** ده مشكلة في الـ backend code أو الـ database

---

### المشكلة: أول request بطيء، الباقي سريعة

```
Request 1:  DNS ████████ | TCP ██████ | ...  → 500ms
Request 2:  DNS ─ | TCP ─ | ...              → 80ms
```

**السبب:** طبيعي! الـ DNS و TCP بيتعمل cache.

---

## الـ Timeline مع الـ pre-request Scripts

لو عندك script بطيء، هيظهر في الوقت الكلي بس مش في الـ timeline نفسه.

```javascript
// pre-request script - slow script مثلاً
const start = Date.now();
// عملية بطيئة
const elapsed = Date.now() - start;
console.log(`Script took: ${elapsed}ms`);
```

---

← [Dev Tools](01-dev-tools.md) | [Troubleshooting](03-troubleshooting.md) →

</div>
