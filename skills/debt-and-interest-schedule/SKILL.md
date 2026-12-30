---
name: debt-and-interest-schedule
description: Models loans, bonds and revolving credit lines tranche by tranche, with drawdowns, scheduled and optional repayments, cash sweeps, fees, fixed or floating interest, interest on cash, covenant tests, and safe handling of the interest circular reference. Use when someone asks "how do I model a loan", "debt schedule in Excel", "loan amortization schedule for my model", "revolver in a model", "cash sweep", "interest circular reference", "covenant test", "net debt to EBITDA in my model", or when interest in a model is a fixed number.
license: MIT
---

# Debt Schedule, Interest and Revolver Model

Debt links every statement: interest hits the income statement, balances sit on the balance sheet, and drawdowns and repayments move cash. The usual problems are a circular reference that crashes the file, repayments larger than the balance, and covenant tests computed on the wrong definition. This skill builds one block per tranche and keeps the circularity under control.

## Get the terms from the documents

Ask the user for the facility agreement or term sheet, or at least a summary. For each tranche note:

- Amount, currency, drawdown dates or availability period.
- Repayment profile: bullet at maturity, equal instalments, an amortisation table, or a percentage of excess cash (sweep).
- Interest: fixed rate, or base rate plus margin. Which base rate, how often it resets, and whether there is a floor.
- Payment frequency and day count convention.
- Fees: arrangement fee, commitment fee on undrawn amounts, exit or prepayment fees.
- Covenants: each ratio, its exact definition, test dates and limits.
- Security and ranking, if several tranches exist.

Covenant definitions in a facility agreement often adjust EBITDA and net debt in specific ways. Use the agreement's wording, not a textbook ratio, and tell the user to confirm with the lender or their adviser.

## One block per tranche

```text
Opening balance
+ Drawdowns
- Scheduled repayment     = MIN(scheduled amount, opening + drawdowns)
- Optional prepayment     = from the sweep or a user input, capped at what is left
= Closing balance

Interest expense          = rate x balance basis x period fraction
Commitment fee            = fee rate x undrawn amount x period fraction
```

The MIN caps stop a repayment from taking the balance below zero. Add a check that every closing balance is at least zero.

## The revolving credit line

A revolver fills cash shortfalls and is repaid from surplus cash.

```text
Cash before revolver   = opening cash + cash flow before revolver movements
Shortfall              = MAX(0, minimum cash - cash before revolver)
Draw                   = MIN(shortfall, limit - opening revolver balance)
Surplus                = MAX(0, cash before revolver - minimum cash)
Repay                  = MIN(surplus, opening revolver balance)
```

If the draw is capped by the limit and cash is still below the minimum, the model has found a funding gap. Show it as a flagged output, not as negative cash hidden in a total. That flag is often the most important result in the model.

## Interest and the circular reference

Interest on the average balance depends on repayments, which depend on cash, which depends on interest. That loop is circular. Three ways to handle it:

1. **Opening balance interest.** Charge interest on the opening balance. No loop. Slightly wrong when balances change a lot within the period, and the error shrinks with shorter periods. A good default for monthly models.
2. **Average balance with iteration.** Turn on iterative calculation in the spreadsheet settings and add a circuit breaker: an input cell that, when set to 0, replaces the interest formula with 0 or with opening-balance interest. When an error value enters the loop, it feeds on itself; flipping the breaker off and on clears it.
3. **Closed-form or copy-paste macro.** Solve the interest algebraically or with a macro that pastes values. Harder to audit; use only if the user wants it.

Write the chosen method on the cover sheet. Many reviewers and lenders prefer models with no circularity, so ask the user before turning iteration on.

## Floating rates, cash interest and fees

- Put the base rate curve as an input row by period, labelled with its source and date. It is a forecast, so make it part of the scenarios.
- Interest income on cash should use the opening cash balance (or follow the same method as debt), at a deposit rate input.
- Arrangement fees are usually spread over the loan life in the accounts, while the cash is paid at drawdown. Model the cash and the expense separately if the amounts matter; confirm the accounting treatment with the user's accountant.

## Covenant tests

Build a small table per test date:

```text
Test                      Definition (from agreement)       Actual   Limit   Headroom
Net debt / EBITDA         as defined in clause ...           ...      ...     ...
Interest cover            EBITDA / net interest, as defined  ...      ...     ...
```

Headroom is the most useful number: by how much EBITDA could fall before the test fails. Show it in the downside scenario too. A breach in any scenario is something to tell the user plainly.

## Checks and output

- Sum of drawdowns minus repayments equals the change in balances.
- Interest expense divided by the balance basis actually used (opening or average), scaled up to a full year, is close to the input rate plus margin.
- No closing balance is negative; the revolver never exceeds its limit.
- Debt on the balance sheet equals the schedule.

Present balances, interest, repayments, covenant headroom and any funding gap by period. Decisions to draw, repay or renegotiate debt belong to the user and their lender; the model only shows the consequences.
