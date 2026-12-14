<p align="center">
  <a href="README.md">English</a> · <strong>فارسی</strong>
</p>

<div dir="rtl">

# پاسخنامه‌ی ترمودینامیک — سیرز و سالینجر

<div align="center">
  <img src="main-page.png" alt="Thermodynamics Solution Manual" width="900"/>
</div>

<p align="center">
  <strong>پاسخنامه‌ی تشریحی مسائل کتاب <em>Thermodynamics, Kinetic Theory, and Statistical Thermodynamics</em> — Sears &amp; Salinger</strong><br/>
  <sub>پاسخ‌های گام‌به‌گام LaTeX · شکل‌های TikZ · نسخه‌ی فارسی و انگلیسی · انیمیشن‌های Manim (برنامه‌ریزی‌شده)</sub>
</p>

<p align="center">
  <a href="https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/releases/latest/download/Thermodynamics-Solutions-FA.pdf"><img src="https://img.shields.io/badge/Download%20PDF-Persian-B03A2E?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="دانلود PDF فارسی"></a>
  <a href="https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/releases/latest/download/Thermodynamics-Solutions-EN.pdf"><img src="https://img.shields.io/badge/Download%20PDF-English-1F4E79?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="دانلود PDF انگلیسی"></a>
</p>

<p align="center">
  <a href="https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/releases/latest"><img src="https://img.shields.io/github/v/release/XDMustafa/Thermodynamics-Salinger-Solution?label=latest%20release" alt="latest release"></a>
  <a href="https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/actions/workflows/build-pdf.yml"><img src="https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/actions/workflows/build-pdf.yml/badge.svg" alt="build"></a>
  <a href="ERRATA.fa.md"><img src="https://img.shields.io/badge/errata-book%20key-orange" alt="errata"></a>
  <a href="#نقشهی-راه"><img src="https://img.shields.io/badge/status-in%20progress-yellow" alt="status"></a>
  <a href="#مجوز"><img src="https://img.shields.io/badge/license-CC%20BY--SA%204.0-lightgrey" alt="license"></a>
</p>

---

## 📊 پیشرفت

<!-- PROGRESS:START -->
<p><img src="assets/progress.svg" alt="Progress: 133 of 134 problems solved"></p>

**133 از 134 مسئله حل شده · 64 مسئله با شکل**
<!-- PROGRESS:END -->

پس از افزودن پاسخ‌های جدید، با `python3 update-readme.py` این بخش در هر دو README به‌روز می‌شود.

---

## 📖 درباره‌ی پروژه

این مخزن، پاسخنامه‌ی مسائل کتاب **Thermodynamics, Kinetic Theory, and Statistical Thermodynamics** (Sears و Salinger) را به‌صورت گام‌به‌گام و تشریحی ارائه می‌دهد. هدف، فراتر از «جواب نهایی» است: هر مسئله طوری نوشته شده که خواننده **راه‌حل** را یاد بگیرد، نه فقط نتیجه را.

هر مسئله شامل بخش‌های زیر است:

| بخش | نقش |
|-----|-----|
| **داده‌ها و خواسته** (`statement` با `\dade` و `\khaste`) | فهرست کوتاه داده‌ها و خواسته‌ها؛ صورت کامل مسئله را در کتاب ببینید |
| **ایده‌ی حل** (`keyidea`) | نقشه‌ی راه مفهومی، پیش از ورود به محاسبات |
| **حل گام‌به‌گام** | معادلات LaTeX با توضیح هر مرحله |
| **شکل** (`shakl`) | نمودار TikZ/PGFPlots برای درک شهودی |
| **نکته** (`tip`) | خطاهای رایج، مقایسه با کلید کتاب، تفسیر فیزیکی |
| **پاسخ نهایی** (`finalanswer`) | جمع‌بندی پاسخ در یک نگاه |

پاسخ‌ها با کمک مدل‌های زبانی (AI) تهیه شده‌اند و به‌صورت دستی بازبینی می‌شوند. **لطفاً این پاسخ‌ها را به‌عنوان مرجع قطعی در نظر نگیرید**؛ در صورت مشاهده‌ی خطا، با ما همکاری کنید.

---

## 📥 دانلود

فایل PDF آماده‌ی هر دو نسخه در هر [انتشار (Release)](https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/releases) قرار دارد:

