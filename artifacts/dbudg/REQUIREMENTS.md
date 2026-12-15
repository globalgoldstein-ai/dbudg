# D-Budg — Requirements
## Current deployed state
- **URL:** dbudg.netlify.app
- **Repo:** github.com/globalgoldstein-ai/dbudg
- **File:** `artifacts/dbudg/src/App.jsx`
- **Last build:** Session 4 | Build 20 | 2026-12-14 (build label shown in footer of every screen via `BUILD_LABEL`)
- **Stack:** React + Vite, single file, localStorage only, no backend
- **Workflow:** Claude builds on a branch, opens a PR, Netlify Deploy Preview is checked on iPhone, "Ship it" merges to main (see App Building Protocol)

## Screens (nav order)
1. **Dashboard** — hero photo with run-out date, LA/DC scenario buttons, stat tiles, then the projection chart (same chart as Cash & Investments)
2. **Cash & Investments** — four sliders (Renasant Bank return, Money Market return, Fidelity Portfolio return, Inflation), chart + year-by-year table (Year | Age | Bank | Money Market | Fidelity), "Dashboard runway uses" selector (Bank, Money Market, Fidelity — Bank is first and default)
3. **Budget** — income + expense editor
4. **House Sale** — sale inputs, DMV purchase, gifts, net summary

## Dashboard tiles
| Tile | Value | Theme |
|---|---|---|
| Fidelity Account | `house.fidelityBalance` | default |
| House Proceeds — Rent Scenario | `houseNetRent` | default |
| Denise's Portion of Josh Gift | `house.joshGift` | outflow (cream, dashed brown border, neutral dark number), inline editable on tap |
| Total Nest Egg After House Sale | `nestEgg` | gold |
| Investment Strategy | cycles Bank → Money Market → Fidelity, shows current rate | cream, dashed gold border, "Tap to change" (a control, not a result) |
| Monthly Draw | `monthlyDraw` | outflow |
| To Last 10 Years | cut or headroom vs 10yr target | red if over, gold if under |
| Lifetime Income | SS + Fidelity draws over runway | gold |
| Lifetime Expenses | inflation-adjusted total over runway | outflow |

## Hero image
- Text overlay is stark: kicker "Money runs out on", large gold date, "at age N" (red if under 5 years). Age = `STARTING_AGE` (78) + years from today
- If the money never runs out within 100 years, shows "100+ years"
- LA button (left) and DC button (right) overlaid on hero photo
- Tap shows "✨ Coming Soon" for 2 seconds
- File: `denise.jpg` in `artifacts/dbudg/public/`

## Key formulas
- `monthlyExpenses` = sum of all DMV fields
- `fidelityWithdrawal` = `max(0, monthlyExpenses − socialSecurity)` — never user-editable
- `monthlyDraw` = `fidelityWithdrawal`
- `houseNet` = `salePrice − mortgagePayoff − transactionCosts − repairs − moving − capGainsTax`
- `nestEgg` = `fidelityBalance + houseNetRent − joshGift` (always rent scenario)
- `STRATEGIES` order: bank (`bankReturnPct`), moneyMarket (`mmReturnPct`), fisher (`fisherReturnPct`); `activeReturn` comes from the selected strategy — drives dashboard runway, hero and tiles
- `calcRunoutDate(nestEgg, monthlyDraw, returnPct, inflationPct)` returns an exact Date (month-by-month, interpolated) or null if not within 1,200 months. Hero, banner, chart notes and Lifetime tiles all derive from it (`shortUntil` "5y 5m", `untilText` "5 years, 5 months", `ageAt`)
- Projection chart: pink shaded area below $0, red zero line, pink banner "⚠️ Money runs out in X years, Y months" with date and age beneath; per-strategy run-out dates listed above chart; note explains "now" is today's date and all assumptions feed the dates
- Drawdown: balance earns return monthly, draw deducted monthly, draw grows with inflation
- `To Last 10 Years`: binary search for `targetDraw` that exhausts nestEgg in exactly 120 months
- `Lifetime Income` = `socialSecurity × totalMonths + inflationAdjustedDraws`
- `Lifetime Expenses` = sum of inflation-adjusted `monthlyExpenses` over `totalMonths`
- `projYears` = `Math.min(Math.ceil(runway.years + 3), 30)` — dynamic chart length
- Chart/table: Bank line uses `bankReturnPct` (default 0 — house proceeds sit in Renasant earning nothing), Money Market uses `mmReturnPct`, Fidelity uses `fisherReturnPct`; all use `inflationPct`

## Seed defaults
```js
SEED_DMV: { rent:2000, hoa:0, insurance:30, utilities:200, uber:1000,
             aetna:359, medication:200, housekeeper:200, cable:75, mobile:50,
             cigarettes:280, groceries:700, personal:300 }

SEED_HOUSE: { salePrice:255000, mortgagePayoff:46812.67, transactionCosts:14311.47,
              repairs:0, moving:10000, condoPrice:300000, downPayment:100000,
              capGainsRate:0, rentInstead:true,
              fidelityBalance:75883, fidelityDate:"April 2026",
              joshGift:15000 }

SEED_INCOME: { socialSecurity:1900 }
SEED_PROJ: { strategy:"bank", mmReturnPct:2.5, fisherReturnPct:5, bankReturnPct:0, inflationPct:2.5 }
```

