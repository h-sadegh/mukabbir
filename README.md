# مکبّر — mukabbir.sedaqh.ir

لندینگ پیج معرفی اپلیکیشن **مکبّر** 🎙️

سایت استاتیک (HTML/CSS/JS خالص) — میزبانی روی **GitHub Pages** با دامنه اختصاصی `mukabbir.sedaqh.ir`

## ساختار

```
mukabbir/
├── index.html   ← کل سایت (تک‌فایل، بدون build)
└── CNAME        ← دامنه اختصاصی GitHub Pages
```

## نحوه دیپلوی

1. ساخت ریپو در GitHub و push این پوشه
2. فعال‌کردن Pages از Settings → Pages (شاخه `main` / پوشه `/ (root)`)
3. Custom domain: `mukabbir.sedaqh.ir`
4. در Cloudflare: رکورد `CNAME` برای `mukabbir` → `h-sadegh.github.io` (DNS only)