| نسخه | لینک مستقیم |
|------|-------------|
| فارسی | [Thermodynamics-Solutions-FA.pdf](https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/releases/latest/download/Thermodynamics-Solutions-FA.pdf) |
| انگلیسی (English) | [Thermodynamics-Solutions-EN.pdf](https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/releases/latest/download/Thermodynamics-Solutions-EN.pdf) |

این لینک‌ها همیشه به آخرین انتشار اشاره می‌کنند. تغییرات هر انتشار در [CHANGELOG.md](CHANGELOG.md) آمده است.

---

## 🧾 غلط‌نامه‌ی کتاب

هنگام حل مسائل به چندین خطا در کلید کتاب (توان ۱۰ نادرست، علامت جاافتاده، نسبت وارونه) و در صورت چاپی چند مسئله برخوردیم. این موارد همراه با مقدار کلید، مقدار درست و علت احتمالی در **[ERRATA.fa.md](ERRATA.fa.md)** ([English](ERRATA.md)) جمع شده‌اند.

مسائلی که داده‌هایشان بازسازی شده، تا زمان تطبیق با کتاب چاپی، در PDF یک یادداشت قابل‌دیدن دارند.

---

## 📂 ساختار پروژه

### وضعیت فعلی

</div>

```
.
├── README.md           # English README
├── README.fa.md        # Persian README (this file)
├── main-page.png       # README banner
├── banner.png          # title-page image
├── main.tex            # Persian edition — main LaTeX file (XeLaTeX)
├── ch1.tex             # Chapter 1 — Problems 1-1 to 1-22
├── ch2.tex             # Chapter 2 — Problems 2-1 to 2-37
├── ch3.tex             # Chapter 3 — Problems 3-1 to 3-36
├── ch4.tex             # Chapter 4 — Problems 4-1 to 4-39
├── en/                 # English edition (pdfLaTeX)
│   ├── main.tex
│   ├── ch1.tex
│   ├── ch2.tex
│   ├── ch3.tex
│   └── ch4.tex
├── assets/
│   └── progress.svg    # progress bar, generated by update-readme.py
├── fonts/              # Persian fonts for the automatic build (XB Zar)
├── .github/
│   ├── workflows/build-pdf.yml   # builds both PDFs and attaches them to releases
│   ├── ISSUE_TEMPLATE/           # error-report form
│   └── pull_request_template.md
├── update-readme.py    # refreshes the progress section of both READMEs
├── ERRATA.md           # errors in the book's key and statements (+ ERRATA.fa.md)
├── CHANGELOG.md
├── CITATION.cff
├── LICENSE
└── .gitignore
```

<div dir="rtl">

### ساختار پیش‌بینی‌شده (آینده)

</div>

```
.
├── answers/            # Markdown versions of the solutions
│   ├── ch1.md
│   └── ...
└── manim/              # Manim animations
    ├── ch1/
    │   ├── prob_1_4_feet_pressure.py
    │   ├── prob_1_22_piston_friction.py
    │   └── ...
    └── shared/
        └── styles.py
```

<div dir="rtl">

---

## ⚙️ کامپایل و ساخت

### پیش‌نیازها

- **XeLaTeX** برای نسخه‌ی فارسی (پشتیبانی از راست‌به‌چپ و فونت فارسی)
- **pdfLaTeX** برای نسخه‌ی انگلیسی
- **TikZ / PGFPlots** (به‌طور پیش‌فرض در TeX Live یا MiKTeX موجود است)
- **latexmk** (اختیاری، پیشنهادی)

### دستورها

</div>

```bash
# Persian edition (repository root)
latexmk -xelatex main.tex

# English edition
cd en && latexmk -pdf main.tex

# Remove temporary files
latexmk -c

# Force a full rebuild
latexmk -xelatex -g main.tex
```

<div dir="rtl">

خروجی نهایی: **`main.pdf`** در ریشه‌ی مخزن و **`en/main.pdf`** برای نسخه‌ی انگلیسی.

### ساخت خودکار

workflow موجود در `.github/workflows/build-pdf.yml` با هر push و Pull Request هر دو نسخه را کامپایل می‌کند. با push کردن یک تگ نسخه، دو PDF را به انتشار همان تگ هم وصل می‌کند:

</div>

```bash
git tag v1.1
git push origin v1.1
```

