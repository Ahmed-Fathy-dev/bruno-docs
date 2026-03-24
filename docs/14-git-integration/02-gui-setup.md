<div dir="rtl">

# إعداد Git مع Bruno

## الطريقة الأساسية: Git CLI

Bruno مش محتاج إعداد خاص للـ Git. لما بتفتح collection في Bruno، وده folder على جهازك، بس كمّل مع Git كالمعتاد.

### خطوات البداية

```bash
# 1. أنشئ collection جديدة في Bruno
# Bruno بيعمل الملفات في المجلد اللي اخترته

# 2. ابدأ Git repository
cd /path/to/my-collection
git init

# 3. أضف .gitignore
cat > .gitignore << EOF
.env
*.env
.env.local
node_modules/
EOF

# 4. أول commit
git add .
git commit -m "feat: initialize Bruno API collection"

# 5. ارفع على GitHub/GitLab
git remote add origin https://github.com/your-org/api-collection.git
git push -u origin main
```

---

## .gitignore للـ Bruno Collections

```gitignore
# Secrets - never commit these
.env
.env.local
.env.*.local
*.env

# OS files
.DS_Store
Thumbs.db

# Node modules (لو عندك package.json للـ external libraries)
node_modules/
package-lock.json

# Bruno cache
.bruno/
```

---

## Git GUI داخل Bruno (Pro Feature)

لو عندك Bruno Pro، في الـ collection panel هتلاقي Git icon:

### الميزات المجانية
- **Init**: تهيئة Git repo من داخل Bruno
- **View Diffs**: مشاهدة التغييرات قبل الـ commit
- **Check for Updates**: مقارنة مع الـ remote
- **Pull**: سحب آخر تعديلات
- **Clone**: استنساخ collection من URL

### الميزات Pro
- **Commit**: عمل commit من داخل Bruno
- **Push**: رفع التغييرات
- **Branch management**: إنشاء وتبديل branches
- **Merge conflict resolution**: حل التعارضات بـ visual tool

---

## Clone Collection موجودة

```bash
# طريقة CLI
git clone https://github.com/your-org/api-collection.git
# ثم افتح المجلد في Bruno: File → Open Collection
```

أو من Bruno UI (Pro):
1. افتح Bruno
2. اضغط **Clone Collection**
3. ادخل الـ repository URL
4. اختار المجلد

---

## إعداد SSH Keys (موصى بيه)

بدل username/password:

```bash
# توليد SSH key
ssh-keygen -t ed25519 -C "your-email@example.com"

# إضافة الـ public key على GitHub
cat ~/.ssh/id_ed25519.pub
# انسخ الناتج وضيفه في GitHub → Settings → SSH Keys

# اختبر الاتصال
ssh -T git@github.com
```

---

← [نظرة عامة](01-git-overview.md) | [Collaboration Workflow](03-collaboration-workflow.md) →

</div>
