---
name: model-purpose-and-scope
description: Turns a vague request for a financial model into a one-page scope note that names the decision the model supports, its users, the outputs, horizon, period length, level of detail, currency and what is left out, all agreed before any formula is written. Use when someone says "build me a financial model", "I need financial projections for my business", "startup financial model for investors", "budget model", "where do I start my projections", "how detailed should my model be", or hands over a half-built spreadsheet with no clear purpose.
license: MIT
---

# Scope a Financial Model Before You Build It

Most failed models fail before the first formula. They answer a question nobody asked, carry far more detail than the decision needs, or cannot be updated by the person who has to live with them. This skill produces a short scope note and gets the user to agree to it. Building starts only after that.

## Start with the decision

Ask what will be decided with the model and by whom. The answer sets almost everything else.

- "Can we afford to hire three engineers next year?" needs a monthly cash view for 12 to 24 months.
- "What is this business worth?" needs annual cash flows long enough to reach a steady state, plus a valuation bridge.
- "Will the bank lend to us?" needs the lender's covenant definitions and a downside case.
- "What price should we charge?" may need only a unit economics sheet, not three statements.

If the user cannot name a decision, offer these examples and ask which is closest. A model built "to have a model" grows without limit and is trusted by no one.

## Questions for the user

Work through these in one conversation. Write the answers down; they become the scope note.

1. Who reads the outputs, and who will update the inputs next quarter? A model for a board pack and a model a founder edits alone need different levels of polish and protection.
2. Which outputs must appear? Common ones: revenue, gross margin, EBITDA, net income, closing cash, funding need, debt covenants, valuation, payback.
3. Horizon and period length. Monthly for near-term cash, quarterly or annual further out. A common pattern is monthly for the first one or two years and annual after that; confirm the user wants that.
4. Fiscal year end, and whether periods follow calendar months or a 4-4-5 week pattern.
5. Entities and currencies. One company, a group, or several units that must be added up? Which currency is the reporting currency?
6. Accounting basis of the actuals: which standard the accounts follow, cash or accrual records, audited or management accounts. Ask; do not assume.
7. Where actuals come from and how many years exist.
8. Scenarios needed: base only, or base plus named alternatives.
9. Software: which spreadsheet program, whether macros are allowed, whether others open the file on a different program.
10. Deadline and how much review time the user has.

## Match detail to the decision

Detail costs time to build, check and update. Add a line item only if it changes the decision or a lender, investor or tax rule demands it.

| Purpose | Typical horizon | Period | Level of detail |
| --- | --- | --- | --- |
| Cash runway, hiring plan | 12 to 24 months | Monthly | Payroll by person or role, major cost lines, collections timing |
| Annual budget | 1 year | Monthly | Department cost lines, revenue by product or channel |
| Fundraising plan | 3 to 5 years | Monthly then annual | Revenue drivers, headcount, funding rounds |
| Valuation | Until cash flows are steady, often 5 to 10 years | Annual | Drivers for revenue, margin, capex and working capital |
| Lending case | Loan life | Quarterly or annual | Debt terms, covenants, downside case |

These are starting points, not rules. Say so to the user.

## Write the scope note

Produce this and ask the user to confirm or correct it before building.

```text
MODEL SCOPE NOTE
Decision supported:   ...
Primary users:        ... (reads outputs) / ... (updates inputs)
Key outputs:          ...
Horizon and periods:  ... months monthly, then ... years annual
Fiscal year end:      ...
Entities / currency:  ... / reporting in ...
Actuals:              source ..., periods ..., basis ...
Scenarios:            base, ...
Out of scope:         ... (e.g. tax structuring, consolidation of subsidiary X)
Software:             ..., macros yes/no
Open questions:       ...
Review date:          ...
```

"Out of scope" matters as much as the rest. It stops the model from quietly growing, and it tells readers what the numbers do not cover.

## Common traps

- **Too much detail too early.** A 400-row cost model built before the revenue logic is agreed gets rebuilt. Draft the revenue drivers and the cash line first, then add cost detail.
- **One model for every purpose.** A budget, a valuation and a lender case have different horizons and audiences. Linking them through a shared driver sheet is often cleaner than one huge file.
- **Precision that is not there.** A five-year forecast to the last unit of currency suggests accuracy that does not exist. Agree on rounding for outputs, such as thousands.
- **No owner.** If nobody will update the model after it is built, a simpler model that someone can maintain is worth more.
- **Silent tax and legal assumptions.** Tax rates, payroll charges and allowances differ by country and change over time. Mark them as inputs to be confirmed with the user's accountant, and never fill them from memory.

## Before moving on

Confirm the scope note with the user in writing. If they are building for investors or lenders, suggest they ask the reader what format and definitions they expect; it saves a rebuild. Then hand over to the layout and driver work.
