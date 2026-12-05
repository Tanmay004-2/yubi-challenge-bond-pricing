# Problem 1 – High-Precision Bond Pricing Engine

**Candidate Name:** [Tanmay Sharma]
**Institution & Roll Identifier:** [VIT bhopal|23BCY10346]
**GitHub Repository Link:** [https://github.com/Tanmay004-2/yubi-challenge-bond-pricing]
**Target Commit Hash:** [2a5a0d5]

## 1. Problem Definition
Given a term sheet (face, coupon, frequency, issue/maturity, day-count, business-day rule), market data (yield or clean price, zero curve) and a settlement date, produce a deterministic, auditable price, accrued interest, yield and rate-risk, fast enough to price large books.

## 2. Solution Approach with Use-case
User flow (trader/ops): 1) drop bonds in a CSV, 2) `make run`, 3) read `results.csv`: clean/dirty/accrued, yield, duration, convexity, DV01, elasticity, curve price. Reverse flow: give a clean price, get the yield.
Trade-offs: exact `Fraction` day-counts and a 40-digit `Decimal` reference (correctness) vs a float/NumPy path (speed). The two are tested for parity (≤1e-12 relative), so the fast path is verified rather than trusted.

## 3. User Interface
Command-line plus CSV in/out; Python API `price_bond(bond, settle, ytm=|clean=)`. No GUI: reproducibility and testability were prioritised.

## 4. System Architecture & Technical Approach
Formulation: `Dirty = Σ CF_i/(1+y/f)^(w+i)`, `Clean = Dirty − Accrued`, with `w` the remaining fraction of the current period under the bond's own day-count. Risk is closed-form (analytic derivatives), not bumped.
Design: immutable validated `Bond`; schedule built backward from maturity (date arithmetic always from the anchor to avoid drift; end-of-month rule; pro-rated short first coupon); `PricingState` freezes the exact cash flows for one settle date. Yield solver: Newton with bisection fallback on a bracket; price is strictly decreasing in yield so the root is unique. Batch path: padded `(N, M)` time/cash-flow matrices and one `exp` per cash flow. Curve module supports zero-curve pricing and Z-spread (bisection).

## 5. Invariants, Concurrency & Edge Conditions
Invariants (all tested, 69 tests): par bond on a coupon date = 100; zero-coupon closed form; dirty = clean + accrued; accrued within [0, coupon]; price strictly decreasing in yield; price→yield→price round trip (300 random bonds × 5 yields, 1e-9); float vs Decimal parity; batch vs scalar parity; byte-identical output across runs and across processes with different hash seeds; closed-form duration/convexity vs finite differences; Macaulay = maturity for zero coupon; contiguous schedule periods.
Edge cases: leap years and 29 Feb; month-end/EOM coupons; weekends/holidays with Modified Following; short first coupon; settlement on a coupon date and one day before maturity; negative yields; invalid settlement/term sheets; impossible prices; yields below −f; all six day-counts.
External parity: 11 tests against QuantLib 1.44 (30/360 and ACT/ACT-ICMA, price ≤1e-7, accrued ≤1e-9).
Concurrency: all functions are pure; the schedule cache is keyed on immutable inputs, so threads share no mutable state.

## 6. Empirical Benchmarks
Environment: 1 vCPU Intel Xeon 2.3 GHz, Linux x86_64, Python 3.12.3, NumPy 2.5.4. Synthetic book: 1–60 coupons, f∈{1,2,4}, random stub fraction, yields −0.5%…15%, seed 7.
* Vectorised kernel: **3.14 M bonds/s** (1,000,000 bonds in 0.32 s).
* NumPy vs trimmed pure-Python loop: **6.5×** (20,000 bonds).
* End-to-end per bond (term sheet → schedule → price, cold cache): p50 **259 µs**, p99 **670 µs**.
* Sample run (`make run`): 12 bonds, 69 tests and benchmark in under 10 s.
Numbers are from a shared single-core VM; absolute values vary by machine.

## 7. Trade-Off Analysis & Scalability Limits
* Exact `Fraction` arithmetic makes schedule/state construction (~260 µs) the bottleneck, not the pricing kernel (0.3 µs/bond). At 10× scale, term-sheet-to-state conversion dominates and memory of `(N, M)` matrices grows (chunking is used).
* Remediation: cache states per (bond, settle), build states in parallel processes, precompute float cash-flow arrays once per bond and re-price on yield/curve moves only, or port the kernel to Rust/C++ or GPU.
* Not covered: callable/putable and floating-rate bonds, ex-coupon periods, real holiday calendars, T+n settlement, yield conventions other than periodic compounding.

## 8. AI Assistance Audit Log
Tools: Claude (code generation, test design), QuantLib (independent reference), pytest.
* **Bug 1 – units.** Generated sample data quoted a clean price of 1012.5 for a bond with face 1000 while the engine expects price per 100. The solver "succeeded" with a yield of −63%. Diagnosis: sanity-checked outputs row by row. Fix: corrected data to 101.25 and documented the per-100 convention.
* **Bug 2 – wrong test oracle.** A "maturity convergence" test expected 103.0 one day before maturity; the engine returned 102.983. Diagnosis: hand calculation, 103·1.03^(−1/180) = 102.983, so the test was wrong, not the engine. Fix: test now asserts the exact discounted value.
* **Bug 3 – environment.** `make run` failed on `externally-managed-environment`. Fix: the Makefile creates its own virtualenv.
* [Add your own AI-generated bug here, e.g. a day-count or end-of-month mistake you found.]
