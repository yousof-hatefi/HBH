# HBH — شبیه‌ساز سیاه‌چالهٔ کر

شبیه‌ساز آفلاین، تک‌فایلی و دوزبانهٔ سیاه‌چالهٔ چرخان (متریک کر) که کاملاً در مرورگر و با WebGL2 اجرا می‌شود.

## فایل‌ها

| فایل | توضیح |
| --- | --- |
| [`black-hole_3.html`](black-hole_3.html) | نسخهٔ کامل شبیه‌ساز در یک فایل واحد و کاملاً آفلاین (بدون هیچ منبع اینترنتی) |
| [`black-hole-site_1.zip`](black-hole-site_1.zip) | نسخهٔ سه‌فایلی (`index.html`، `style.css`، `script.js`)؛ برای اجرا ابتدا از حالت فشرده خارجش کنید |
| [`picture/black-hole-studio.html`](picture/black-hole-studio.html) | استودیوی عکاسی سیاه‌چاله: نمای ثابت با رنگ جسم سیاه، پنج قاب آماده، تنظیم دما/نوردهی/لنز/چرخش و ذخیرهٔ PNG (دوزبانه، آفلاین) |

## اجرا

۱. `black-hole_3.html` را دانلود کنید و با Chrome یا Edge باز کنید؛ تمام.
۲. یا `black-hole-site_1.zip` را از حالت فشرده خارج کنید و `index.html` را باز کنید.
۳. برای استودیوی عکاسی، `picture/black-hole-studio.html` را باز کنید.

مرورگر باید WebGL2 را پشتیبانی کند (و برای عکس 4K کارت گرافیک و حافظهٔ کافی داشته باشد). همهٔ فایل‌ها آفلاین‌اند و هیچ درخواست شبکه‌ای ارسال نمی‌کنند.

## امکانات شبیه‌ساز

- **فیزیک کر:** مدار اجسام آزمایشی از ژئودزیک کامل کر در مختصات Kerr–Schild با انتگرال‌گیر RK4؛ دیسک نازک Page–Thorne با اثر دوپلر و انتقال به سرخ گرانشی؛ تصویر با ردیابی پرتوهای نور در فضا-زمان خمیده.
- **رابط دوزبانه:** فارسی راست‌به‌چپ و انگلیسی چپ‌به‌راست (زبان در `localStorage` ذخیره می‌شود).
- **اجسام و مدارها:** تا ۸ جسم آزمایشی با شعاع، سرعت اولیه، شیب مدار و جهت گردش قابل تنظیم؛ ۶ پریست آماده (فقط سیاه‌چاله، مدارهای دایره‌ای، آخرین مدار پایدار، کشیده‌شدن فضا، مدار گل‌برگی، سقوط آزاد) و حالت «سفارشی».
- **کنترل‌ها:** چرخش با کشیدن، زوم با چرخ ماوس یا دو انگشت، دابل‌کلیک برای بازگشت نما، Space برای اجرا/توقف، حالت سینمایی (چرخش خودکار و تمام‌صفحه) و راهنمای داخلی.
- **تصویر:** نور دیسک و اثر دوپلر، چرخش سیاه‌چاله، خروجی عکس 4K با صحنهٔ ثابت، مسیر اجسام و آسمان روی بافت مکعبی.
- **کیفیت:** خودکار / بالا / سبک (ذخیره در `bh.quality`، پشتیبانی از `#lite` در نشانی) با تنظیم خودکار رزولوشن.
- **یکاها:** G = c = M = 1؛ فاصلهٔ دوربین بر حسب rₛ = 2M، شعاع مدار اجسام بر حسب M و زمان بر حسب GM/c³.
- **تقریب‌ها:** بدون تابش برگشتی دیسک، بدون خودجاذبهٔ اجسام و بدون اثرهای کوانتومی؛ اجسام ذرات آزمایشی‌اند.

## استودیوی عکاسی

`picture/black-hole-studio.html` برای گرفتن عکس ثابت ساخته شده است: پنج نمای آماده، دمای رنگ جسم سیاه (۲۵۰۰ تا ۱۴۰۰۰ کلوین)، نوردهی، درخشش، چرخش، دوپلر، زاویهٔ لنز، کجی قاب، اندازه و کیفیت خروجی، گاز تازه و ذخیرهٔ PNG با رندر دقیق‌تر.

## English

**HBH** is an offline, single-file, bilingual (Persian/English) Kerr black-hole simulator running fully in the browser on WebGL2.

| File | Description |
| --- | --- |
| [`black-hole_3.html`](black-hole_3.html) | Complete simulator in one self-contained offline file |
| [`black-hole-site_1.zip`](black-hole-site_1.zip) | Three-file version (`index.html`, `style.css`, `script.js`); extract before opening |
| [`picture/black-hole-studio.html`](picture/black-hole-studio.html) | Black-hole photo studio: preset shots, true blackbody colour, exposure/glow/lens/roll controls and refined PNG export |

Open `black-hole_3.html` in Chrome or Edge (WebGL2 required) — or extract the zip and open `index.html`.

**Features:** Kerr geodesics for test-particle bodies (Kerr–Schild coordinates, RK4), Page–Thorne thin disk with Doppler and gravitational redshift, ray-traced lensing, up to 8 editable bodies, 6 presets, 4K still photo, cinema mode, auto/high/light quality, drag/zoom controls, built-in help, and an offline-only build with zero network requests.

**Units:** G = c = M = 1; camera distance in Schwarzschild radii (rₛ = 2M), body orbit radii in M, time in GM/c³. **Approximations:** no returning radiation, no self-gravity between bodies, no quantum effects.
