# نمونه پیاده‌سازی رابط کاربری Orateb

این پروژه یک نمونه پیاده‌سازی از طراحی ارائه‌شده در Figma است که با هدف نمایش توانمندی در تبدیل UI به HTML/CSS و رعایت ساختار حرفه‌ای پروژه ایجاد شده است.

---

## 🎯 هدف پروژه

- پیاده‌سازی بخش‌های اصلی صفحه (Header، Hero، Products)
- جداسازی هر بخش به صورت Component مستقل
- افزایش خوانایی و قابلیت نگهداری کد
- تحویل خروجی نهایی به صورت HTML/CSS استاتیک

---

## 🧩 ساختار پروژه

```text
orateb-ui/
│
├── src/
│   ├── master-index.html
│   ├── components/
│   │   ├── header.html
│   │   ├── hero.html
│   │   └── products.html
│   └── assets/
│       ├── css/style.css
│       └── images/
│           ├── Logo/logo-orateb.png
│           ├── Products/
│           │   ├── p1.png
│           │   ├── p2.png
│           │   ├── p3.png
│           │   └── p4.png
│           └── model.png
├── index.html
└── assets/
├── css/style.css
└── images/
│   ├── Logo/logo-orateb.png
│   ├── Products/
│   │   ├── p1.png
│   │   ├── p2.png
│   │   ├── p3.png
│   │   └── p4.png
│   └── model.png
