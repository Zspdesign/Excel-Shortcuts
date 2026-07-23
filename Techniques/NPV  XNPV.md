---
category: Financial Functions
tags: [formula]
---
# NPV / XNPV

Category:: [[Financial Functions]]

**Shortcut / formula:** `=cf0 + NPV(rate, cf1:cfn)`

NPV discounts periodic cash flows — add the period-0 (negative) flow separately. XNPV(rate, cfs, dates) handles irregular, dated flows precisely.

> [!tip] Best practice
> Point NPV() at future periods ONLY, then subtract the period-0 value outside the function. Excel discounts the first argument by one period, so including period 0 inside understates the answer.

## Learn more
- [ExcelJet: NPV](https://exceljet.net/functions/npv-function)
- [More on Financial Functions](https://exceljet.net/functions)
