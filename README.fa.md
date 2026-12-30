<div dir="rtl" align="right">

# SkinVec — پلتفرم ماژولار درموسکوپی چندطیفی، هوش مصنوعی واقعی Edge و پایش سطح سلولی

<div align="center" dir="ltr">

<!-- WATCHTOWER_2026_BRAND -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/skinvec-logo-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/skinvec-logo-light.svg" />
  <img alt="SkinVec — 2026 Semantic Architectural Logotype" src="./assets/skinvec-logo-dark.svg" width="540" />
</picture>
<br />
<img src="./assets/images/hero_station.jpg" width="100%" alt="SkinVec — Modular Multi-Spectral Edge-AI Dermatology Station" />
<br />


<p>
  <a href="README.md"><img src="https://img.shields.io/badge/LANG-ENGLISH-38BDF8?style=for-the-badge&labelColor=161B22" alt="English README" /></a>
  <a href="README.fa.md"><img src="https://img.shields.io/badge/مستندات_فارسی-فعال-00FFCC?style=for-the-badge&labelColor=161B22" alt="مستندات فارسی" /></a>
  <a href="assets/video/SkinVec_Overview.mp4"><img src="https://img.shields.io/badge/HD_VIDEO-تماشای_ویدیو-FFB84D?style=for-the-badge&labelColor=161B22" alt="تماشای ویدیوی معرفی HD" /></a>
</p>

<!-- کادر طلایی رکورد جهانی ISIC 2020 -->
<p>
  <img src="assets/diagrams/isic2020_gold_record_banner.svg" width="100%" alt="رکورد جهانی ISIC 2020 — بالاترین عملکرد شبکه ResNet" />
</p>

<!-- پخش مستقیم پیش‌نمایش ویدیوی معرفی -->
<a href="assets/video/SkinVec_Overview.mp4" title="برای تماشای نسخه کامل HD با صدا کلیک کنید">
  <img src="assets/video/skinvec_preview.webp" width="100%" alt="پیش‌نمایش متحرک ویدیوی معرفی SkinVec" />
</a>

<p>
  <sub>▲ <strong>پیش‌نمایش زنده معرفی پلتفرم</strong> — <a href="assets/video/SkinVec_Overview.mp4"><strong>تماشا و دانلود ویدیوی کامل HD (با صدا) ↗</strong></a></sub>
</p>

</div>

---

## معرفی کلی پروژه

**SkinVec** یک پلتفرم یکپارچه تصویربرداری پوستی، پردازش **هوش مصنوعی واقعی در لبه (Clinic-Side Real-Time Edge AI)** و پایش روند درمان تا سطح مسیرهای سلولی است. این سامانه بر پایه مدل اختصاصی **ResNet** توسعه یافته که **رکورد جهانی بنچمارک ISIC 2020** را پشت سر گذاشته و اکنون در حال گسترش به طیف وسیعی از بیماری‌های پوستی (تومورال، التهابی، عفونی و پیگمانتاسیون) روی انواع تیپ‌های پوستی است.

دلیل اصلی خطای بسیاری از مدل‌های هوش مصنوعی پوست در کلینیک‌های واقعی، ضعف شبکه عصبی نیست؛ بلکه **نورپردازی ناپایدار، بازتاب براق سطح پوست، تغییر فاصله دوربین و تغییر تعادل رنگ بین ویزیت‌ها** است. **SkinVec** این چالش را از سخت‌افزار تا سطح سلولی به‌صورت کامل حل می‌کند:

1. **سخت‌افزار رومیزی ماژولار با دوربین مگنتی جداشونده:** پایه رومیزی سنگین و بازوی مفصلی با پد کالیبراسیون رنگ و مقیاس که دوربین آن تنها با یک دست از طریق رینگ مگنتی و پین‌های طلایی (Pogo Pins) جدا شده و به یک درموسکوپ دستی دقیق تبدیل می‌شود.
2. **تصویربرداری هم‌زمان ۳-مودالیتی (Tri-Modal Burst):** در هر کلیک و در کمتر از ۳۵۰ میلی‌ثانیه، سه تصویر هم‌تراز شامل **نور سفید غیرپلاریزه (بافت سطحی)**، **نور پلاریزه متقاطع (عروق و پیگمنت زیرسطحی درم)** و **فرابنفش ۳۶۵ نانومتر (فلورسانس بافتی)** ثبت می‌شود.
3. **موتور واقعی Edge در کلینیک:** کنترل کیفیت اپتیکی آنی (وضوح، حذف بازتاب، هم‌ترازی)، کالیبراسیون خودکار رنگ و مقیاس، و استنتاج محلی زیر ۱۰۰ میلی‌ثانیه — بدون نیاز به خروج تصاویر خام بیمار از کلینیک.
4. **فضای برداری طولی (`SkinVec`) و پل به Google CellGemma:** اندازه‌گیری کمّی سرعت بهبودی (`Healing Velocity`) نسبت به پوست سالم همان بیمار در طول جلسات درمان، و اتصال آن به مدل بیولوژیک **Google CellGemma (`google/cellgemma-e4b`)** برای مدل‌سازی محاسباتی واکنش مسیرهای سلولی و شناسایی زودهنگام موارد عدم پاسخ به درمان.

