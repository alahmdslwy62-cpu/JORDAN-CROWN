# JORDAN CROWN — دليل النشر على Netlify

## المتطلبات
- حساب على Netlify (مجاني): https://netlify.com
- قاعدة بيانات PostgreSQL (مجانية): https://neon.tech أو https://supabase.com

---

## الخطوات

### 1. إنشاء قاعدة البيانات
1. افتح https://neon.tech وأنشئ حساباً مجانياً
2. أنشئ مشروعاً جديداً (New Project)
3. انسخ الـ Connection String (تبدأ بـ `postgres://...`)

### 2. رفع المشروع على Netlify
1. افتح https://app.netlify.com
2. اضغط "Add new site" → "Deploy manually"
3. أو اربط GitHub: اضغط "Import from Git" وارفع المجلد على GitHub أولاً

### 3. إعداد متغيرات البيئة
في Netlify → Site Settings → Environment Variables → أضف:
```
DATABASE_URL = postgres://username:password@hostname/dbname?sslmode=require
```

### 4. إعدادات البناء (تلقائية من netlify.toml)
- Build command: `npm run build`
- Publish directory: `dist`
- Functions directory: `netlify/functions`

---

## بعد النشر
- الموقع سيعمل مباشرة وسيُنشئ جداول قاعدة البيانات تلقائياً
- ادخل لوحة الإدارة من: `https://your-site.netlify.app/admin`
- كلمة المرور الافتراضية: `admin123`
- **غيّر كلمة المرور فوراً** من الإعدادات

---

## ملاحظات تقنية
- الـ API يعمل عبر Netlify Functions (serverless)
- قاعدة البيانات تُنشأ تلقائياً عند أول طلب
- جميع بيانات Replit المدخلة مسبقاً **لن تنتقل** — ستبدأ بقاعدة بيانات فارغة
