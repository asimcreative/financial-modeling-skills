---
name: cost-and-headcount-forecast
description: Forecasts cost of sales and operating expenses by how each cost really behaves (variable, fixed, step or semi-variable) and builds a headcount plan by role and start date with salary, part-time share, employer costs, raises and hiring lag. Use when someone asks "how do I forecast expenses", "opex forecast", "build a headcount plan", "payroll forecast", "salary budget for next year", "fixed vs variable costs in my model", or when every cost line in a model is a percent of revenue.
license: MIT
---

# Operating Expense and Headcount Forecast

The most common cost mistake in models is forecasting everything as a percent of revenue. It looks tidy in the base case and gives nonsense in a downside: rent, salaries and software fall as sales fall, so the model shows profit protecting itself. Costs need to be forecast by what drives them.

## Sort every cost line by behaviour

Go through the cost lines from the history with the user and tag each one.

| Behaviour | Moves with | Forecast as | Examples |
| --- | --- | --- | --- |
| Variable | Units or revenue | Cost per unit, or % of revenue | Materials, payment processing, sales commission, shipping |
| Fixed | Time | Amount per period, with inflation and known changes | Rent, insurance, core software, audit |
| Step | Capacity thresholds | Fixed amount that jumps when a trigger is passed | New warehouse, extra shift, a supervisor per 10 staff |
| Semi-variable | Both | Fixed base plus a variable part | Utilities, phone plans with usage, maintenance |
| People | Headcount plan | Role-by-role build | Salaries, employer costs, benefits |

When the history is too short to tell, ask the person who pays the bills. They know which costs fall if sales drop.

## Cost of sales and gross margin

Forecast cost of sales per unit or per revenue stream, not as one blended percent, if margins differ by product. Then check the resulting gross margin against history. If the forecast margin improves, there should be a named reason: a supplier price, a volume discount, a product mix change. Ask the user which.

Watch the boundary between cost of sales and operating costs. Different businesses put delivery, hosting or support staff on different sides. Keep the same classification as the historical accounts so margins are comparable.

## The headcount build

One row per person or per planned role. Columns hold inputs; the period grid holds the calculation.

```text
Inputs per row:  role | team | start date | end date | annual base salary
                 | FTE share (1 = full time) | employer cost rate | benefits per month
                 | raise % | raise month
Period grid:     active fraction = share of the period the person is employed
                 salary cost     = full-time annual salary / 12 x active fraction
                                   x FTE share (monthly model)
                 employer cost   = salary cost x employer cost rate
                 benefits        = benefits per month x active fraction
FTE              = active fraction x FTE share (sum gives full-time equivalents per team)
```

Practical points:

- **Active fraction handles mid-month starts.** A person starting on the 15th of a 30-day month is about half a month. For a simple model, many teams assume starts on the first of the month; state the rule.
- **Employer costs differ by country and change over time.** Social contributions, pension contributions, payroll taxes and their thresholds and caps are set by law. Ask the user where staff are employed and take the rates from the official source or their payroll provider. Never fill them from memory. Where contributions start above a threshold or stop at a cap, one flat rate overstates the cost of low earners and understates or overstates high earners; compute it per person against the thresholds, or use the payroll provider's own costing.
- **Raises take effect on a date.** Model them as a step on that date, not as a smooth monthly growth.
- **Hiring lag.** Planned hires often start later than the plan says. Ask whether to add a delay input, and use it in the downside case.
- **Recruitment and onboarding costs** (agency fees, equipment, software seats per person) belong in rows driven by the number of new starters.
- **Contractors and part-time staff** need their own rows, since employer costs and notice periods usually differ.

## Fixed costs and inflation

Give each fixed cost a base amount, an annual inflation or price change input, and the month it takes effect. Contracted increases (a rent review, a software renewal) go in as known dates and amounts from the contract. Leave inflation as a user input and suggest they source it from a central bank or statistics office forecast, labelled with its date.

## Step costs

Write the trigger explicitly: "one team lead for every 8 support agents, rounded up" becomes `= ROUNDUP(agents / 8, 0)`, and the cost follows. Check the step does not flicker on and off month to month as volume moves around a threshold; if it does, the user may prefer a smoothing rule such as "hire when the threshold is exceeded for two months".

## Checks before handing over

- Total payroll in the first forecast period should be close to the last actual payroll, adjusted for known changes. Reconcile any gap.
- Headcount by team over time should match the hiring plan the managers expect.
- Cost per employee and revenue per employee should be plausible against history.
- In a downside revenue case, fixed costs should stay fixed. If total costs fall in line with revenue, a fixed cost is wired as variable.

## Personal data

A headcount plan with names and salaries is sensitive. Suggest using role titles or employee IDs instead of names, ask who else will see the file, and do not paste salary details into shared places without the user's OK.
