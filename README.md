# داشبورد آنلاین کنترل صورت‌وضعیت‌های EPC (GitHub Pages + Google Sheets)

این بسته شامل تمام فایل‌های مورد نیاز برای راه‌اندازی رایگان داشبورد آنلاین روی **GitHub Pages** بدون نیاز به ویرایش هیچ فایل کدی است.

## محتویات بسته
- `index.html`: فایل کامل و مستقل داشبورد (پشتیبانی سه‌ارزی EUR / USD / IRR، نمودارهای S-Curve و Drill-Down، بخش Change Order دوگانه، خروجی چاپی تمیز و پنل اتصال مستقیم به Google Sheets داخل خود داشبورد).
- `.nojekyll`: جلوگیری از پردازش اضافه توسط Jekyll در GitHub Pages.

## مراحل انتشار روی GitHub Pages
1. در GitHub یک مخزن (Repository) جدید بسازید (مثلاً `epc-ipc-dashboard`) و حالت آن را روی **Public** بگذارید.
2. فایل‌های `index.html`، `.nojekyll` و `README.md` را در شاخه اصلی (`main`) آپلود و Commit کنید.
3. وارد تب **Settings → Pages** مخزن شوید، شاخه را روی `main` و پوشه را روی `/ (root)` قرار داده و **Save** کنید.
4. پس از حدود ۱ دقیقه، آدرس آنلاین داشبورد شما فعال می‌شود.

## اتصال زنده به Google Sheets (مستقیماً از داخل داشبورد)
1. فایل اکسل قالب (`EPC_IPC_Control_Template-v4.xlsx`) را در Google Sheets باز کنید.
2. از منوی بالا به مسیر `File → Share → Publish to web` بروید.
3. برای هر یک از شیت‌های `Client_IPCs`، `Subcontractor_IPCs` و `Settings` فرمت **Comma-separated values (.csv)** را انتخاب و **Publish** کنید.
4. در داشبورد آنلاین خود وارد تب **«مدیریت داده‌ها و Google Sheets»** شوید (یا روی دکمه **«🔄 همگام‌سازی گوگل‌شیت»** در نوار بالا کلیک کنید)، لینک‌های CSV را در کادرهای مربوطه جای‌گذاری کرده و روی **«💾 ذخیره و همگام‌سازی فوری»** کلیک کنید.
