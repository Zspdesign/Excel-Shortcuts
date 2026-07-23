---
category: Financial Functions
tags: [formula]
---
# FV / PV First Principles

Category:: [[Financial Functions]]

**Shortcut / formula:** `FV = CF₀ × (1+r)^T   ·   PV = FV ÷ (1+r)^t`

Compounding forward: FV = CF₀ × (1+r)^T, where period 0 is today. Discounting back: PV = FV ÷ (1+r)^t. Chained together, PV = CF₀ × (1+rₐ)^t ÷ (1+r_b)^t — and the growth rate rₐ need not equal the discount rate r_b.

> [!tip] Best practice
> Knowing the raw algebra lets you sanity-check what PV()/NPV() return — and handle cases where the growth and discount rates differ.

## Learn more
- [More on Financial Functions](https://exceljet.net/functions)
