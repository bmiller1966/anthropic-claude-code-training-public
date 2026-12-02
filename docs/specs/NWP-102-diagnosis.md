# NWP-102 diagnosis: merchants say yesterday's totals are wrong

Read-only. No code was changed. Paths are under `build-battle/merchant-console/`.
Investigated with the `bug-investigator` brief, then every claim was re-read in the code and measured against the real seed data (scripts kept outside the repo, server clock `America/New_York`, the timezone the dev server runs in).

## Diagnosis: four separate defects. Three are in `src/data/metrics.ts`, and payouts use a second filter that has drifted.

### Reported symptoms
- **Berlin merchant, a day on the wrong date**: cause B. Separate from the others.
- **Heavy-refund merchant, totals too high**: cause D. Separate.
- **Payouts vs payments**: payouts match captured payments exactly, but disagree with the overview because of how refunds are handled (D + E).
- **A few cents off, growing with volume**: **not reproduced.** Cause A breaks the money rule but measured 0 cents of error on this data. See "Still unknown".
- Cause C (mixed currencies) affects every overview total, so it makes every report worse.

### Root causes

**A. Daily volume added up as decimal dollars.** `src/data/metrics.ts:31,34`, converted back at `:42-43`
Breaks rule 1 (`CLAUDE.md:39`; `.claude/rules/money.md`). `sumMinorUnits` (`src/lib/money.ts:41`) exists and is not used.
Measured: 0 days out of 30 differ from an exact integer sum, and the gap stays 0 cents even at 10,000× the seed volume. The final `Math.round(x * 100)` hides the drift. It is a real defect, but it is **not** what causes the "few cents" reports. Confidence: high.

**B. Days grouped by the server's clock, not UTC.** `src/data/metrics.ts:25`
`toLocaleDateString("en-CA")` uses the server's timezone, while the day keys are UTC (`:18`, `src/lib/dates.ts:39`). Breaks rule 2 (`CLAUDE.md:40`). `utcDayKey` (`src/lib/dates.ts:7`) is unused here.
Measured with the server clock in New York: 66 of the 408 payments in the 30-day chart land on the wrong day. For the two Berlin merchants, 10/33 and 14/45 payments sit on a different date than the merchant's own day. With the clock set to UTC, the wrong-day count drops to 0, and the Berlin gap falls to 2/33 and 5/45. That remainder is the expected UTC-vs-Berlin display difference. Confidence: high.

**C. Currencies summed with no conversion.** `src/data/metrics.ts:31,34,53-55`; labeled USD at `src/app/overview/page.tsx:29,40`; `$` hard-coded at `src/app/overview/volume-chart.tsx:18`
Measured: "Gross volume" 34,889,409 is USD 21,088,638 + EUR 6,939,064 + GBP 6,861,707, all shown as dollars. The same happens in `src/data/analytics.ts:54,73` (Monitoring tab). The investigator missed this file. Confidence: high.

**D. Refunds added instead of subtracted.** `src/data/metrics.ts:53-55`
Gross volume = captured + the **full** amount of every refunded payment. Measured: refunded payments add 2,710,607. The actual refund records total 2,292,050, because 30% of refunds are half refunds (`src/data/generate.ts:108,112`). `store.refunds` is never read. The chart's refund bar (`:34`) also uses the full amount and the payment date, not the refund date (refunds land 1–6 days later, `generate.ts:119-121`). Confidence: high.

**E. Payouts use their own filter.** `src/data/generate.ts:165-171`
Payouts select their own payments: status `captured` only, with each week ending before (not on) its end date. They do not use `filterPayments` (`src/data/queries.ts:45`), which counts the end date itself (`:53`). Breaks rule 3 (`CLAUDE.md:41`).
Measured per merchant: payout gross equals captured payments exactly. But any payment with a refund is dropped completely, including the half that was **not** refunded: 34,454 left out for mch_01, 20,806 for mch_09, and between 0 and 20,665 for each of the rest. Payments on 08-13 (the last chart day) fall in no payout. Payouts are built once at startup (`src/data/store.ts:30`). Confidence: high.

### Not the cause
- **Seed data.** Whole cents, one currency per merchant, UTC timestamps (`generate.ts:86,90,96,102`). Do not edit it.
- **`formatMoney`.** It divides by 100 for display only (`money.ts:17`).
- **Payment detail page.** It does refunds correctly from refund records (`src/app/payments/[id]/page.tsx:26`). The correct approach already exists in the app.

### Suggested fix (one line each, for a later session)
- **A:** Accumulate whole cents with `sumMinorUnits`.
- **B:** Bucket with `utcDayKey`. Convert to the merchant's timezone only for display.
- **C:** Total per currency, or convert explicitly. Never label a mixed sum USD.
- **D:** Subtract actual refund amounts from `store.refunds`, dated when the refund happened.
- **E:** Build payouts from `filterPayments`, with one agreed week boundary. Decide whether partially refunded payments pay out their remainder.

### Still unknown
- **Source of the "few cents" reports.** Cause A measured 0. The best remaining candidate is fee rounding: payouts round the 2.9% fee once per week (`generate.ts:175`). Rounding it per payment instead changes fees by at most 2 cents per payout and 2 cents across all 80 payouts (about 8 payments each), and the gap would grow with payment count. Settling this needs to know whether the settlement statement rounds per payment or per week. Also check `analytics.ts:54,58-59`, which rounds weekly volume to whole dollars.
- **Which day the Berlin merchant counts by.** UTC or Berlin local. That decides whether the remaining 2/33 and 5/45 gap after fix B is expected.

### Out of scope here
- Amount sort compares numbers as text (`src/data/queries.ts:81`). Already being fixed in NWP-101.