<div dir="rtl">

نسخه‌ی فارسی به فایل‌های فونت XB Zar در پوشه‌ی `fonts/` نیاز دارد. فونت Times New Roman را خود workflow نصب می‌کند.

### پیش‌نیازهای Manim (برای آینده)

</div>

```bash
# Manim Community Edition
pip install manim

# ffmpeg (if not installed)
# Ubuntu/Debian:
sudo apt install ffmpeg
# macOS:
brew install ffmpeg
```

<div dir="rtl">

---

## 🧭 نقشه‌ی راه

### ✅ انجام‌شده

- [x] پیاده‌سازی ساختار LaTeX با ماکروهای `\problem`، `\statement`، `\keyidea`، `\shakl`، `\tip`، `\finalanswer`
- [x] پاسخ کامل **فصل ۱** (۲۲ مسئله)
- [x] پاسخ **فصل ۲** (معادلات حالت)
- [x] پاسخ **فصل ۳** (قانون اول ترمودینامیک — ۳۶ مسئله)
- [x] پاسخ **فصل ۴** (نتایج قانون اول — ۳۹ مسئله)
- [x] شکل‌های TikZ برای نمودارها، دستگاه‌ها و منحنی‌ها
- [x] **نسخه‌ی انگلیسی** فصل‌های ۱ تا ۴ در پوشه‌ی `en/`
- [x] انتشار PDF هر دو نسخه در بخش Releases گیت‌هاب
- [x] غلط‌نامه‌ی کلید و صورت مسائل کتاب ([ERRATA.fa.md](ERRATA.fa.md))
- [x] ساخت خودکار PDF با GitHub Actions

### 🚧 در حال انجام

- [ ] تطبیق غلط‌نامه و داده‌های بازسازی‌شده با کتاب چاپی
- [ ] بازبینی و ویرایش نهایی پاسخ‌های فصل‌های ۱ تا ۴
- [ ] شروع **فصل ۵** (آنتروپی و قانون دوم ترمودینامیک)

### 📅 برنامه‌ی آینده

- [ ] **فایل‌های Markdown پاسخ‌ها** (هم‌ارز Markdown پاسخ‌های LaTeX)
- [ ] **انیمیشن‌های Manim** — برای مسائلی که شهود مکانیکی یا هندسی دارند
- [ ] **پوشش کامل کتاب** — فصل‌های ۵ به بعد

---

## 🎬 برنامه‌ی Manim

هدف از افزودن Manim، ساخت **ویدیوهای کوتاه (۱۰–۳۰ ثانیه)** است که شهود فیزیکی مسئله را نشان دهند — مثلاً:

| مسئله | ایده‌ی انیمیشن |
|-------|-----------------|
| **۱-۴** فشار ایستادن | مقایسه‌ی سطح کف پا در حالت ایستاده و یک‌پا، نمایش عدد فشار |
| **۱-۲۲** پیستون با اصطکاک | حرکت پیستون در تراکم/انبساط و نمایش دو منحنی موازی |
| **۲-۴** لوله‌ی U | پایین آمدن سطح چپ و بالا آمدن سطح راست با تخلیه‌ی شاخه |
| **۱-۷** چگالی آب | حرکت روی سهمی چگالی و نمایش دو دما برای یک چگالی |

خروجی‌های رندرشده (`media/`) در `.gitignore` قرار گرفته‌اند و در مخزن نگه داشته نمی‌شوند؛ فقط **کد پایتون** نگهداری می‌شود.

---

## ✍️ مشارکت

هر نوع کمک خوش‌آمد است: اصلاح یک خطای فیزیکی، بهبود یک شکل، بهبود ترجمه، یا افزودن یک انیمیشن.

### روند کلی

1. خطایی دیدید؟ با فرم **[Error report](https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/issues/new?template=error-report.yml)** یک Issue باز کنید (با ارجاع به شماره‌ی مسئله، مثلاً `3-18 (a)`). پرسش‌ها و ایده‌ها را در **Discussions** مطرح کنید.
2. برای تغییرات بزرگ‌تر (فصل جدید، ساختار جدید)، ابتدا در Issue هماهنگ کنید.
3. **Pull Request** با توضیح مختصر تغییرات بفرستید. اگر پاسخی را تغییر می‌دهید، لطفاً هم `chN.tex` و هم `en/chN.tex` را به‌روز کنید.

