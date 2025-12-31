# Exploring Pricing Strategies for PizzaHub

This repository contains the code and analysis for optimizing PizzaHub’s pricing strategy using historical order data (Jan–Apr 2023). The project evaluates two mid-period interventions introduced on **1 Mar 2023**—a **5% food-price discount in Region 3** and a **5% delivery-fee discount in Region 4**—and recommends profit-maximizing pricing policies for Regions 3 and 4. 

## Objective
1) **Estimate demand functions** (price and delivery-fee sensitivity) using historical data.  
2) **Optimize profitability** by recommending pricing strategies that maximize profit, especially in **Region 3 and Region 4**.

## Data
Dataset: `GP3Data.csv` (daily order-level observations, Jan–Apr 2023)

Key columns:
- `Date`, `Region`
- `Unit Price`, `Quantity ordered`
- `Distance`, `Delivery Fees` (=$0.50/mile × distance)
- `Discount Applied` (intervention indicator)

Costs:
- Fixed cost: **$5,000/year**
- Variable costs: **$4/pizza** + **$0.50/mile** delivery cost 

## Preprocessing
- Standardized date formats and numeric types; verified value ranges
- Built indicators for **pre/post (from 1 Mar 2023)** and treatment regions (R3, R4)
- Created derived features such as effective price measures and log variables
- Retained outliers (small dataset); used robust analytical methods 

## Methodology
- **EDA:** quantity–price and quantity–fee relationships; pre/post comparisons by region
- **Linear demand model:** quantity as a function of unit price and delivery fee (strong fit, R² ≈ 0.605)
- **Difference-in-Differences (DiD):** causal impact of interventions
  - R3 food discount effect: **+7.81** (p < 0.001)
  - R4 delivery-fee discount effect: **+2.92** (p < 0.001)
- **Log model (elasticities):**
  - unit price elasticity ≈ **−0.95**
  - delivery-fee elasticity ≈ **−0.23**
- **Pricing simulations:**
  - Uniform pricing vs **third-degree price discrimination** vs two-part tariff
- **Multi-Armed Bandits (MAB):** UCB1, Epsilon-Greedy, Thompson Sampling to learn profitable price points over time 

## Key Findings
- Both interventions significantly increased demand in their target regions (DiD results).
- Regions farther from the store (R3, R4) are **more price elastic**, so small price/fee changes cause meaningful demand shifts.
- Delivery fees provide stronger identification than unit prices (unit price variation is limited).
- Profit comparison (after costs):
  - **Uniform pricing:** ~$78,452
  - **Third-degree discrimination:** ~$120,711 (**+53.9%** vs uniform)
  - Two-part tariff yields very high margins but is impractical for food delivery settings 

## Recommendations
- Implement **region-specific pricing (third-degree discrimination)** as the most feasible high-impact strategy.
- Suggested price levels (MAB-consistent):
  - R1: $15.36, R2: $15.21, **R3: $15.18**, **R4: $15.73**
- For Region 4, prioritize **delivery-fee reductions** (high responsiveness).
- Operationalize via **A/B testing + cohort tracking + real-time monitoring**; avoid discounting high-value customers unnecessarily and target low-frequency/low-spend customers. 

## Reproducibility
All analysis is implemented in Python (pandas/numpy/statsmodels/matplotlib/seaborn).  
Run the notebooks/scripts end-to-end with `GP3Data.csv` to reproduce EDA, demand estimation, DiD results, pricing simulations, and MAB experiments. 
