---
name: sensitivity-table-builder
description: Builds one-way and two-way sensitivity tables and tornado charts that show how a chosen output such as cash, profit, IRR or valuation moves when key inputs change, with ranges grounded in history, a centre value that matches the base case, and fast, correct recalculation. Use when someone asks "make a sensitivity table", "sensitivity analysis in Excel", "two-way data table", "tornado chart", "which assumption matters most", "how sensitive is the valuation to WACC and growth", or "what-if table in my model".
license: MIT
---

# Sensitivity Analysis Tables and Tornado Charts

A sensitivity table answers "how much does the answer move if this input is wrong?". Done well, it tells the user which two or three assumptions deserve their time. Done badly, with arbitrary ranges and a centre that does not match the model, it gives false comfort.

## Choose the output and the inputs

Ask the user which single output matters for the decision: minimum cash, year-three EBITDA, equity value per share, project IRR, months of runway, covenant headroom. One table per output.

Then pick inputs. Good candidates are the drivers the user is least sure of and that feed the output strongly. A quick way to find them is a one-at-a-time flex of each driver, ranked by impact (the tornado below). Run that first, then build two-way tables only for the top pairs.

## Set honest ranges

The range is the most important design choice, and the one most often done carelessly.

- Base ranges on evidence: the spread of the driver in past years, the range in a supplier quote, the gap between management's plan and last year's actual.
- Ranges do not have to be symmetric. A price can be more likely to fall than rise; a launch date slips later more often than it moves earlier.
- Use the driver's own units. "Churn 2% to 5% per month" is clearer than "churn plus or minus 20%".
- Keep step sizes even so the table reads cleanly, and include the base value exactly as one of the steps.

## Two-way data table mechanics

In spreadsheet programs with a data table tool (often under What-If Analysis), the layout is:

```text
          | input B values ->
  output  |  b1     b2     b3     b4     b5
  --------+---------------------------------
  a1      |
  a2      |        results fill here
  a3      |
  input A values down the side
```

- The top-left corner cell links to the output.
- Row values are fed to one input cell and column values to another. Both input cells must be on the same sheet as the table in the common programs. If the real inputs live on the inputs sheet, add an override cell next to the table and have the input pick the override when it is filled.
- Data tables recalculate the whole model once per cell. A 7 x 7 table is 49 full recalculations. Set calculation to "automatic except data tables" while building, and remind the user to recalculate before reading results.
- Data tables and iterative circular calculation together can give unstable results. Remove the circularity or check the table results against manual runs.
- Programs without data tables need another method: a short script or macro that sets each input, recalculates and records the output, or a formula-based version if the model is small.

## Prove the table is right

- The cell at the base values must equal the model's live output exactly. If it does not, the table is wired to the wrong input or cell.
- Pick one off-centre cell, type those input values into the model by hand, and compare. They must match.
- Results should move in a sensible direction and fairly smoothly. A sudden jump usually means a threshold in the model (a step cost, a covenant, a revolver limit) or an error. Find out which.
- Reset any override cells to blank after use and confirm the base case is restored.

## Tornado chart

For a one-at-a-time view across many inputs:

```text
For each driver:
  low result  = output with driver at its low value, all else at base
  high result = output with driver at its high value, all else at base
  swing       = |high result - low result|
Sort by swing, largest at the top, and plot as horizontal bars around the base output.
```

The chart shows which inputs dominate. It does not show what happens when several inputs move together; that is what scenarios are for.

## Reading and presenting

- State the output, its units and the live scenario above the table.
- Shade cells that breach a limit the user cares about: cash below the minimum, a covenant failed, IRR below the hurdle the user sets.
- Tell the user what the table means in words: "Each extra point of monthly churn reduces year-three revenue by about X", or "valuation is more sensitive to the discount rate than to margin across these ranges".
- Avoid implying probability. A sensitivity table shows outcomes for chosen values, not their likelihood.

## For valuation tables

The classic discount rate by long-term growth table needs one more check: every cell must have growth below the discount rate, and the implied exit multiple in each cell should be plausible. Grey out or remove combinations the user agrees are not credible rather than showing extreme values that dominate the reader's eye.
