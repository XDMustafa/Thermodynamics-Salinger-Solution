# Thermodynamics Solution Manual — Persian Edition (پاسخنامه‌ی ترمودینامیک)

<div align="center">
  <img src="main-page.png" alt="Thermodynamics Solution Manual" width="900"/>
</div>

<p align="center">
  <strong>پاسخنامه‌ی تشریحی مسائل کتاب <em>Thermodynamics, Kinetic Theory, and Statistical Thermodynamics</em> — Sears &amp; Salinger</strong><br/>
  <sub>پاسخ‌های گام‌به‌گام LaTeX · شکل‌های TikZ · انیمیشن‌های Manim (برنامه‌ریزی‌شده) · فعلاً فارسی، انگلیسی در راه</sub>
</p>

<p align="center">
  <a href="#دربارهی-پروژه"><img src="https://img.shields.io/badge/docs-فارسی-blue" alt="docs"></a>
  <a href="#roadmap"><img src="https://img.shields.io/badge/status-in%20progress-yellow" alt="status"></a>
  <a href="#license"><img src="https://img.shields.io/badge/license-CC%20BY--SA%204.0-lightgrey" alt="license"></a>
</p>

---

> **English summary:** A community-maintained solution manual for the problems in Sears & Salinger's *Thermodynamics, Kinetic Theory, and Statistical Thermodynamics*. Answers are typeset in LaTeX (XeLaTeX for Persian), illustrated with TikZ diagrams, and (in the future) explained with Manim animations. A full English translation is planned. If you spot an error, please open an Issue or send a PR — contributions are very welcome.

---
## 📊 پیشرفت

<!-- PROGRESS:START -->
<p><img src="assets/progress.svg" alt="Progress: 133 of 134 problems solved"></p>

**133 / 134 problems solved · 64 with figures**
<!-- PROGRESS:END -->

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

## 📂 ساختار پروژه

### وضعیت فعلی

```
.
├── banner.png          # تصویر بالای README و صفحه‌ی عنوان
├── main.tex            # فایل اصلی LaTeX
├── main.pdf            # خروجی کامپایل‌شده
├── ch1.tex             # فصل ۱ — مسائل ۱-۱ تا ۱-۲۲ ✅
├── ch2.tex             # فصل ۲ — مسائل ۲-۱ تا ۲-۳۷ (در حال تکمیل)
├── ch3.tex             # فصل ۳ — ...
└── ch4.tex             # فصل ۴ — ...
```

### ساختار پیش‌بینی‌شده (آینده)

```
.
├── answers/            # فایل‌های Markdown پاسخ‌ها
│   ├── ch1.md
│   └── ...
├── en/                 # نسخه‌ی انگلیسی پاسخ‌ها (بدون متن مسائل)
│   ├── ch1.tex
│   └── ...
└── manim/              # انیمیشن‌های Manim
    ├── ch1/
    │   ├── prob_1_4_feet_pressure.py
    │   ├── prob_1_22_piston_friction.py
    │   └── ...
    └── shared/
        └── styles.py
```

---

## ⚙️ کامپایل و ساخت

### پیش‌نیازها

- **XeLaTeX** (برای پشتیبانی از راست‌به‌چپ و فونت فارسی)
- **TikZ / PGFPlots** (به‌طور پیش‌فرض در TeX Live یا MiKTeX موجود است)
- **latexmk** (اختیاری، پیشنهادی)

### دستورها

```bash
# ساخت PDF
latexmk -xelatex main.tex

# پاک‌سازی فایل‌های موقت
latexmk -c

# ساخت مجدد کامل
latexmk -xelatex -g main.tex
```

خروجی نهایی: **`main.pdf`** در ریشه‌ی مخزن.

### پیش‌نیازهای Manim (برای آینده)

```bash
# Manim Community Edition
pip install manim

# ffmpeg (اگر نصب نیست)
# Ubuntu/Debian:
sudo apt install ffmpeg
# macOS:
brew install ffmpeg
```

---

## 🧭 نقشه‌ی راه (Roadmap)

### ✅ انجام‌شده

- [x] پیاده‌سازی ساختار LaTeX با ماکروهای `\problem`, `\statement`, `\keyidea`, `\shakl`, `\tip`, `\finalanswer`
- [x] پاسخ کامل **فصل ۱** (۲۲ مسئله)
- [x] پاسخ **فصل ۲** (معادلات حالت — ۳۷ مسئله)
- [x] پاسخ **فصل ۳** (قانون اول ترمودینامیک)
- [x] پاسخ **فصل ۴** (نتایج قانون اول)
- [x] شکل‌های TikZ برای نمودارها، دستگاه‌ها و منحنی‌ها

### 🚧 در حال انجام

- [ ] بازبینی و ویرایش نهایی پاسخ‌های فصل‌های ۱ تا ۴
- [ ] شروع **فصل ۵** (آنتروپی و قانون دوم ترمودینامیک)

### 📅 برنامه‌ی آینده

- [ ] **فایل‌های Markdown پاسخ‌ها** (هم‌ارز Markdown پاسخ‌های LaTeX)
- [ ] **نسخه‌ی انگلیسی** — ترجمه‌ی کامل پاسخ‌ها در پوشه‌ی `en/`
- [ ] **انیمیشن‌های Manim** — برای مسائلی که شهود مکانیکی یا هندسی دارند
- [ ] **پوشش کامل کتاب** — فصل‌های ۵ به بعد
- [ ] 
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

هر نوع کمک خوش‌آمد است: اصلاح یک خطای فیزیکی، بهبود یک شکل، ترجمه‌ی انگلیسی، یا افزودن یک انیمیشن.

### روند کلی

1. مسئله‌ی مورد نظر را در **Issue** مطرح کنید (با ارجاع به شماره‌ی مسئله، مثلاً `ch1/1-22`).
2. برای تغییرات بزرگ‌تر (فصل جدید، ساختار جدید)، ابتدا در Issue هماهنگ کنید.
3. **Pull Request** با توضیح مختصر تغییرات بفرستید.

### سبک نگارش پاسخ‌ها

هر مسئله باید از الگوی زیر پیروی کند:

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

\band{۱} توضیح گام اول...
\[ معادله \]

\band{۲} توضیح گام دوم...

\begin{shakl}
  % نمودار TikZ در صورت نیاز
\end{shakl}
\shaklcap{توضیح شکل.}

\begin{tip}
تذکر خطاهای رایج، مقایسه با کلید کتاب، تفسیر فیزیکی...
\end{tip}

\begin{finalanswer}
جمع‌بندی پاسخ...
\end{finalanswer}
```

**قواعد نگارش:**

- **متن مسائل، شکل‌ها یا جدول‌های کتاب را کپی نکنید.** فقط داده‌ها و خواسته‌ها را با جمله‌بندی خودتان بنویسید و شکل‌ها را از نو طراحی کنید
- معادلات با حداقل ۳ رقم معنادار
- مقادیر کلید کتاب در بخش `tip` ذکر شوند (برای مقایسه)
- شکل‌ها با `\shakl` و `\shaklcap` (نه با `figure` خام)
- از ماکروهای موجود (`\band`, `\verdict`, `\pd`, `\dbar`) استفاده کنید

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

## 🌐 English Edition

An English translation of this solution manual is planned. If you'd like to help, open an Issue titled `[translation] English edition` or start a PR against the `en/` directory.

---

<div align="center">
  <sub>ساخته‌شده با ❤️ برای یادگیری ترمودینامیک</sub>
</div>