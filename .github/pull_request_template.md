## What does this change?

<!-- e.g. "Fix the sign in 4-18 (b)" or "Add solutions 5-1 to 5-6" -->

## Checklist

- [ ] Both editions are updated (`chN.tex` and `en/chN.tex`)
- [ ] No problem text, figures or tables are copied from the book
- [ ] Both PDFs compile (`latexmk -xelatex main.tex` and `cd en && latexmk -pdf main.tex`)
- [ ] `ERRATA.md` / `ERRATA.fa.md` updated if this concerns the book's key or statement
- [ ] `python3 update-readme.py` run if problems were added
