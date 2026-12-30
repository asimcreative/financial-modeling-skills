---
name: dcf-valuation-build
description: Builds a discounted cash flow (DCF) valuation on top of a forecast, with unlevered free cash flow, a documented WACC, mid-period or date-based discounting, a terminal value cross-checked by perpetuity growth and exit multiple, and a clear bridge from enterprise value to equity value per share. Use when someone asks "build a DCF model", "how to value a company with discounted cash flow", "free cash flow to firm", "how to calculate terminal value", "WACC for my model", "enterprise value to equity value bridge", or wants to check a DCF someone else made.
license: MIT
---

# DCF Valuation Model (Discounted Cash Flow)

A DCF turns a forecast into a value today. It is only as good as the forecast and the discount rate, and small changes in either move the answer a lot. The job is to build it consistently, show where every input came from, and present a range rather than a single "right" number. This is a modelling method, not investment advice; tell the user that any transaction, fairness opinion or tax valuation needs a qualified professional.

## Check the forecast is fit to value

Before discounting, look at the final forecast year. The terminal value assumes that year repeats and grows forever, so it must look like a steady state:

- Growth has slowed to a rate the business can sustain for a very long time.
- Margins are at a level the user can justify against competitors, not at a peak.
- Capex supports the assumed growth. Over long periods, a growing business usually spends more than its depreciation; capex far below depreciation forever means the assets wear out.
- Working capital grows in line with revenue.
- Reinvestment matches growth. Growth has to be paid for: a rough check is reinvestment rate (net capex plus working capital increase, over NOPAT) = growth / return on new capital. A terminal year with growth above zero, capex equal to depreciation and no working capital increase assumes growth for free.

If the last year is not steady, extend the forecast (often with a simple fade of growth and margins) until it is.

## Free cash flow to the firm

```text
EBIT (operating profit)
- Tax on EBIT              = EBIT x tax rate on operating profit
= NOPAT
+ Depreciation and amortisation
- Capex
- Increase in net working capital
= Unlevered free cash flow
```

Interest is excluded because the discount rate covers all capital providers. The tax rate here is the rate on operating profit, which can differ from the effective rate in the accounts; ask the user's tax adviser if it matters. Exclude one-off items the forecast does not expect to recur, and keep share-based pay consistent: either treat it as a cash-like cost or count the dilution, not neither.

## The discount rate

The weighted average cost of capital combines the cost of equity and the after-tax cost of debt, weighted by target proportions of equity and debt at market values.

```text
Cost of equity   = base rate + beta x equity risk premium (+ any premium the user can justify)
After-tax debt   = pre-tax cost of debt x (1 - tax rate)
WACC             = E/(D+E) x cost of equity + D/(D+E) x after-tax debt
```

- The base rate is usually a long-dated government bond yield in the same currency as the cash flows. Cash flows in one currency and a discount rate from another is a common error; so is real cash flows with a nominal rate.
- Beta, equity risk premium and any size or country premium are estimates, and published sources disagree. Never fill them from memory. Ask the user for their sources, record each source and date, and show the effect of reasonable alternatives in the sensitivity table.
- Use target or long-run capital weights, not the current book values.
- The (1 - tax rate) on debt assumes the company pays tax and can deduct all its interest. A loss-making business, or one under an interest deduction limit, gets a smaller shield. These limits differ by country; ask the user's tax adviser.

## Discounting and timing

- **Mid-period convention**: cash flows arrive through the year, so discount each year's flow by (t - 0.5) years. Using end-of-year discounting undervalues slightly; state the choice.
- **Valuation date not at a year end**: use date-based discounting, such as XNPV with the actual cash flow dates, and include only the part of the first year's cash flow after the valuation date.
- **Discount factor** = 1 / (1 + WACC) ^ years from the valuation date.

## Terminal value, two ways

```text
Perpetuity growth:  TV = FCF in final year x (1 + g) / (WACC - g)
Exit multiple:      TV = final year EBITDA (or other metric) x chosen multiple
```

Timing differs by method. A growth-method terminal value stands for flows that arrive the same way as the forecast flows, so with the mid-period convention it is often discounted with the final year's mid-period factor. An exit-multiple value is a price at the end of the final year, so it is discounted by the full number of years. Write the choice down. Then cross-check: compute the multiple implied by the growth method and the growth implied by the multiple method. If one method implies something implausible, such as growth above the long-run growth of the economy the business sells into, or a multiple far from what comparable companies trade at, the inputs need another look. Growth must stay below the discount rate, or the formula has no meaning.

A hypothetical check with end-of-year discounting: final-year (year 5) free cash flow 100, final-year EBITDA 160, WACC 9%, growth 2%.

```text
Growth method TV    = 100 x 1.02 / (0.09 - 0.02)        = 1,457
Implied multiple    = 1,457 / 160                       = 9.1x EBITDA
Exit method at 8.0x = 160 x 8.0                         = 1,280
Implied growth      = (1,280 x 0.09 - 100) / (1,280 + 100) = 1.1%
PV of growth TV     = 1,457 / 1.09^5 = 1,457 x 0.650    = 947
```

With the mid-period convention, roll the growth-method value forward half a year (x 1.09^0.5, here 1,521, or 9.5x) before comparing it with an exit multiple, or the two methods are not like for like.

Show what share of enterprise value comes from the terminal value. When it is most of the value, as it often is, the forecast years matter less than the steady-state assumptions; say so to the user.

## Bridge to equity value

```text
Enterprise value
- Debt and debt-like items (borrowings, lease liabilities if leases were excluded from FCF,
  unfunded pension deficits, other claims the user identifies)
+ Cash and non-operating assets (surplus cash, investments not in the forecast)
- Minority interests, + associates, if the group structure has them
= Equity value
/ Diluted share count (including options and convertibles as their terms require)
= Value per share
```

The bridge must match the cash flows. If lease payments were treated as operating costs in free cash flow, do not subtract lease liabilities again. If they were excluded, subtract them. Mismatches here are among the most common DCF errors.

## Present a range

Give the result as a range from a sensitivity table of WACC against terminal growth (or multiple), with the base case marked. Show key inputs with their sources, the terminal value share, and the implied multiples. Never present one number as the value of the business, and never suggest the user buy, sell or price a deal on it alone.
