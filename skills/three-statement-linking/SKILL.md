---
name: three-statement-linking
description: Connects the income statement, balance sheet and cash flow statement of a forecast so that net income flows to retained earnings, every balance sheet movement has a cash flow line, cash comes from the cash flow and not a plug, and the balance sheet balances in every period. Use when someone asks "how do I link the three financial statements", "build a three statement model", "integrated financial model", "3 statement model in Excel", "indirect cash flow from my forecast", or has schedules built but no connected statements.
license: MIT
---

# Three-Statement Model: Linking the Financial Statements

A three-statement model is integrated when cash is calculated, not forced. The balance sheet then balances as a proof that every flow was counted once. If cash is used as a balancing figure, the model can never prove itself, and errors hide inside the cash line.

## Order of build

1. Income statement down to net income, using the revenue, cost, depreciation, interest and tax schedules.
2. Balance sheet lines other than cash, each linked to the closing balance of its schedule.
3. Equity: share capital roll-forward and retained earnings roll-forward.
4. Cash flow statement using the indirect method, built from the income statement and balance sheet changes.
5. Closing cash from the cash flow statement, linked to the balance sheet.
6. The balance check.

Build one period fully, check it, then copy across. Fixing a link in one column is easier than in sixty.

## Link map

Every balance sheet line other than cash must appear in the cash flow, either directly or through its schedule. This table is the map to check against.

| Balance sheet line | Comes from | Cash flow line |
| --- | --- | --- |
| Receivables, inventory, prepayments | Working capital schedule | Operating: change in working capital |
| Payables, accruals, deferred revenue | Working capital schedule | Operating: change in working capital |
| Fixed assets, intangibles | Fixed asset schedule | Investing: capex, disposal proceeds; operating: depreciation added back |
| Tax payable | Tax schedule | Operating: tax expense less tax paid, or tax paid shown directly |
| Debt | Debt schedule | Financing: drawdowns and repayments |
| Share capital | Equity inputs | Financing: shares issued or bought back |
| Retained earnings | Net income less dividends declared | Operating: net income; financing: dividends paid |
| Dividends payable, if any | Dividend inputs | No extra line: dividends paid = declared - increase in dividends payable |
| Cash | Cash flow statement | Closing cash |

## Indirect cash flow, written out

```text
Net income
+ Depreciation and amortisation
+ Other non-cash charges (share-based pay, provisions, impairment)
- Gains on disposal / + losses on disposal
+/- Change in working capital  (asset up = cash down; liability up = cash up)
+/- Change in tax payable
= Cash from operations
- Capex
+ Disposal proceeds
= Cash from investing
+ Debt drawn - debt repaid
+ Shares issued - shares bought back
- Dividends paid
= Cash from financing
Net change in cash = operations + investing + financing
Closing cash = opening cash + net change in cash
```

Interest can sit in operating or financing depending on the accounting standard and the company's policy. Follow the user's historical accounts so forecast and actual cash flows compare.

## Tax: charge versus payment

The tax charge on the income statement is rarely the tax paid in the same period. Build a small roll-forward: opening tax payable + tax charge - tax paid = closing tax payable. Tax payment timing (instalments, payment after year end) differs by country. Ask the user for their payment dates or have them check with their accountant. Losses carried forward can reduce future tax; rules on how much and for how long also vary, so model them only with rules the user confirms.

## Retained earnings and dividends

```text
Opening retained earnings
+ Net income
- Dividends declared
= Closing retained earnings
```

If dividends are declared in one period and paid in the next, the gap sits in dividends payable. Whether dividends can be paid at all may depend on distributable reserves and on debt covenants. Flag it if the model pays dividends while a lender test is tight.

## The balance check

```text
Check = total assets - total liabilities - total equity
```

Show it in every column with conditional formatting, round to a small tolerance to avoid floating point noise, and send it to the master check. The historical columns must balance before any forecast column is trusted. If it does not balance, use the balance-check-debugging skill rather than patching.

## Traps

- **Cash as a plug.** Setting cash = liabilities + equity - other assets makes the check always zero and proves nothing. Never do it, and remove it if found.
- **A balance with no cash flow line.** Adding a new balance sheet item (a provision, a deposit) without its change in the cash flow breaks the balance by exactly that change.
- **Sign flips.** A working capital change with the wrong sign breaks the balance by twice the change. A difference that is double a known number is a strong hint.
- **Opening balances.** The first forecast period's opening balances must link to the last actual balance sheet, not to typed numbers.
- **Negative cash.** If closing cash goes below zero, the model needs a funding line (a revolver or an equity input), or the result must be flagged as a funding need. Negative cash on a balance sheet is not a real position.

## Before handing over

Ask the user to look at the three statements together for the first two forecast periods and confirm the story makes sense: profit, cash generation, what the cash was spent on. If the user's file is being edited, describe the link changes first and get their OK before rewiring their statements.
