<p align="center">
  <strong>English</strong> · <a href="ERRATA.fa.md">فارسی</a>
</p>

# Errata — Sears & Salinger, Chapters 1–4

This page collects places where the **answer key** or the **printed statement** of the book (Persian translation, Ferdowsi University Press) disagrees with a careful calculation. Each entry quotes only the number or sign in question, never the problem text. The full reasoning is in the `tip` box of the problem in the PDF.

> **Status.** Most of these were found by working from a scanned copy. An entry is marked ✅ once it has been checked against the printed book; until then treat it as a strong suspicion, not a fact. Corrections are welcome: open an Issue with the **Error report** template.

---

## 1. Answer key

| Problem | Key gives | Correct value | Likely cause | Checked |
|---|---|---|---|:-:|
| 1-11 | $73.3$ and $26.7$ degrees | $73.20$ and $26.80$ | rounding or misprint (with the book's own ratio $1.3661$) | ☐ |
| 3-6 (c, d) | $0.434\ \mathrm{J}$, $1.44\times10^{-6}\ \mathrm{m^3}$ | $0.426\ \mathrm{J}$, $1.40\times10^{-6}\ \mathrm{m^3}$ | the two key values are not consistent with any single $\kappa$ | ☐ |
| 3-8 (b) | $nR\,dT + nRT\,dP/P$ | $nR\,dT - nRT\,dP/P$ | sign of the second term | ☐ |
| 3-18 (a) | $2.51\times10^{8}\ \mathrm{J}$ | $3.77\times10^{-8}\ \mathrm{J}$ | lost minus sign in the exponent; still a factor $\tfrac23$ off | ☐ |
| 3-28 (a) | $b(T_1^2 - T_2^2)$ | $b(T_2^2 - T_1^2)$ | sign reversed (the key's own part c needs the correct sign) | ☐ |
| 3-29 (a–c) | $0.589$, $73.6$, $1850\ \mathrm{J}$ | $59.2$, $7.40\times10^{3}$, $1.85\times10^{5}\ \mathrm{J}$ | factor $100$; probably per mole instead of per kilomole | ☐ |
| 3-29 (d) | $37.3$ | $2.31\times10^{3}\ \mathrm{J\,kilomole^{-1}K^{-1}}$ | not even consistent with the key's own (c) | ☐ |
| 3-30 (c) | only $118\ \mathrm{J}$ | $118\ \mathrm{J}$ at constant $V$, $\approx124\ \mathrm{J}$ at constant $P$ | the two cases have different final states | ☐ |
| 3-35 (a, c) | $-5.35\times10^{4}$, $-0.98\times10^{3}\ \mathrm{J}$ | $-5.26\times10^{4}$, $-9.85\ \mathrm{J}$ | friction work too large by $100$ | ☐ |
| 4-4 | $a = 24.0$, $b = 6.9\times10^{-3}$, $\Delta h = 2.03\times10^{4}$ (per mole) | $a\approx25.1\times10^{3}$, $b\approx3.3$, $\Delta h\approx1.96\times10^{7}$ (per kilomole) | $b$ about twice the slope of the curve; key's $\Delta h$ inconsistent with its own $a$, $b$ | ☐ |
| 4-18 (a) | $\eta = a/(c_vv^2)$ | $\eta = -a/(c_vv^2)$ | sign (a van der Waals gas cools in free expansion) | ☐ |
| 4-18 (b) | $\ldots - RTv/(v-b)$ | $\ldots + RTv/(v-b)$ | sign | ☐ |
| 4-23 | $-3.46$, $-2.5$, $-4.43\times10^{5}$ | $-3.47$, $-2.40$, $-4.41\times10^{4}$ | factor $10$; $-2.5$ also does not match $\gamma = 5/3$ | ☐ |
| 4-26 (a) | exponents $c_v/R$ and $(c_v+R)/R$ | $R/c_v$ and $(c_v+R)/c_v$ | exponents inverted | ☐ |
| 4-32 | $\eta c = T_2/T_1$ | $\eta c = T_1/T_2$ | ratio inverted (must be less than 1) | ☐ |
| 4-33 | $230$ and $73\ \mathrm{K}$ | $227$ and $71\ \mathrm{K}$ | rounding ($T_2/T_1 = 3.19$, not $3.15$) | ☐ |
| 4-36 (a) | $2.34\times10^{2}\ \mathrm{W}$ | $2.35\times10^{5}\ \mathrm{W}$ | power of ten | ☐ |
| 4-36 (b–d) | $5.5$, $1.52\times10^{8}$, $6.06\times10^{7}\ \mathrm{J}$ | $4.0$, $2.11\times10^{8}$, $8.41\times10^{7}\ \mathrm{J}$ | line loss taken as $V^2/R$ instead of $I^2R$ | ☐ |
| 4-37 | $13.6$ | $14.7$ | key gives the heat taken from the ground, not the heat delivered | ☐ |

Small differences in the third significant figure that come only from rounding $R$ or $1\,\mathrm{atm}$ (e.g. 3-14, 3-16, 3-36, 4-22, 4-24) are not listed.

---

## 2. Printed statements

| Problem | What is printed | What it should be | Reason | Checked |
|---|---|---|---|:-:|
| 2-35 | subscript $M$ on the right-hand derivative | subscript $P$ | $\kappa$ and $\beta$ vary with $T$ at constant pressure | ☐ |
| 3-5 | the process is called isothermal | reversible (not isothermal) | the gas is heated from $300$ to $456\ \mathrm{K}$ in Problem 2-5 | ☐ |
| 3-13 | no radius or surface tension given | $r_0 = 20\ \mathrm{cm}$, $\sigma = 3\times10^{4}\ \mathrm{N\,m^{-1}}$ (English original) | a sentence seems to be missing in translation | ☐ |
| 4-8 | "the gas of Problem 4-7" | Problem 4-2 | 4-7 is about copper | ☐ |
| 4-12 | no minus sign | $\left(\frac{\partial T}{\partial v}\right)_s = -\dfrac{\gamma}{v\kappa}\left(\frac{\partial T}{\partial P}\right)_s$ | the two sides would have opposite signs | ☐ |
| 4-19 (c) | no minus sign | $\left(\frac{\partial T}{\partial v}\right)_h = -\dfrac{\mu}{v\kappa - \mu v\beta}$ | throttling with $\mu>0$ gives $\left(\frac{\partial T}{\partial v}\right)_h<0$ | ☐ |
| 4-25 | final pressure $P = 0$ | $0.5\ \mathrm{atm}$ | $P = 0$ is impossible; the key has $\Delta P = -0.5\ \mathrm{atm}$ | ☐ |
| 4-25 | part (b) missing | a table of $\Delta T, \Delta V, \Delta P, W, Q, \Delta U, \Delta H$ | only one sentence of part (b) survives | ☐ |
| 4-34 | refers to Problems 3-26 and 3-27 | probably 4-30 for part (a) | neither 3-26 nor 3-27 is a Carnot cycle | ☐ |

---

## 3. Reconstructed data (to be checked)

In these problems some data were inferred, taken from the English original, or read from a sketch rather than from the book's own figure. In the PDF they carry the line *"Reconstructed data: not yet checked against the printed book."* Remove that line (`\reconstructed`) from both `chN.tex` and `en/chN.tex` once the data are confirmed.

| Problem | What was reconstructed | Checked |
|---|---|:-:|
| 3-13 | initial radius and sheet tension of the balloon; whether 20% refers to the volume | ☐ |
| 3-30 | mean $c_v$ and $c_P$ of copper between $300$ and $600\ \mathrm{K}$ (book's Fig. 3-10) | ☐ |
| 4-4 | $c_P$ readings of copper between $500$ and $1200\ \mathrm{K}$ (book's Fig. 3-10) | ☐ |
| 4-7 | $\beta$ of copper at $600\ \mathrm{K}$ (book's Fig. 2-16) | ☐ |
| 4-25 | final pressure $0.5\ \mathrm{atm}$ and the whole of part (b) | ☐ |
| 4-38 | heat leak $3\times10^{6}\ \mathrm{J}$ per day | ☐ |

---

## 4. Open questions

| Item | Question | Checked |
|---|---|:-:|
| 2-25 | The solutions assume the book has no Problem 2-25, but Problem 2-36 refers to "the data of Problems 2-24 and 2-25". Does 2-25 exist in the printed book? | ☐ |
| 2-16 | Critical pressure of helium-4 in the table: the scan reads $1.16$; the standard value $2.26\times10^{5}\ \mathrm{N\,m^{-2}}$ was used. | ☐ |
