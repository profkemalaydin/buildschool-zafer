# SPEC — My 20-Year Portfolio Projection

**For:** Kemal, 50s, non-tech. Built for himself.

**The vibe:** Calm, long-view. Open the app → see one beautifully growing chart line stretching 20 years out. Less "today's price ticker," more "this is where I'm headed."

---

## 1. Core feature (must-have)

A **20-year growth projection chart** built from:

- **Individual holdings I enter** — asset name + current value (e.g. "Apple stock — $12,000", "Index fund — $40,000", "Crypto — $5,000")
- **A single monthly contribution amount** I set (e.g. "$500/month added to the total")
- **Three scenario lines on the same chart**, all starting from today's total:
  - Conservative (default ~4%/yr)
  - Moderate (default ~7%/yr)
  - Aggressive (default ~10%/yr)
- Each scenario's annual return rate is editable (slider or input)
- Chart shows growth month-by-month, smooth curves, 20-year horizon

Big number up top: **today's total portfolio value** (sum of all holdings).
End-of-chart labels: **projected value at year 20** for each scenario.

## 2. Nice-to-haves (only if time permits)

1. **Edit / delete a holding** after adding it (not just add-only)
2. **Adjust projection horizon** — slider for 5 / 10 / 20 / 30 years
3. **"What if I add X extra per month?" tweak** — quick way to see how a bigger monthly contribution shifts the chart

## 3. Data (saved to localStorage)

```
portfolio = {
  holdings: [{ id, name, value }],
  monthlyContribution: number,
  rates: { conservative: 4, moderate: 7, aggressive: 10 },
  horizonYears: 20
}
```

Everything persists across reloads via the existing `store` helper.

## 4. Inputs from the user

- **Text:** holding name
- **Number:** holding value, monthly contribution, return rates
- **Tap:** add holding, delete holding, adjust sliders

No accounts, no passwords, no API calls.

## 5. Constraints

- Single `index.html` file
- No backend, no login, no build step
- Tailwind via CDN (already there)
- One chart library via CDN (Chart.js — small, free, mobile-friendly)
- Mobile-first — thumb-sized buttons, readable text
- Works fully offline once loaded

## 6. This app will NOT do

- **No live market prices.** Values are what *I* enter, not what the market says today. This is a planning tool, not a trading dashboard. (Cuts massive scope — no APIs, no auth, no tickers.)

---
