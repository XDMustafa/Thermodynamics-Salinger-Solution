<p align="center">
  <strong>English</strong> · <a href="README.fa.md">فارسی</a>
</p>

# Thermodynamics Solution Manual — Sears & Salinger

<div align="center">
  <img src="main-page.png" alt="Thermodynamics Solution Manual" width="900"/>
</div>

<p align="center">
  <strong>Worked solutions to the problems in <em>Thermodynamics, Kinetic Theory, and Statistical Thermodynamics</em> — Sears &amp; Salinger</strong><br/>
  <sub>Step-by-step LaTeX solutions · TikZ figures · English and Persian editions · Manim animations (planned)</sub>
</p>

<p align="center">
  <a href="https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/releases/latest/download/Thermodynamics-Solutions-EN.pdf"><img src="https://img.shields.io/badge/Download%20PDF-English-1F4E79?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Download English PDF"></a>
  <a href="https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/releases/latest/download/Thermodynamics-Solutions-FA.pdf"><img src="https://img.shields.io/badge/Download%20PDF-Persian-B03A2E?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Download Persian PDF"></a>
</p>

<p align="center">
  <a href="https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/releases/latest"><img src="https://img.shields.io/github/v/release/XDMustafa/Thermodynamics-Salinger-Solution?label=latest%20release" alt="latest release"></a>
  <a href="https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/actions/workflows/build-pdf.yml"><img src="https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/actions/workflows/build-pdf.yml/badge.svg" alt="build"></a>
  <a href="ERRATA.md"><img src="https://img.shields.io/badge/errata-book%20key-orange" alt="errata"></a>
  <a href="#roadmap"><img src="https://img.shields.io/badge/status-in%20progress-yellow" alt="status"></a>
  <a href="#license"><img src="https://img.shields.io/badge/license-CC%20BY--SA%204.0-lightgrey" alt="license"></a>
</p>

---

## 📊 Progress

<!-- PROGRESS:START -->
<p><img src="assets/progress.svg" alt="Progress: 133 of 134 problems solved"></p>

**133 / 134 problems solved · 64 with figures**
<!-- PROGRESS:END -->

Run `python3 update-readme.py` after adding solutions to refresh this section (it updates both READMEs).

---

## 📖 About

This repository provides step-by-step worked solutions to the problems in **Thermodynamics, Kinetic Theory, and Statistical Thermodynamics** by Sears and Salinger. The aim goes beyond the final answer: each problem is written so that the reader learns **how** to solve it, not just the result.

Every problem has the following parts:

| Part | Role |
|------|------|
| **Given / Find** (`statement` with `\dade` and `\khaste`) | A short list of the data and what is asked; see the book for the full problem statement |
| **Key idea** (`keyidea`) | The conceptual plan before the calculation |
| **Step-by-step solution** | LaTeX equations with an explanation of each step |
| **Figure** (`shakl`) | A TikZ/PGFPlots diagram for intuition |
| **Note** (`tip`) | Common mistakes, comparison with the book's key, physical interpretation |
| **Answer summary** (`finalanswer`) | The result at a glance |

The solutions were prepared with the help of AI language models and are reviewed by hand. **Please do not treat them as authoritative.** If you find an error, please help fix it.

---

## 📥 Download

Ready-made PDFs of both editions are attached to every [release](https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/releases):

| Edition | Direct link |
|---------|-------------|
| English | [Thermodynamics-Solutions-EN.pdf](https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/releases/latest/download/Thermodynamics-Solutions-EN.pdf) |
| Persian (فارسی) | [Thermodynamics-Solutions-FA.pdf](https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/releases/latest/download/Thermodynamics-Solutions-FA.pdf) |

The links always point to the latest release. What changed between releases is listed in [CHANGELOG.md](CHANGELOG.md).

---

## 🧾 Errata of the book

While solving the problems we found a number of errors in the book's answer key (wrong powers of ten, missing signs, inverted ratios) and in a few printed statements. They are collected in **[ERRATA.md](ERRATA.md)** ([فارسی](ERRATA.fa.md)), with the key's value, the correct value and the likely cause.

Problems whose data had to be reconstructed carry a visible note in the PDF until they are checked against the printed book.

---

## 📂 Project structure

### Current

```
.
├── README.md           # English README (this file)
├── README.fa.md        # Persian README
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

### Planned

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

---

## ⚙️ Building

### Requirements

- **XeLaTeX** for the Persian edition (right-to-left text and Persian fonts)
- **pdfLaTeX** for the English edition
- **TikZ / PGFPlots** (included in TeX Live and MiKTeX)
- **latexmk** (optional, recommended)

### Commands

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

Output: **`main.pdf`** in the repository root and **`en/main.pdf`**.

### Automatic build

The workflow in `.github/workflows/build-pdf.yml` compiles both editions on every push and pull request. When a version tag is pushed, it also attaches the two PDFs to the release:

```bash
git tag v1.1
git push origin v1.1
```

The Persian edition needs the XB Zar font files in `fonts/`; Times New Roman is installed by the workflow.

### Manim requirements (planned)

```bash
# Manim Community Edition
pip install manim

