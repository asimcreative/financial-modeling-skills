---
name: fixed-asset-schedule
description: Builds the capital expenditure, depreciation and amortisation schedule for a model, with a PP&E roll-forward of asset balances, depreciation by asset class and by year of purchase, run-off of the existing asset base, disposals, and a separate note on tax depreciation. Use when someone asks "how do I model capex", "depreciation schedule in Excel", "depreciation waterfall", "PP&E roll-forward", "maintenance vs growth capex", "straight-line depreciation for new capex", or when depreciation in a model is a flat percent of revenue.
license: MIT
---

# Capex and Depreciation Schedule

Capex is cash out now; depreciation spreads the cost over the years the asset is used. A model needs both, and they must agree: an asset cannot be depreciated past its cost, and new capex must start depreciating when it comes into use. This skill builds the schedule that keeps them consistent.

## Information to ask for

- The fixed asset register, or at least gross cost and accumulated depreciation by asset class at the last balance sheet date.
- The accounting policy for each class: method and useful life. These are in the notes to the accounts. Ask the user; do not assume lives.
- Planned capex by class and timing: new sites, machines, vehicles, software builds.
- Whether any capitalised development costs or acquired intangibles exist, and their amortisation policy.
- Whether leased assets sit on the balance sheet. Lease accounting differs by accounting standard; confirm the user's standard and treat leases in a separate schedule if they are material.

## The roll-forward

For each asset class, one block:

```text
Opening net book value
+ Capex (additions)
- Depreciation
- Net book value of disposals
= Closing net book value
```

Closing net book value links to the balance sheet. Capex goes to investing cash flow. Depreciation goes to the income statement and is added back in operating cash flow. Proceeds from disposals go to investing cash flow; the difference from net book value is a gain or loss on the income statement.

## Depreciation by year of purchase

Straight-line depreciation is simple per asset, but in a model the clean way is a waterfall: one row for each period's capex, each depreciating across the following periods.

```text
For capex made in period v, depreciation in period t:
  = capex_v / life_in_periods     if v < t <= v + life_in_periods
  = 0                             otherwise
Total depreciation in t = sum over all v
```

The formula above charges nothing in the purchase period and starts the next period. Choose a convention for the purchase period and write it on the inputs sheet: a full period, half a period (often used for annual models), or none. If a half period is charged at the start, a half period is also due after the last full period. Whatever is chosen, the total over the asset's life must equal cost less any residual value. Add a check for that.

For a declining-balance method, depreciation = rate x opening net book value of that vintage, with a switch to straight line or a floor as the policy states.

## The existing asset base

Assets owned at the start of the forecast keep depreciating until they are fully written off. Do not apply the new-capex life to the whole opening balance in year one. Options, from best to simplest:

1. Run the register forward asset by asset, if the user can share it.
2. Estimate remaining life by class: remaining net book value / current annual depreciation gives a rough number of years left.
3. Continue the last actual depreciation charge, capped so total depreciation cannot exceed the opening net book value.

Option 3 is a rough fallback. Say so if it is used.

## Maintenance and growth capex

Split planned spend in two.

- **Maintenance capex** keeps current capacity running. Over long periods it tends to be in the region of depreciation for a stable business, adjusted for inflation since assets were bought. Use history and the user's knowledge to set it; a stable business spending far less than depreciation for years is probably deferring repairs.
- **Growth capex** adds capacity: new sites, new lines. Link it to the revenue drivers. If the revenue model adds three stores, the capex model must buy three stores.

Capex as a flat percent of revenue is a last resort for a long-horizon valuation model. Even then, check it against history and against depreciation.

## Tax depreciation is different

Tax rules usually set their own deduction rates for assets, often called capital allowances or tax depreciation, and they differ by country, asset type and year. Some regimes allow large first-year deductions. If tax matters to the decision, keep a separate tax schedule and compute deferred tax only if the user needs it. Take rates from the tax authority's published guidance or the user's tax adviser, never from memory, and label the source and date.

## Checks

- Closing net book value is never negative for any class.
- Cumulative depreciation per vintage never exceeds its cost less residual value.
- Capex in the cash flow equals additions in the schedule, adjusted if some capex is unpaid at period end (capex creditors).
- Depreciation in the first forecast year is close to the last actual year unless large capex or disposals explain the move.
- Depreciation as a share of opening gross cost per class is stable or moves for a reason. Measured against net book value it rises naturally as assets age, so do not read that rise as an error.

## Present it

Show capex by class and type per year, depreciation, and closing net book value, next to the last two actual years. Mark the useful lives and the capex plan as user inputs to be confirmed.
