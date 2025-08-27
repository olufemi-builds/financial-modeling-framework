# financial-modeling-framework

A growing Excel-based financial modeling toolkit by **OlufemiO**.

This project is designed to evolve into a full-featured financial modeling framework for real-world investment analysis. It goes beyond templates and demos — it's a structured, scalable approach to decision-making.

## ✅ Current Features
- Cash flow structure with Net Cash Flow, Discount Factor, Discounted CF, and Cumulative CF
- Active formulas for:
  - Net Present Value (NPV)
  - Internal Rate of Return (IRR)
  - Return on Investment (ROI)
  - Payback Period (decimal and formatted)


## 📊 Metrics Calculated

These are the key financial metrics computed in the current version of the model:

- **NPV**: `=SUMPRODUCT(C4:G4, C5:G5) + B4`
- **IRR**: `=IRR(B4:G4)`
- **ROI**: `=(SUM(C4:G4) + B4) / ABS(B4)`
- **Payback Period (Decimal)**:
```excel
=IFERROR(
  MATCH(TRUE, C6:G6 > 0, 0) - 1 +
  ABS(INDEX(C6:G6, MATCH(TRUE, C6:G6 > 0, 0) - 1)) /
  INDEX(C4:G4, MATCH(TRUE, C6:G6 > 0, 0)),
"N/A")



## 🚀 Roadmap
Planned enhancements include:
- Scenario modeling sheets (Base, Best, Worst, Enhanced)
- Sensitivity analysis using two-variable data tables
- Interactive dashboards with charts and summary metrics
- Solver setup for optimization (e.g., maximize NPV under constraints)
- Goal Seek integration for break-even and target analysis

> **Note:** These enhancements are not yet implemented in the current version but are actively being developed.


## 🎯 Purpose
To build better financial models that empower analysts, entrepreneurs, and decision-makers — with clarity, flexibility, and depth.

## 📁 File
- `Investment_Model_With_Solution_OlufemiO.xlsx`: Includes the current structure and formulas for replication and learning.

---

Created by **OlufemiO**  
Feel free to fork, adapt, and contribute.