# ffmpeg (if not installed)
# Ubuntu/Debian:
sudo apt install ffmpeg
# macOS:
brew install ffmpeg
```

---

## 🧭 Roadmap

### ✅ Done

- [x] LaTeX structure with the macros `\problem`, `\statement`, `\keyidea`, `\shakl`, `\tip`, `\finalanswer`
- [x] **Chapter 1** — Fundamental Concepts (22 problems)
- [x] **Chapter 2** — Equations of State
- [x] **Chapter 3** — The First Law of Thermodynamics (36 problems)
- [x] **Chapter 4** — Some Consequences of the First Law (39 problems)
- [x] TikZ figures for diagrams, apparatus and curves
- [x] **English edition** of Chapters 1–4 in `en/`
- [x] PDFs of both editions published as GitHub Releases
- [x] Errata of the book's key and statements ([ERRATA.md](ERRATA.md))
- [x] Automatic PDF build with GitHub Actions

### 🚧 In progress

- [ ] Check the errata and the reconstructed data against the printed book
- [ ] Final review and editing of Chapters 1–4
- [ ] **Chapter 5** — Entropy and the Second Law of Thermodynamics

### 📅 Planned

- [ ] **Markdown versions** of the solutions
- [ ] **Manim animations** for problems with mechanical or geometric intuition
- [ ] **Full coverage** of the book — Chapters 5 onward

---

## 🎬 Manim plan

The goal is to add **short videos (10–30 s)** that show the physical intuition behind a problem, for example:

| Problem | Animation idea |
|---------|----------------|
| **1-4** Standing pressure | Compare the contact area of the feet when standing on two feet and on one, with the pressure shown |
| **1-22** Piston with friction | The piston moving in compression and expansion, with the two parallel curves |
| **2-4** U-tube | The left level falling and the right level rising as one arm is evacuated |
| **1-7** Density of water | Moving along the density parabola, showing two temperatures with the same density |

Rendered output (`media/`) is listed in `.gitignore` and is not kept in the repository; only the **Python code** is.

---

## ✍️ Contributing

Any kind of help is welcome: fixing a physics error, improving a figure, polishing a translation, or adding an animation.

### Workflow

1. Found a mistake? Open an Issue with the **[Error report](https://github.com/XDMustafa/Thermodynamics-Salinger-Solution/issues/new?template=error-report.yml)** form (refer to the problem by number, e.g. `3-18 (a)`). Questions and ideas go to **Discussions**.
2. For larger changes (a new chapter, a new structure), discuss them in an Issue first.
3. Send a **Pull Request** with a short description of the changes. If you change a solution, please update both `chN.tex` and `en/chN.tex`.

**Reviewers wanted.** If you teach or have taken thermodynamics and are willing to review a chapter, please open an Issue. Reviewers will be credited here by name.

### Solution template

Every problem should follow this template:

```latex
% ---------------------------------------------------------------------
\problem{1-23}{Short title of the problem}
\begin{statement}
\dade{Only the numbers and conditions of the problem; refer to the book for figures and tables...}
\khaste{A terse summary of what is asked, in your own words...}
\end{statement}

\begin{keyidea}
The conceptual plan before the calculation...
\end{keyidea}

\band{a} Explanation of the first step...
\[ equation \]

\band{b} Explanation of the second step...

\begin{shakl}
  % TikZ diagram if needed
\end{shakl}
\shaklcap{Figure caption.}

\begin{tip}
Common mistakes, comparison with the book's key, physical interpretation...
\end{tip}

\begin{finalanswer}
Summary of the answer...
\end{finalanswer}
```

**Writing rules:**

- **Do not copy problem statements, figures or tables from the book.** Write only the data and what is asked, in your own words, and redraw figures from scratch
- Give results to at least 3 significant figures
- Quote the book's key values in the `tip` box (for comparison)
- Use `\shakl` and `\shaklcap` for figures (not a raw `figure`)
- Use the existing macros (`\band`, `\verdict`, `\pd`, `\dbar`)

---

## 🛠️ Tools

| Tool | Use |
|------|-----|
| [LaTeX / XeLaTeX](https://tug.org/) | Typesetting and right-to-left support |
| [TikZ](https://github.com/pgf-tikz/pgf) and [PGFPlots](https://pgfplots.sourceforge.net/) | Figures, plots and apparatus |
| [Manim Community](https://www.manim.community/) *(planned)* | Explanatory animations |
| AI language models (Claude, ChatGPT) | Help with writing the solutions (reviewed by hand) |

---

## ⚠️ Disclaimer

- This solution manual is **unofficial** and is not affiliated with the publisher or the authors of the book.
- The solutions were prepared with the help of AI and **may contain errors**. Check them against an independent calculation or the official key before relying on them.
- This repository does not reproduce the problem statements of the book; it gives only a short summary of the numerical data and what each problem asks. See the book for the full statements, figures and tables. **The copyright of the original book and of its Persian translation belongs to their publishers.**
- If you are a copyright holder and have concerns, please get in touch and the relevant content will be removed.

---

## 📜 License

The original content of this repository (the solutions written here) is released under [**CC BY-SA 4.0**](https://creativecommons.org/licenses/by-sa/4.0/).

This license does not cover the original book, its Persian translation, or the figures and tables of the book.

---

<div align="center">
  <sub>Made with ❤️ for learning thermodynamics</sub>
</div>