## DMV labels (never change keys)
- `uber` → "Transportation (Car, Uber, Transit)" ($1,000/mo)
- `aetna` → "Aetna Medicare A&B" ($359/mo), listed above Medical
- `medication` → "Medical" ($200/mo)
- All others as defined in `DMV_LABELS`

## localStorage keys (never change)
- `dbudg-dmv`
- `dbudg-income`
- `dbudg-house`
- `dbudg-proj`

## useState init pattern (never change)
```js
useState(() => ({ ...SEED_DMV, ...LS.get("dmv", {}) }))      // dmv
useState(() => ({ ...SEED_HOUSE, ...LS.get("house", {}) }))  // house
useState(() => ({ ...SEED_PROJ, ...LS.get("proj", {}) }))    // proj (strategy normalized to "bank", "moneyMarket" or "fisher"; fallback "bank")
```
New defaults never overwrite saved values; "Reset All to Defaults" does.

## Invariants
- Text contrast: body text uses `MUTED` (#3E2F18), gold text on cream uses `GOLD_TEXT` (#7A5C0E), on dark uses `MUTED_ON_DARK`; no italics in body text
- Tile color rules: cream = plain facts; dark/gold = headline results; `outflow` theme (cream, neutral dark number) = normal money out; bright red/pink = warnings only (To Last 10 Years when a cut is needed, the banner, below-zero chart area)
- `fidelityWithdrawal` is always auto-calculated, never user-editable
- `nestEgg` always uses rent scenario — buy scenario tile removed from dashboard (may return later)
- localStorage key prefix is always `dbudg-`
- `dist/` must never be committed
- "Fisher" is gone from the UI — all labels use "Fidelity Portfolio" (internal id stays `fisher`)
- Tab is "Cash & Investments" not "Projection"
- Nav tab label is "House Sale" not "House Deal"

## Pending ideas (not approved)
- Blended line: Renasant for house proceeds + Fidelity for the rest
- `CLAUDE.md` in the repo with stack rules
- Withdrawal rate tile on dashboard
- Bucket strategy (cash / bonds / equities) as a third strategy

## Number formatting
- All display values use `fmt()` → `$1,234` format
- All inputs use `NumInput` component — commas when unfocused, raw when focused

## Nav
- Sticky top, stacked layout (brand on top, tabs below)
- Tabs: Dashboard | Cash & Investments | Budget | House Sale
- `overflowX: auto` + `flexShrink: 0` for mobile scroll

## Deploy workflow
1. Claude pushes a branch and opens a PR on GitHub
2. Netlify builds a Deploy Preview (link on the PR); check on iPhone in Chrome
3. "Ship it" → merge to `main` → Netlify auto-deploys production in ~1 min
4. "Fix: …" → same branch, new preview

## Build history
| Session | Build | Date | Description |
|---|---|---|---|
| 1 | 1–4 | pre-2026-04-18 | Initial scaffold, projection model, HOA fix |
| 2 | 5 | 2026-04-18 | Seed merge fix, photo contain, Fisher restored |
| 3 | 1–10 | 2026-04-18 | To Last 10 Years, Josh gift tile, Medical default, Cash & Investments tab, strategy tile, LA/DC buttons, lifetime tiles, House Sale rename |
| 4 | 1–2 | 2026-04-20 | Remove Buy scenario tile, fix rentSelected reference |
| 4 | 3–6 | 2026-04-20 | Aetna budget line + fixes, dynamic chart length, Josh Gift default $15,000 |
| 4 | 7 | 2026-11-30 | Transportation budget line, new defaults, strategy tile label |
| 4 | 8 | 2026-11-30 | Three sliders (MM, Fidelity, Inflation), Custom line/column removed |
| 4 | 9 | 2026-11-30 | Cash & Investments tab moved left, Josh gift relabeled "Denise's Portion of Josh Gift" |
| 4 | 10–14 | 2026-12-09 | Build label footer, Renasant Bank strategy (default, first), dashboard chart, run-out date hero, readable text, Josh gift default $15,000, pink below-zero shading, exact run-out dates |
| 4 | 15–17 | 2026-12-09 | Higher-contrast text, banner "Money runs out in X years, Y months" with date and age, Lifetime tiles use the same date-based runway |
| 4 | 18 | 2026-12-14 | Nav tabs resized so House Sale is not cut off on phones |
|| 4 | 19 | 2026-12-14 | Tile colors: red only for warnings, outflow tiles cream with dark-red number, Strategy tile is a tap-to-change control |
| 4 | 20 | 2026-12-14 | Outflow tiles use neutral dark text, no red |
