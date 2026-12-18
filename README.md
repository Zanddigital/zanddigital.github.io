# ZAND DIGITAL — PS4 Host

سایت اختصاصی فروشگاه زند دیجیتال برای انتخاب میزبان پلی‌استیشن ۴.

آدرس اصلی سایت: https://zanddigital.github.io/

## ساختار لانچر اختصاصی
صفحه اصلی و انتخاب فریمور متعلق به ZAND DIGITAL است. هر انتخاب ابتدا به صفحه راه‌انداز داخلی همین دامنه می‌رود و سپس میزبان سازگار را در سطح اصلی مرورگر باز می‌کند؛ عمداً از iframe استفاده نشده تا رفتارهای وابسته به top-level و کش مرورگر PS4 مختل نشوند. موتورهای اجرای هر فریمور از پروژه‌های بالادستیِ مشخص‌شده در workflow ساخته و در دامنه خودمان میزبانی می‌شوند؛ بنابراین رابط و میزبانی مستقل‌اند، اما همه کدهای exploit به‌صورت اختصاصی از صفر نوشته نشده‌اند.

## انتشار
با هر push به شاخه `main`، GitHub Actions سایت و میزبان‌های هم‌دامنه را ساخته و روی GitHub Pages منتشر می‌کند.

## میزبان‌ها
- میزبان‌های PS4 AIO در مسیر `ps4aio/`.
- میزبان Afterglow در مسیر `afterglow/`.
- میزبان یکپارچه GoldHEN در مسیر `g2all/`.

برای استفاده آفلاین، ابتدا هر میزبان را با اتصال اینترنت روی همان کنسول باز کنید و تا تکمیل کش صبر کنید؛ سپس حالت آفلاین را جداگانه آزمایش کنید. باز شدن صفحه به‌تنهایی موفقیت اجرای آفلاین را ثابت نمی‌کند.

## برند
**فروشگاه زند دیجیتال | ZAND DIGITAL**  
سنندج، خیابان فردوسی، پشت پاساژ آشنا، پاساژ خالص، طبقه بالا، واحد ۴۱  
تلفن: 09187839530  
Instagram: zand_digital


نسخه پوسته با استایل درون‌صفحه‌ای برای سازگاری مرورگرهای کنسول منتشر می‌شود.


آخرین آماده‌سازی تست سخت‌افزاری: پوسته آفلاین، مسیرهای مستقل و کنترل سازگاری GoldHEN به‌روزرسانی شدند.

<!-- Trigger Pages deployment after canonical repository rename. -->

<!-- Refresh deployment from latest ZAND host source. -->

<!-- Refresh published ZAND host after Persian info-screen update. -->

<!-- Republish corrected firmware 5.00-14.02 offline USB notice. -->

<!-- Republish updated ZAND host branding and footer wording. -->


<!-- Refresh root GitHub Pages from canonical ZAND host source on 2026-12-18. -->
