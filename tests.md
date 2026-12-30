# Cash Flow Calculator — Manual Test Cases

Open `tool/index.html` in any browser (works offline).

## Happy path
1. Opening balance ₹50,000, 6 months. Month 1: in 80,000 / out 60,000; others 0.
   - Expected: Net for month 1 = +20,000; ending balance ₹70,000; "OK" badge.
2. Enter outflows exceeding inflows in month 3 → running balance drops.
   - Expected: month 3 row highlighted red (negative net); balance column reflects cumulative.
3. Set growth 10% → month-2 inflow = month-1 inflow × 1.10, month-3 × 1.21 (compounded projection).

## Edge cases
4. Change months selector 3 → 12 → inputs rebuild to 12 labelled months starting from current month.
5. All fields empty/0 → totals ₹0, ending = opening, no crash.
6. Negative or non-numeric entry in a month field → inline "Invalid" error; calculation blocked.
7. Opening balance negative → allowed; warning logic still runs.
8. Growth = −100 → inflows become 0 after month 1; growth < −100 → validation error.
9. Balance dips below zero mid-period then recovers → "NEGATIVE BALANCE" badge listing the months.
10. Reset button → restores 6 months, zeros, hides result.
11. Enter key / button click both calculate.

## WP plugin
12. `[ks-cash-flow-calculator]` on a page → renders; changing months dropdown rebuilds inputs.
13. Two instances on one page → independent calculations.
