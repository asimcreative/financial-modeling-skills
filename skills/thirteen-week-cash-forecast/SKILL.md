---
name: thirteen-week-cash-forecast
description: Builds a weekly direct cash forecast for about thirteen weeks from real receipts and payments, with customer collections by expected date, payroll and tax dates, supplier runs, debt service, minimum cash and facility headroom, and a weekly roll that compares forecast with actual. Use when someone asks for a "13 week cash flow forecast", "weekly cash forecast template", "short-term cash forecast", "will we make payroll", "cash crunch plan", "liquidity forecast", or a lender or adviser has asked for a rolling cash forecast.
license: MIT
---

# 13-Week Cash Flow Forecast

A three-statement model shows where the business is heading over years. A thirteen-week forecast shows whether it can pay its bills next Friday. It is built from expected receipts and payments, not from profit, and it is checked against actual bank balances every week. When cash is tight, it is the most important spreadsheet in the company.

## What to gather

Ask the user for:

- Opening bank balances for every account, on a stated date, and any facility limits and current drawings.
- Aged receivables: who owes what and since when, plus the expected payment date for large items from whoever manages collections.
- Aged payables and the supplier payment run schedule.
- Payroll dates, amounts and the dates payroll taxes and contributions are due.
- Rent, loan payments, leases, insurance, subscriptions and other fixed payment dates.
- Tax payment dates for sales tax, income tax instalments and other filings. These differ by country and business; take them from the tax authority's calendar or the user's accountant.
- Known one-off items: capex, deposits, legal costs, owner drawings, grants, asset sales.

## Layout

One column per week, with a defined week-ending day. Rows grouped as:

```text
Opening cash
Receipts
  Customer collections (by major customer, then "other")
  Other receipts (grants, asset sales, tax refunds, funding)
Payments
  Payroll (net pay)
  Payroll taxes and contributions
  Suppliers (by key supplier, then "other")
  Rent and premises
  Tax payments
  Debt service (interest, principal)
  Capex and one-offs
Net cash flow
Closing cash = opening + receipts - payments
Facility available = limit - drawn
Liquidity headroom = closing cash + facility available - minimum cash
```

The minimum cash level is the user's decision: enough to cover timing slips and a payroll. Ask for it.

## Collections: the hardest row

- Forecast large customers one by one, using their actual payment behaviour, not the invoice terms. A customer on 30-day terms who pays in 50 days should be forecast at 50.
- Forecast new sales for the weeks ahead with a collection lag from the sales forecast, kept separate from collecting old invoices.
- Treat overdue and disputed invoices with caution. Leave them out of the base forecast, or show them on a separate "upside" row, unless the user has a firm payment date.

## Payments: the forgotten ones

The items most often missed are lumpy: quarterly sales tax, annual insurance, bonus payments, months with an extra payroll run (five weekly runs, or three fortnightly runs), loan payments that are not monthly, and payments that fall on a weekend or holiday and move to the next working day. Walk through the calendar week by week with the user.

## The weekly roll

Every week:

1. Replace the past week's forecast with actual bank movements.
2. Compare actual against forecast for each row and record the variance and its reason.
3. Add a new week at the end, so the horizon stays at thirteen weeks.
4. Update collection dates and payment plans with what was learned.

Track forecast accuracy over time. If collections are always late against forecast, the forecast method needs to change, not just the numbers.

## Link to the longer model

The direct forecast and the three-statement model should tell the same story. Each month, compare the sum of weekly flows with the month's cash movement in the integrated model and explain differences. Large gaps usually come from working capital assumptions in the longer model.

## When headroom runs short

If the forecast shows liquidity headroom below zero in any week, tell the user plainly and early, with the week and the size of the gap. Possible responses include chasing specific receivables, timing discretionary payments, talking to the lender about the facility, and seeking new funding. These are the user's decisions, and some, such as delaying statutory payments or wages, can carry legal consequences that depend on the country. Suggest the user takes advice from their accountant or an insolvency or restructuring professional if a shortfall looks likely. The agent must not contact customers, suppliers, lenders or tax authorities, or move money, on the user's behalf without the user's explicit approval.
