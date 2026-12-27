---
name: dot-spreadsheet-workflow
description: Organize, calculate, and audit spreadsheet data. Use when the user explicitly requests this workflow or the request clearly matches it.
---

# Spreadsheet Workflow

An independent, text-only adaptation for personal agents, inspired by Anthropic (https://skills.sh/anthropics/skills/xlsx). It is not the upstream package and contains no executable code or added permissions.

1. Identify the workbook, sheet, desired calculation or output, date range, units, and currency. Keep original values and the user's existing workflow.
2. Inspect headers, types, duplicates, blank values, and formulas. Make missing or inconsistent data visible rather than guessing.
3. Use transparent formulas or calculations and maintain clear labels. Validate totals against source rows; check boundary cases and references.
4. Preserve existing sheets and formatting unless change is requested. For charts, choose an appropriate representation and label units and time periods.
5. Inspect the finished file or supplied ranges where possible. Report checked results and uncertainties separately; do not claim a financial forecast is guaranteed.

Use the user's current language and the currently available authorized tools. Keep the gist concise by default.
