# Yubi Challenge – Problem 1: High-Precision Bond Pricing Engine

Deterministic fixed-income pricing: term sheet -> cash-flow schedule -> price / yield / accrued -> risk,
with a NumPy path that prices millions of bonds per second.

## Run it (one command)

```bash
make run          # creates .venv, installs PINNED deps, runs all tests, prices sample bonds, benchmarks (~10 s)
```
or with Docker:
```bash
docker build -t yubi-bond-engine . && docker run --rm yubi-bond-engine
```
Outputs: `outputs/results.csv` (deterministic) and `outputs/benchmark.json`.
Other targets: `make test`, `make bench` (1,000,000 bonds), `make clean`.
Optional independent cross-check: `pip install -r requirements-quantlib.txt` then `make test`
(11 extra tests compare prices/accrued with QuantLib; they are skipped if QuantLib is absent).

## How it flows

```
data/sample_bonds.csv ──► data_io ──► Bond (validated term sheet)
                                        │
                  calendars (BDC) ──►  schedule  (backward from maturity, EOM rule, stub coupon)
                  daycount (exact Fractions) ─┐   │
                                              ▼   ▼
                                       pricer.build_state  (settle -> w, accrued, remaining cash flows)
                                        │            │              │
                              dirty/clean price   solve_yield     risk (Macaulay, Modified,
                              (float fast path)   (Newton+bisect)  Convexity, DV01, elasticity)
                                        │
          curve (zero curve, Z-spread)  │      batch (NumPy padded matrices: millions bonds/s)
                                        ▼
                                  engine.price_bond ──► cli ──► outputs/results.csv
```

## Project layout

| Path | Purpose |
|---|---|
| `src/bondengine/daycount.py` | 30/360 US, 30E/360, ACT/360, ACT/365F, ACT/ACT ISDA, ACT/ACT ICMA (exact `Fraction`s) |
| `src/bondengine/calendars.py` | weekends/holidays; Following, Modified Following, Preceding, Unadjusted |
| `src/bondengine/schedule.py` | coupon dates, end-of-month rule, short first coupon, adjusted pay dates |
| `src/bondengine/pricer.py` | accrued, dirty/clean price, yield solver, 40-digit `Decimal` reference pricer |
| `src/bondengine/risk.py` | closed-form duration/convexity/DV01, price-yield elasticity, arc elasticity of demand |
| `src/bondengine/curve.py` | zero curve (market data), curve pricing, Z-spread |
| `src/bondengine/batch.py` | vectorised pricing/risk for whole books |
| `src/bondengine/bench.py`, `cli.py` | benchmarks and command line |
| `tests/` | unit, edge-case, property and invariant tests (+ QuantLib parity) |

## Formulas (price per 100 face, yield compounded at coupon frequency f)

```
w     = 1 - dcf(prev_coupon, settle) / dcf(prev_coupon, next_coupon)      (1 on a coupon date)
Dirty = Σ_i CF_i / (1 + y/f)^(w + i)          i = 0 … n-1, last CF includes redemption
Accrued = Coupon × dcf(accrual_start, settle) / dcf(accrual_start, next_coupon)
Clean = Dirty − Accrued
Macaulay = Σ (t_i/f)·PV_i / Dirty ,  Modified = Macaulay/(1+y/f)
Convexity = Σ PV_i · t_i(t_i+1) / (f²(1+y/f)²·Dirty) ,  DV01 = Modified·Dirty·1e-4
Elasticity (price w.r.t. yield) = −Modified · y
```
Prices are always quoted **per 100 of face**, whatever the face amount in the term sheet.

## Input format (`data/sample_bonds.csv`)

`id, face, coupon (0.0718 = 7.18%), freq (1/2/4/12), issue, maturity, daycount, bdc, settle, yield, clean_price`
Fill **exactly one** of `yield` (decimal) or `clean_price` (per 100). Invalid rows fail with the line number.

## Conventions & assumptions (stated so they can be challenged)

* Accrual periods use **unadjusted** dates; only the **payment date** is business-day adjusted.
* Yield math uses regular periods (street convention); the first/odd period uses fractional `w`.
* 30/360 US = NASD bond basis (no Feb-end special rule). ACT/360 and ACT/365F bonds pay `rate × accrual fraction` coupons.
* The calendar in the CLI is a *demo* (weekends + 26 Jan, 15 Aug, 2 Oct, 25 Dec) – plug in a real holiday list.
* "Price elasticity of demand" is provided two ways: price–yield elasticity per bond, and `arc_elasticity_of_demand(p0,q0,p1,q1)` for observed price/quantity data.