> **یادداشت مالکیت فکری (IP Protection):** این مخزن یک **ویترین فنی و علمی نمایشی** است. نقشه‌های دقیق CAD ساخت، ابعاد و تلرانس‌های کارگاهی، لیست BOM، وزن‌های آموزش‌دیده شبکه عصبی، جزئیات معماری/آموزش و منطق داخلی تصمیم‌گیری مدل جهت حفاظت از مالکیت فکری به‌صورت محرمانه نگهداری می‌شوند.

---

## ۱. جزئیات معماری سخت‌افزار و نماهای انفجاری

### فیزیک اپتیک ۳-مودالیتی، پلاریزاسیون متقاطع و مکانیزم داک مگنتی
<div align="center">
  <img src="assets/diagrams/hardware_optical_stack_detail.svg" width="100%" alt="جزئیات معماری اپتیکی و سخت‌افزاری SkinVec" />
</div>

### رندرهای انفجاری زیرمجموعه‌های مکانیکی و اپتیکی
| نمای انفجاری کامل ایستگاه رومیزی، بازوی مفصلی و دوربین | نمای انفجاری ماکروی ۸-لایه هد اپتیکی و پلاریزه |
| :---: | :---: |
| ![انفجاری کامل ایستگاه](assets/images/exploded_full_station.jpg) | ![انفجاری هد اپتیکی](assets/images/exploded_optical_head.jpg) |

<div align="center">
  <img src="assets/images/exploded_handheld_core.jpg" width="76%" alt="نمای انفجاری لایه‌های داخلی دوربین دستی SkinVec" />
</div>

---

## ۲. جزئیات معماری نرم‌افزار، Edge واقعی و داشبورد پزشکی

### نمای دقیق محیط نرم‌افزاری کلینیکی و تله‌متری Edge + CellGemma
<div align="center">
  <img src="assets/diagrams/software_dashboard_and_edge_detail.svg" width="100%" alt="داشبورد نرم‌افزاری کلینیکی و تله‌متری Edge و CellGemma" />
</div>

### معماری سرتاسری سامانه (از اپتیک لبه تا پل سلولی)
<div align="center">
  <img src="assets/diagrams/skinvec_system_overview.svg" width="100%" alt="معماری سرتاسری SkinVec" />
</div>

---

## ۳. شبیه‌سازی آزمایشگاهی و نماهای چندزاویه دستگاه

| شبیه‌سازی آزمایشگاهی ۳-مودالیتی نوری | میز آزمایشگاه Edge AI و داشبورد CellGemma |
| :---: | :---: |
| ![شبیه‌سازی ۳-مودالیتی](assets/images/lab_multispectral_sim.jpg) | ![شبیه‌سازی میز آزمایشگاه](assets/images/lab_edge_workstation.jpg) |

| نمای روبرو (چفت‌شده روی پایه) | نیم‌رخ (جداسازی مگنتی) | کاربرد کلینیکی دستی |
| :---: | :---: | :---: |
| ![نمای روبرو](assets/images/angle_front.jpg) | ![نمای نیم‌رخ](assets/images/angle_side.jpg) | ![کاربرد کلینیکی](assets/images/clinical_handheld.jpg) |

---

## ۴. فهرست مستندات تخصصی فارسی

- [معماری واقعی Edge بالینی، کنترل کیفیت و حریم خصوصی (`docs/fa/EDGE_ARCHITECTURE_FA.md`)](docs/fa/EDGE_ARCHITECTURE_FA.md)
- [سخت‌افزار ماژولار، داک مگنتی و علم اپتیک ۳-مودالیتی (`docs/fa/OPTICS_AND_HARDWARE_FA.md`)](docs/fa/OPTICS_AND_HARDWARE_FA.md)
- [رکورد جهانی ISIC 2020، فضای برداری SkinVec و پل اتصال به Google CellGemma (`docs/fa/CELLGEMMA_AND_AI_FA.md`)](docs/fa/CELLGEMMA_AND_AI_FA.md)

---

## ایمنی بالینی و ارتباط
**SkinVec** به عنوان یک سامانه پژوهشی و پشتیبان تصمیم‌گیری کمّی برای متخصصان پوست طراحی شده است؛ تمامی تصمیمات تشخیصی و درمانی منحصراً بر عهده پزشک متخصص بوده و تحلیل‌های سلولی CellGemma ماهیت **مدل‌سازی محاسباتی (In-Silico)** داشته و جایگزین بیوپسی یا پاتولوژی نیستند.

*© 2026 عرشیا سیدجلیلی / پروژه SkinVec — تمامی حقوق محفوظ است.*

</div>
