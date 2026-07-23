---
category: IF & Logical Functions
tags: [formula]
---
# Time-Window Gate (IF + OR)

Category:: [[IF & Logical Functions]]

**Shortcut / formula:** `=IF(OR(start>period, period>end), 0, value)`

The workhorse pattern for period-by-period cash flow models: return 0 when the period falls outside a lease/loan window, otherwise run the calculation. Example: =IF(OR($D65>J$7, J$7>$F65), 0, $C65/$E65).

> [!tip] Best practice
> Anchor carefully — dates down the column ($D65) and periods across the row (J$7) — so one formula fills the whole grid correctly.

## Learn more
- [More on IF & Logical Functions](https://exceljet.net/functions)
