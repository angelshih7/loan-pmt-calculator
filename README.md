# Loan / PMT Calculator

A sleek, single-file web app that computes payment (PMT), total paid, and total interest—while explaining APR and other terms in plain English.

## Why I built this
After a finance course introduced APR, amortization, and the PMT formula, I wanted a lightweight tool to see how payment size and total interest change with different inputs. It was also a chance to practice clean, accessible UI and precise JS math (edge cases, rounding) without any libraries.

## Features
- Explains APR, term, and payment frequency in simple language
- Real-time results: **Payment**, **Total Paid**, **Total Interest**
- Extra insights: shows **periodic rate (r)** and **number of payments (n)**
- Works with APR = 0% (pure principal repayment)
- Responsive, keyboard-friendly UI — no frameworks

## Run locally
- Easiest: open `index.html` in your browser  
- VS Code: install **Live Server**, open `index.html` → “Open with Live Server”

## Math
PMT formula (fixed-rate installment):
\[
\text{PMT} = \frac{r \cdot PV}{1 - (1 + r)^{-n}}
\]
where \( r = \frac{\text{APR}}{\text{payments per year}} \) and \( n = \text{years} \times \text{payments per year} \).

## Tech
HTML, CSS, Vanilla JS — zero build tools or dependencies.

## Notes
For educational use only. Actual lender schedules and fees can differ.
