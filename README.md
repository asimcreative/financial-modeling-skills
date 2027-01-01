# Financial Modeling Skills: 16 agent skills for financial modeling in Excel or Google Sheets: three-statement models, DCF valuation, 13-week cash flow and model review

**Financial Modeling Skills is a free, open-source collection of 16 agent skills for building and checking financial models in Excel or Google Sheets: three-statement models, DCF valuation, 13-week cash flow forecasts, revenue and headcount forecasts, debt schedules, scenario and sensitivity analysis, and model review. Each skill is a SKILL.md file that tells an AI agent what to ask first, the order of work, the traps experts watch for and how to prove the numbers are right. They use the open Agent Skills format, so they work in Claude Code, Codex, Cursor and other agents.**

[![CI](https://github.com/asimcreative/financial-modeling-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/asimcreative/financial-modeling-skills/actions/workflows/ci.yml) [![Skills: 16](https://img.shields.io/badge/skills-16-0c6b4e.svg)](#all-16-skills) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

**[Browse and search the skills on the website](https://asimcreative.github.io/financial-modeling-skills/)**

If these skills save you time, a ⭐ star on GitHub helps other people find them.

> **Note:** These skills teach modelling methods for education and planning. They are not financial, investment, tax or accounting advice. Forecasts and valuations are estimates that can be wrong, so confirm important decisions, tax rules and accounting treatments with a qualified professional.

## Install

Choose skills from a list, for any supported agent (needs Node.js 22 or newer):

```bash
npx skills add asimcreative/financial-modeling-skills
```

Install one skill by name:

```bash
npx skills add asimcreative/financial-modeling-skills --skill balance-check-debugging
```

In Claude Code, add the marketplace once, then install the plugin:

```text
/plugin marketplace add asimcreative/financial-modeling-skills
/plugin install financial-modeling-skills@financial-modeling-skills
```

To install by hand, copy a folder from `skills/` into your agent's skills folder, for example `.claude/skills/`.

## All 16 skills

| Skill | What it does |
| --- | --- |
| [balance-check-debugging](skills/balance-check-debugging/SKILL.md) | Finds why a financial model's balance sheet does not balance, by locating the first broken period, reading the size and pattern of the difference, and testing each balance sheet movement against its cash flow line until the missing or wrong link is found, without plugging cash. |
| [cost-and-headcount-forecast](skills/cost-and-headcount-forecast/SKILL.md) | Forecasts cost of sales and operating expenses by how each cost really behaves (variable, fixed, step or semi-variable) and builds a headcount plan by role and start date with salary, part-time share, employer costs, raises and hiring lag. |
| [dcf-valuation-build](skills/dcf-valuation-build/SKILL.md) | Builds a discounted cash flow (DCF) valuation on top of a forecast, with unlevered free cash flow, a documented WACC, mid-period or date-based discounting, a terminal value cross-checked by perpetuity growth and exit multiple, and a clear bridge from enterprise value to equity value per share. |
| [debt-and-interest-schedule](skills/debt-and-interest-schedule/SKILL.md) | Models loans, bonds and revolving credit lines tranche by tranche, with drawdowns, scheduled and optional repayments, cash sweeps, fees, fixed or floating interest, interest on cash, covenant tests, and safe handling of the interest circular reference. |
| [fixed-asset-schedule](skills/fixed-asset-schedule/SKILL.md) | Builds the capital expenditure, depreciation and amortisation schedule for a model, with a PP&E roll-forward of asset balances, depreciation by asset class and by year of purchase, run-off of the existing asset base, disposals, and a separate note on tax depreciation. |
| [historical-financials-cleanup](skills/historical-financials-cleanup/SKILL.md) | Brings past financial statements into a model so they tie to the source accounts, map cleanly to model line items from the trial balance, balance in every year, and separate one-off items from recurring performance, with every adjustment written down. |
| [model-assumptions-log](skills/model-assumptions-log/SKILL.md) | Creates and keeps an assumptions register for a financial model, so every key input has a plain description, unit, value, source, date, owner, confidence level and sensitivity note, and every change is recorded with who made it and why. |
| [model-layout-standards](skills/model-layout-standards/SKILL.md) | Sets up the structure of a spreadsheet financial model so other people can follow, check and update it, with separate input, calculation and output areas, one timeline, consistent columns, cell colour rules, sign conventions, period flags and a checks sheet. |
| [model-purpose-and-scope](skills/model-purpose-and-scope/SKILL.md) | Turns a vague request for a financial model into a one-page scope note that names the decision the model supports, its users, the outputs, horizon, period length, level of detail, currency and what is left out, all agreed before any formula is written. |
| [model-review-checklist](skills/model-review-checklist/SKILL.md) | Reviews a financial model built by someone else, in a fixed order from purpose and structure to integrity checks, formula consistency, hardcodes, timing, signs, assumptions and outputs, and records each finding with location, impact and severity in an issue log without silently changing the file. |
| [revenue-driver-model](skills/revenue-driver-model/SKILL.md) | Builds a revenue forecast from the drivers that really create sales, such as customers and churn, units and price, capacity and utilisation, or pipeline and win rate, instead of a single growth percentage, and tests the result against history and capacity. |
| [scenario-switch-setup](skills/scenario-switch-setup/SKILL.md) | Adds named scenarios such as base, upside and downside to a financial model with one selector cell, a scenario input block, coherent cases built from linked driver changes, a live-case label on every output and a results table that compares cases without stale pasted values. |
| [sensitivity-table-builder](skills/sensitivity-table-builder/SKILL.md) | Builds one-way and two-way sensitivity tables and tornado charts that show how a chosen output such as cash, profit, IRR or valuation moves when key inputs change, with ranges grounded in history, a centre value that matches the base case, and fast, correct recalculation. |
| [thirteen-week-cash-forecast](skills/thirteen-week-cash-forecast/SKILL.md) | Builds a weekly direct cash forecast for about thirteen weeks from real receipts and payments, with customer collections by expected date, payroll and tax dates, supplier runs, debt service, minimum cash and facility headroom, and a weekly roll that compares forecast with actual. |
| [three-statement-linking](skills/three-statement-linking/SKILL.md) | Connects the income statement, balance sheet and cash flow statement of a forecast so that net income flows to retained earnings, every balance sheet movement has a cash flow line, cash comes from the cash flow and not a plug, and the balance sheet balances in every period. |
| [working-capital-schedule](skills/working-capital-schedule/SKILL.md) | Forecasts receivables, inventory, payables, deferred revenue, accruals and prepayments using days, collection profiles or balance drivers, scaled correctly for monthly, quarterly or annual periods, and links the cash effect into the cash flow with the right sign. |

## Good skills to try first

| Your problem | Skill |
| --- | --- |
| My balance sheet does not balance and I cannot find why | [balance-check-debugging](skills/balance-check-debugging/SKILL.md) |
| I need to link my income statement, balance sheet and cash flow statement | [three-statement-linking](skills/three-statement-linking/SKILL.md) |
| My revenue forecast is just last year plus 20 percent | [revenue-driver-model](skills/revenue-driver-model/SKILL.md) |
| I need a DCF valuation and I am not sure about WACC or terminal value | [dcf-valuation-build](skills/dcf-valuation-build/SKILL.md) |
| Someone sent me a model and I have to check it before the board meeting | [model-review-checklist](skills/model-review-checklist/SKILL.md) |
| Will we have enough cash to make payroll over the next 13 weeks | [thirteen-week-cash-forecast](skills/thirteen-week-cash-forecast/SKILL.md) |

## Who it is for

For finance analysts, accountants, founders, students and consultants who build forecasts in spreadsheets and want an agent that works like a careful modeller. You get a scoping note before the first formula, layouts others can follow, driver-based revenue and cost builds, schedules that link cleanly into balancing statements, scenario switches and sensitivity tables that tell the truth, and a review method that finds errors before a board, bank or investor does.

## How a skill works

1. The agent sees only the name and description of each installed skill.
2. When your request matches a description, the agent loads the full instructions.
3. The agent follows the steps, checks the result, and tells you what it did and what it could not check.

You can also name a skill yourself: "Use the balance-check-debugging skill."

## What is in each skill

- **A clear trigger:** the situations and the words people use when they need it.
- **The order of work:** what to find out first and what to do next.
- **Known traps:** the mistakes that cause real problems.
- **Proof:** how to check that the result is right.
- **Limits:** what needs your decision or approval, and what the agent must not guess.

## Quality checks

`npm test` runs on every change. It checks the format of every skill, every relative link, the syntax of code samples, filler wording and promises that cannot be kept, and how much text any two skills share. It cannot prove that advice fits your situation, so review what your agent does.

## FAQ

### What is a three-statement financial model?

It is a forecast where the income statement, balance sheet and cash flow statement are linked, so profit flows into equity, balance sheet changes flow into cash, and cash is calculated rather than forced. A balance sheet that balances in every period is the proof that the links are complete.

### Why does my balance sheet not balance in my financial model?

Usually a balance sheet line has no matching cash flow line, a working capital change has the wrong sign, retained earnings are not linked to net income, or an opening balance points to the wrong cell. The size and pattern of the difference across periods narrow it down quickly; never fix it by plugging cash.

### How do you calculate terminal value in a DCF?

Two common ways: perpetuity growth, final-year free cash flow x (1 + g) / (WACC - g), and exit multiple, a final-year metric such as EBITDA x a multiple. Compute both, check the multiple implied by the growth method and the growth implied by the multiple, and keep growth below the discount rate. A valuation for a sale, a dispute or a tax filing needs a qualified professional.

### What is a 13-week cash flow forecast?

It is a weekly forecast of actual receipts and payments for about the next quarter, used to see whether a business can pay its bills, payroll and debt service. Each week the past week is replaced with actual bank movements and a new week is added at the end.

### How do I avoid a circular reference from interest in Excel?

The simplest way is to charge interest on the opening debt and cash balances, which removes the loop. If you need average balances, turn on iterative calculation and add a circuit breaker cell that can switch the loop off when an error appears.

### What is the difference between scenario analysis and sensitivity analysis?

Sensitivity analysis moves one or two inputs and shows how an output changes. Scenario analysis changes a set of related drivers together to tell a different but coherent story, such as slower sales with later customer payments.

### What are agent skills?

An agent skill is a folder with a SKILL.md file: a short description that says when it applies, and instructions for doing one kind of task well. The agent reads the full instructions only when your request matches the description.

### Which tools can use these skills?

Any agent that supports the open Agent Skills format, including Claude Code, Codex, Cursor and GitHub Copilot. The files are plain Markdown, so you can also paste one into any chat assistant.

### Are these skills free for commercial work?

Yes. The MIT license covers personal, client and commercial use.

### Can I suggest or fix a skill?

Yes. Open an issue or a pull request at https://github.com/asimcreative/financial-modeling-skills. Corrections with a source are the most welcome.

## See also

- [web-dev-skills](https://github.com/asimcreative/web-dev-skills): 410 agent skills for web developers
- [More open-source projects by the author](https://github.com/asimcreative)

If a skill saved you time, a star helps other people find it.

## License and author

[MIT](LICENSE). Made by [Muhammad Asim Saleem](https://www.asimsaleem.dev), a full-stack developer from Karachi, Pakistan.
