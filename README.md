# Empirical Mechanism Design for Ticket Allocation & Resale Deterrence

**Course:** Market Design | **Instructor:** Dr. Fatemi

**Authors:**
* [Ava Sedighi](https://github.com/Ava-Sedighi)
* [Amirhossein Shahrabi]()

## Overview
This repository contains the empirical data pipeline and mechanism design simulations evaluating primary market ticket allocation strategies under below-market price caps ($P_0$). By analyzing the structural excess demand created by primary lotteries, this project quantifies allocative deadweight loss (DWL) and models the operational limits of Stackelberg deterrence in secondary resale markets.

## Data Engineering Pipeline
The data preparation phase features a complete Python (`pandas`) reconstruction of the original Stata cleaning and matching pipeline used in Budish & Bhave (2023). 
* **Data Processing:** Cleaned and standardized 464 unique concert events, linking 8,505 Ticketmaster primary auction records with matched eBay secondary transactions.
* **Robustness & Filtering:** Handled raw data anomalies, including unit-scale corrections (cents-to-dollars conversions), the removal of single-ticket/Dutch-auction listings, and venue/section standardization.

## Simulation Methodology
The analytical core of the project is divided into four empirical simulation phases:

1. **Empirical Valuation Fitting:** Rather than relying on synthetic estimates, the fan valuation distribution $F(v)$ was fitted using a lognormal distribution ($\mu=0.582$, $\sigma=0.480$) based on 75,092 real bids from both auction winners and losers.
2. **Welfare & Deadweight Loss (DWL):** Simulated counterfactual uniform lotteries against the actual entrant pool per auction, establishing an average allocative DWL of 11.7% relative to a Walrasian benchmark.
3. **Stackelberg Deterrence Game:** Modeled the interaction between event organizers (setting physical gate-checking probabilities, $p_{check}$) and scalpers (evaluating expected arbitrage margins) to determine the minimum required penalty multipliers ($\Phi/P_0$). 
4. **Secondary Reallocation Analysis:** Evaluated the allocative efficiency and bot-acquisition probabilities of alternative secondary market mechanisms, including Priority Serial Dictatorships and Hybrid Reserve lotteries.

## Key Findings
The integration of welfare simulations and deterrence modeling revealed a unified market friction: **Allocative inefficiency and gate enforcement infeasibility are highly correlated**. 
* Events with the highest DWL under lotteries are precisely those where scalping deterrence requires penalty caps ($> 4.5 \times P_0$) that exceed operational and legal feasibility. 
* The findings demonstrate that post-sale policing is insufficient for highly oversubscribed events; structural reform in the primary allocation mechanism is required to eliminate secondary market arbitrage.

## Repository Structure
* `/data/` - Contains the standardized output datasets (`tm_final.csv`, `ebay_tm_join.csv`, etc.).
* `bob_the_broker_merge_pipeline.ipynb` - The Python/Pandas codebase for cleaning and merging the raw microdata.
* `bob_the_broker_Simulation.ipynb` - The statistical fitting, Stackelberg modeling, and DWL computation notebooks.