**به بازبین نیاز داریم.** اگر ترمودینامیک تدریس می‌کنید یا آن را گذرانده‌اید و حاضرید یک فصل را بازبینی کنید، یک Issue باز کنید. نام بازبین‌ها در همین‌جا ذکر می‌شود.

### سبک نگارش پاسخ‌ها

هر مسئله باید از الگوی زیر پیروی کند:

</div>

```latex
% ---------------------------------------------------------------------
\problem{1-23}{عنوان کوتاه مسئله}
\begin{statement}
\dade{فقط اعداد و شرایط مسئله؛ برای شکل و جدول به کتاب ارجاع دهید...}
\khaste{خلاصه‌ی تلگرافی خواسته‌ها با جمله‌بندی خودتان...}
\end{statement}

\begin{keyidea}
نقشه‌ی راه مفهومی، پیش از ورود به محاسبات...
\end{keyidea}

\band{الف} توضیح گام اول...
\[ معادله \]

\band{ب} توضیح گام دوم...

\begin{shakl}
  % TikZ diagram if needed
\end{shakl}
\shaklcap{توضیح شکل.}

\begin{tip}
تذکر خطاهای رایج، مقایسه با کلید کتاب، تفسیر فیزیکی...
\end{tip}

\begin{finalanswer}
جمع‌بندی پاسخ...
\end{finalanswer}
```

<div dir="rtl">

**قواعد نگارش:**

- **متن مسائل، شکل‌ها یا جدول‌های کتاب را کپی نکنید.** فقط داده‌ها و خواسته‌ها را با جمله‌بندی خودتان بنویسید و شکل‌ها را از نو طراحی کنید
- معادلات با حداقل ۳ رقم معنادار
- مقادیر کلید کتاب در بخش `tip` ذکر شوند (برای مقایسه)
- شکل‌ها با `\shakl` و `\shaklcap` (نه با `figure` خام)
- از ماکروهای موجود (`\band`، `\verdict`، `\pd`، `\dbar`) استفاده کنید

---

## 🛠️ ابزارهای استفاده‌شده

| ابزار | کاربرد |
|-------|--------|
| [LaTeX / XeLaTeX](https://tug.org/) | حروف‌چینی سند و پشتیبانی راست‌به‌چپ |
| [TikZ](https://github.com/pgf-tikz/pgf) و [PGFPlots](https://pgfplots.sourceforge.net/) | شکل‌ها، نمودارها، دستگاه‌ها |
| [Manim Community](https://www.manim.community/) *(برنامه‌ریزی‌شده)* | انیمیشن‌های توضیحی |
| مدل‌های زبانی (Claude, ChatGPT) | کمک در نوشتن پاسخ‌ها (با بازبینی دستی) |

---

## ⚠️ سلب مسئولیت

- این پاسخنامه **غیررسمی** است و هیچ وابستگی به ناشر یا نویسندگان کتاب ندارد.
- پاسخ‌ها با کمک AI تهیه شده‌اند و **ممکن است خطا داشته باشند**. پیش از استناد، حتماً با محاسبه‌ی مستقل یا کلید رسمی مقایسه کنید.
- این مخزن متن مسائل کتاب را بازتولید نمی‌کند و فقط داده‌های عددی و خواسته‌ی هر مسئله را به‌صورت خلاصه می‌آورد. برای صورت کامل مسائل، شکل‌ها و جدول‌ها به کتاب مراجعه کنید. **حق نشر کتاب اصلی و ترجمه‌ی فارسی آن نزد ناشران محفوظ است.**
- اگر صاحب حق نشر هستید و نگرانی دارید، با ما تماس بگیرید تا محتوای مربوطه حذف شود.

---

## 📜 مجوز

محتوای اصلی این مخزن (پاسخ‌های تولیدی) تحت مجوز [**CC BY-SA 4.0**](https://creativecommons.org/licenses/by-sa/4.0/) منتشر می‌شود.

این مجوز شامل کتاب اصلی، ترجمه‌ی فارسی آن و شکل‌ها و جدول‌های کتاب نمی‌شود.

---

<div align="center">
  <sub>ساخته‌شده با ❤️ برای یادگیری ترمودینامیک</sub>
</div>

</div>
