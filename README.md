# Icons CDN

مخزن اختصاصی و متمرکز آیکون‌ها برای استفاده در فرانت‌اند با CDN.

## 🔗 CDN Base URL
```text
https://cdn.jsdelivr.net/gh/MHK-prog/icons@main/
```

## 💻 نحوه استفاده در جاوااسکریپت (Quick Usage)

```javascript
const ICON_BASE = 'https://cdn.jsdelivr.net/gh/MHK-prog/icons@main/';
const getIcon = (name) => `${ICON_BASE}${name}.svg`;

// مثال:
// <img src="${getIcon('home')}" width="24" height="24" alt="home">
```

## 📦 لیست آیکون‌های موجود (Icons List)
> فرمت همه فایل‌ها SVG است و مستقیماً با نام فایل صدا زده می‌شوند:

- `home.svg`
- `settings.svg`
- `search.svg`
- `user.svg`
- `pushup.svg`
- `fire.svg`
*(اسم آیکون‌های واقعی پوشه‌ت رو اینجا لیست کن)*

## ⚠️ نکات مهم برای هوش مصنوعی و توسعه‌دهنده
1. از لینک خام `raw.githubusercontent` استفاده نشود؛ فقط از لینک CDN بالا استفاده شود.
2. نام فایل‌ها حساس به حروف بزرگ و کوچک (Case-sensitive) هستند.
3. در فرانت‌اند برای دکمه‌ها و بخش‌های مختلف، ترجیحاً فقط از آیکون به همراه متن کوتاه (حداکثر ۱ یا ۲ کلمه) استفاده شود.
