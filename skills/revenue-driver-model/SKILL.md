---
name: revenue-driver-model
description: Builds a revenue forecast from the drivers that really create sales, such as customers and churn, units and price, capacity and utilisation, or pipeline and win rate, instead of a single growth percentage, and tests the result against history and capacity. Use when someone asks "how do I forecast revenue", "driver-based revenue forecast", "subscription revenue model", "MRR and churn forecast", "SaaS revenue projections", "bottom-up vs top-down revenue", or when a model's sales line is just last year plus a percent.
license: MIT
---

# Driver-Based Revenue Forecast

Revenue is usually the most important and least certain line in a model. A driver build makes the uncertainty visible: instead of arguing about "20% growth", people can argue about how many customers sign, at what price, and how many leave. Those are things a sales or operations team can check.

## Pick the driver shape

Ask how the business actually earns money, then choose the closest shape. A business can need more than one, one per product line.

| Business | Driver chain |
| --- | --- |
| Subscription or membership | Opening customers + new - churned = closing; revenue = average customers x price per period |
| Product sales, retail | Units sold x average selling price, by product or category |
| Capacity based (hotels, clinics, factories, transport) | Capacity x utilisation x rate |
| Project or contract (agencies, B2B) | Pipeline value x win probability x timing of delivery |
| Usage based | Active accounts x usage per account x price per unit of usage |
| Marketplace | Gross transaction value x take rate |
| Store or branch roll-out | Number of sites x revenue per mature site x ramp-up curve for new sites |

Top-down (market size x share) is a useful cross-check, but rarely a good primary driver for a small business, because market share is the one number nobody can observe. Use it to sanity check the bottom-up result.

## The subscription build, step by step

Write the rows in this order so each depends only on rows above it.

```text
Opening customers         = previous closing customers
New customers             = input (or leads x conversion rate)
Churned customers         = opening customers x churn rate per period
Closing customers         = opening + new - churned
Average customers         = (opening + closing) / 2
Price per period          = input, with price changes on their effective date
Revenue                   = average customers x price per period
```

Points that experts check:

- **Churn period must match the model period.** A monthly churn rate is not an annual rate divided by 12. If annual retention is r, the equivalent monthly retention is r raised to the power 1/12, and monthly churn is 1 minus that.
- **Churn applies to the opening base**, not to the closing base, or new customers are churned in the month they join.
- **Average versus opening customers.** Using the average assumes sign-ups and cancellations spread evenly through the period. If most customers join on the first of the month, opening plus new is closer. State the choice.
- **Bookings, billings and revenue differ.** An annual contract paid up front is cash now, revenue over twelve months. Revenue recognition rules depend on the accounting standard; for anything beyond simple cases, ask the user's accountant. Model billings and deferred revenue separately if cash timing matters.

## Price, mix and seasonality

- Put each price increase on its own input row with an effective date, not as a hidden growth rate.
- If products have very different prices or margins, forecast volume by product. A single average price drifts as the mix changes.
- For seasonal businesses, use a seasonality profile: twelve monthly weights that sum to 1 (or average to 1, if applied as an index), taken from past years. Apply it to annual volume, then check that the year total is unchanged.
- Discounts, refunds and returns go in their own rows so gross and net revenue are both visible.

## Worked example

Hypothetical numbers only. A subscription business starts a month with 1,000 customers. It expects 80 new customers, monthly churn of 3% and a price of 25 per month.

```text
Opening      1,000
New             80
Churned         30    (1,000 x 3%)
Closing      1,050
Average      1,025
Revenue     25,625    (1,025 x 25)
```

At these rates the base keeps growing until new customers equal churned customers. That happens when the base reaches 80 / 3% = about 2,667. Show the user this ceiling; it often surprises people who assumed growth would continue.

## Sanity checks before handing over

- Compare forecast growth with past growth. If the forecast is far above history, ask what changes: new product, new market, more sales staff. Each answer should be an explicit driver.
- Check capacity: sales staff needed for the new-customer numbers, stock needed for the units, seats or rooms needed for the bookings.
- Check implied share of the reachable market, using a market size the user sources.
- Check revenue per employee and average deal size against the past.
- Look at the first forecast period next to the last actual period. A jump at the boundary usually means a driver is mis-set.

## Ask the user

Driver values are business judgements. Propose a method, show where each starting value came from (history, a contract, a sales plan), and ask the user to set or confirm every input. Mark any input that is the agent's placeholder so it cannot be mistaken for the user's view.
