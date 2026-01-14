# قصة حياة بدر حسين علي الميدان - أبو ناصر 🌟

موقع قصة حياة عربي حديث وأنيق يحكي قصة ملهمة.

## 📁 بنية المشروع

```
ahmed-story/
│
├── index.html          # الصفحة الرئيسية
├── style.css           # ملف التنسيقات
├── script.js           # ملف الجافا سكريبت
├── images/             # مجلد الصور (26 صورة)
│   ├── photo1.jpg
│   ├── photo2.jpg
│   └── ... (photo3.jpg إلى photo26.jpg)
└── README.md           # هذا الملف
```

## 🖼️ إعداد الصور

1. ضع 26 صورة في مجلد `images/`
2. سمّ الصور من `photo1.jpg` إلى `photo26.jpg`
3. الصور المدعومة: JPG, PNG, WEBP
4. الحجم الموصى به: 800x800 بكسل أو أكبر

## 🚀 طرق الاستضافة

### 1️⃣ GitHub Pages (مجاني وسهل)

```bash
# إنشاء repository جديد على GitHub
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/username/ahmed-story.git
git push -u origin main

# فعّل GitHub Pages من Settings > Pages > Branch: main
```

الموقع سيكون: `https://username.github.io/ahmed-story`

### 2️⃣ Netlify (الأسهل - سحب وإفلات)

1. اذهب إلى [netlify.com](https://netlify.com)
2. اسحب وأفلت المجلد كاملاً
3. الموقع سيكون جاهزاً في ثوانٍ!

### 3️⃣ Vercel (احترافي وسريع)

```bash
# ثبّت Vercel CLI
npm i -g vercel

# انشر المشروع
vercel
```

### 4️⃣ Cloudflare Pages (سريع جداً)

1. اذهب إلى [pages.cloudflare.com](https://pages.cloudflare.com)
2. اربط GitHub repository
3. انشر تلقائياً

## 🎨 التخصيص

### تغيير الألوان

في `style.css`، عدّل المتغيرات:

```css
:root {
    --primary-dark: #0a0e27;      /* اللون الداكن الأساسي */
    --secondary-dark: #1a1d35;    /* اللون الداكن الثانوي */
    --accent-gold: #d4af37;       /* لون الذهبي */
    --accent-light: #f5f5f5;      /* لون فاتح */
}
```

### تغيير الخط

في `index.html`، استبدل رابط Google Fonts:

```html
<link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@300;400;500;700;900&display=swap" rel="stylesheet">
```

### إضافة صورة خلفية للـ Hero

في `style.css`، غيّر خلفية `.hero`:

```css
.hero {
    background: url('images/hero-bg.jpg') center/cover no-repeat;
}
```

## ✨ المميزات

- ✅ تصميم عربي RTL كامل
- ✅ متجاوب مع جميع الشاشات
- ✅ رسوم متحركة ناعمة
- ✅ معرض صور مع عارض بملء الشاشة
- ✅ تحميل ذكي للصور (Lazy Loading)
- ✅ تأثيرات تمرير احترافية
- ✅ بدون إطارات عمل - ملفات نقية
- ✅ خفيف وسريع التحميل

## 📱 التوافق

- ✅ Chrome / Edge
- ✅ Firefox
- ✅ Safari
- ✅ Mobile Browsers

## 🛠️ المتطلبات

- لا يوجد! فقط متصفح ويب
- لا حاجة لـ Node.js أو أي أدوات بناء

## 📝 ملاحظات

- تأكد من وجود 26 صورة في مجلد `images/`
- يمكنك تعديل المحتوى مباشرة في `index.html`
- جميع النصوص بالعربية
- التصميم مُحسّن للأداء

## 🎯 الاستخدام المحلي

ببساطة افتح `index.html` في المتصفح!

أو استخدم Python لخادم محلي:

```bash
# Python 3
python -m http.server 8000

# أو Python 2
python -m SimpleHTTPServer 8000
```

ثم اذهب إلى: `http://localhost:8000`

## 📞 الدعم

للمساعدة أو التعديلات، يمكنك:
- تعديل الملفات مباشرة
- الرجوع للتعليقات في الكود
- جميع الأكواد موثقة وواضحة

---

صُنع بـ ❤️ للحفاظ على القصص الملهمة

