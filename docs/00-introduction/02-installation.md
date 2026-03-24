<div dir="rtl">

# التثبيت

> 🟢 مبتدئ

---

## تحميل Bruno Desktop

### الطريقة الأولى: من الموقع الرسمي

1. روح على [usebruno.com/downloads](https://www.usebruno.com/downloads)
2. اختار نظام التشغيل بتاعك:

| النظام | الصيغة |
|--------|--------|
| **Windows** | `.exe` installer أو `.msi` |
| **macOS** | `.dmg` (Intel و Apple Silicon) |
| **Linux** | `.deb` / `.rpm` / `.AppImage` / `.snap` |

3. ثبت البرنامج زي أي برنامج عادي
4. افتحه - مش هيطلب منك تسجيل دخول أو تعمل حساب!

### الطريقة التانية: مدير الحزم

<div dir="ltr">

**Windows (Chocolatey):**
```bash
choco install bruno
```

**Windows (Scoop):**
```bash
scoop bucket add extras
scoop install bruno
```

**macOS (Homebrew):**
```bash
brew install --cask bruno
```

**Linux (Snap):**
```bash
snap install bruno
```

**Linux (apt - Debian/Ubuntu):**
```bash
sudo mkdir -p /etc/apt/keyrings
sudo gpg --no-default-keyring --keyring /etc/apt/keyrings/bruno.gpg --keyserver keyserver.ubuntu.com --recv-keys 9FA6017ECABE0266
echo "deb [signed-by=/etc/apt/keyrings/bruno.gpg] http://debian.usebruno.com/ bruno stable" | sudo tee /etc/apt/sources.list.d/bruno.list
sudo apt update
sudo apt install bruno
```

</div>

---

## تثبيت Bruno CLI

الـ CLI بتحتاجه لو عايز تشغّل الـ collections من الـ terminal أو في CI/CD pipelines.

<div dir="ltr">

```bash
npm install -g @usebruno/cli
```

</div>

تأكد إنه اتثبت:

<div dir="ltr">

```bash
bru --version
```

</div>

> 💡 **ملاحظة:** محتاج Node.js مثبت على جهازك عشان الـ CLI يشتغل. حمّله من [nodejs.org](https://nodejs.org).

---

## أول تشغيل

لما تفتح Bruno لأول مرة هتلاقي:
- شاشة ترحيب بسيطة
- مفيش login أو sign up
- مفيش cloud sync
- جاهز تشتغل فوراً!

---

## تحديث Bruno

Bruno بيبلّغك لما يكون فيه تحديث جديد. التحديث بيكون:
- **Desktop:** حمّل النسخة الجديدة من الموقع أو من مدير الحزم
- **CLI:** `npm update -g @usebruno/cli`

---

← [إيه هو Bruno](./01-what-is-bruno.md) | [واجهة المستخدم](./03-ui-overview.md) →

</div>
