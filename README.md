# NVIDIA (NVDA) – 5-Year DCF Valuation Model

A financial modelling project using Microsoft Excel to estimate NVIDIA Corporation's intrinsic value through Discounted Cash Flow (DCF) analysis, financial forecasting, scenario planning, and sensitivity analysis.

## Project Overview

This project focuses on building a five-year DCF valuation model for NVIDIA Corporation (NASDAQ: NVDA).

The objective was to understand how projected financial performance, free cash flow, discount rates, and long-term growth assumptions influence the estimated intrinsic value of a company.

The model incorporates revenue projections, free cash flow forecasts, WACC assumptions, terminal value calculations, and multiple valuation scenarios.

## Project Objectives

- Develop a structured five-year financial forecast.
- Estimate company value using the DCF methodology.
- Understand the role of WACC in discounting future cash flows.
- Calculate terminal value using the Gordon Growth Model.
- Evaluate valuation outcomes under different assumptions.
- Identify key business and financial drivers affecting NVIDIA's valuation.

## Financial Model Structure

The Excel workbook contains eight worksheets:

| Worksheet | Description |
|---|---|
| Assumptions | Key valuation inputs, WACC and discount factors |
| Revenue Projections | Five-year revenue forecast and growth rates |
| FCF Projections | Projected free cash flow and growth rates |
| DCF Calculations | Present value calculations and enterprise value |
| Sensitivity Analysis | WACC, terminal growth and scenario analysis |
| Key Value Drivers | Business factors influencing future performance |
| Sources & References | Research references and financial assumptions |
| Model Notes | Methodology, limitations and disclaimers |

## Key Model Assumptions

| Assumption | Value |
|---|---:|
| WACC | 13.9% |
| Terminal Growth Rate | 2.5% |
| Risk-Free Rate | 4.33% |
| Levered Beta | 1.93 |
| Market Risk Premium | 5.0% |
| Equity Weight | 99.6% |
| Projection Period | 5 years |

## Financial Projections

The model uses the following forecast inputs:

| Fiscal Year | Revenue (USD bn) | Free Cash Flow (USD bn) |
|---|---:|---:|
| FY2025 | 130.5 | 61 |
| FY2026 | 205 | 96 |
| FY2027 | 272 | 145 |
| FY2028 | 310 | 180 |
| FY2029 | 345 | 210 |

These figures are model inputs and projections, not guaranteed future company results.

## DCF Valuation Methodology

The valuation follows these steps:

1. Forecast free cash flow over the five-year projection period.
2. Estimate WACC as the discount rate.
3. Discount each projected free cash flow to its present value.
4. Calculate terminal value using the Gordon Growth Model.
5. Discount terminal value to its present value.
6. Add the present values to estimate enterprise value.
7. Add the assumed net cash and investments to estimate equity value.
8. Divide equity value by assumed shares outstanding to estimate implied value per share.

**Terminal Value Formula:**

Terminal Value = FCF × (1 + g) / (WACC − g)

Where:
- FCF = Terminal-year free cash flow
- g = Perpetual growth rate
- WACC = Weighted Average Cost of Capital

## Base-Case Valuation Results

Using the model's current assumptions:

| Valuation Metric | Result |
|---|---:|
| Present Value of Projected FCF | $442.18B |
| Terminal Value | $1,888.16B |
| Present Value of Terminal Value | $984.96B |
| Enterprise Value | $1,427.14B |
| Net Cash & Investments | $65.00B |
| Implied Equity Value | $1,492.14B |
| Shares Outstanding | 27.50B |
| **Implied Value Per Share** | **$54.26** |

These are model-derived estimates based on the supplied assumptions, not market price targets.

## Sensitivity Analysis

The model evaluates how changes in WACC and terminal growth affect the estimated equity value.

### WACC Sensitivity

Terminal growth held constant at 2.5%.

| WACC | Equity Value | Implied Value/Share |
|---|---:|---:|
| 12.9% | $1,648.72B | $59.95 |
| 13.9% | $1,492.14B | $54.26 |
| 14.9% | $1,361.34B | $49.50 |

### Terminal Growth Sensitivity

WACC held constant at 13.9%.

| Terminal Growth | Equity Value | Implied Value/Share |
|---|---:|---:|
| 1.5% | $1,403.88B | $51.05 |
| 2.5% | $1,492.14B | $54.26 |
| 3.5% | $1,597.38B | $58.09 |

### Combined Scenarios

| Scenario | WACC | Growth | Implied Value/Share |
|---|---:|---:|---:|
| Bull Case | 12.9% | 3.5% | $64.76 |
| Base Case | 13.9% | 2.5% | $54.26 |
| Bear Case | 14.9% | 1.5% | $46.87 |

## Key Business Value Drivers

The project considers several factors that may influence NVIDIA's future financial performance:

- Data center expansion and AI infrastructure demand.
- GPU demand for AI training and inference.
- Gross margin sustainability.
- Research and development expenditure.
- Capital expenditure and cash flow generation.
- Product development cycles, including Blackwell and Rubin.
- Competition from AMD, Intel, and custom AI chips.
- Export controls and geopolitical risks.

## Tools & Technologies

- **Microsoft Excel:** Financial modelling, calculations, multi-sheet workbook design and sensitivity analysis.
- **S&P Global Ratings:** Financial research reference.
- **SEC Filings:** Company financial information and research reference.
- **Financial Research:** Analysis of business performance, growth assumptions and valuation drivers.

## Skills Demonstrated

- Discounted Cash Flow (DCF) Valuation
- Financial Forecasting
- Free Cash Flow Analysis
- WACC Estimation
- Terminal Value Calculation
- Enterprise and Equity Valuation
- Scenario Analysis
- Sensitivity Analysis
- Financial Research
- Microsoft Excel
- Analytical Thinking

## Key Learnings

Through this project, I developed a better understanding of:

- How future cash flows contribute to intrinsic company valuation.
- Why selecting an appropriate discount rate is important.
- How terminal growth assumptions affect long-term valuation.
- Why sensitivity analysis is essential when evaluating uncertain forecasts.
- How business fundamentals and industry developments influence financial projections.

## Project Files

- `NVIDIA_DCF_Model.xlsx` – Excel workbook containing the complete valuation model and supporting analysis.

## Limitations & Disclaimer

This project is intended for educational and portfolio demonstration purposes only.

The financial projections and valuation assumptions are based on the supplied research inputs and have not all been independently revalidated. Net cash, shares outstanding, forecast figures and source dates should be verified before using the model for any real-world investment analysis.

This project does not constitute investment advice or a recommendation to buy or sell any security.

---

**Author:** Siddharth

**Project:** NVIDIA 5-Year DCF Valuation Model

**Tools:** Microsoft Excel | Financial Research | DCF Modelling
