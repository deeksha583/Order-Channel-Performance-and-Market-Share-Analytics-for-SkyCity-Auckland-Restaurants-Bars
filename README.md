# Order-Channel-Performance-and-Market-Share-Analytics-for-SkyCity-Auckland-Restaurants-Bars
End-to-end analytics pipeline &amp; interactive Streamlit dashboard evaluating 2M+ monthly orders across 1,696 Auckland restaurants. Analyzes market share, net profit margins, and aggregator dependency risk across In-Store, Uber Eats, DoorDash &amp; Self-Delivery channels using Python, Pandas &amp; Plotly.
# Project Name

## Multi-Channel Order Performance Report

# Multi-Channel Order Performance, Margin Erosion, and Geographic Market Share in Auckland's Hospitality Ecosystem

**Prepared for:** SkyCity Auckland Restaurants & Bars | Unified Mentor Analytics Initiative  
**Date:** November 2026

## Abstract

# Multi-Channel Order Performance, Margin Erosion, and Geographic Market Share in Auckland's Hospitality Ecosystem

**Prepared for:** SkyCity Auckland Restaurants & Bars | Unified Mentor Analytics Initiative  
**Date:** November 2026

## Abstract

This report summarizes 1,696 venue-level records across CBD, North Shore, South Auckland, and West Auckland. The records contain monthly order totals, channel revenue, and modeled net profit; they do not contain transaction dates or a time series. The four channels account for 2,019,134 monthly orders, $77.74 million in revenue, and $7.87 million in modeled net profit.

Uber Eats and DoorDash together account for 61.24% of orders and 61.24% of revenue, but 5.21% of modeled net profit. In-Store and Self-Delivery account for 94.79% of modeled net profit. Their modeled net margins are 26.80% and 22.89%, respectively, compared with less than 1% for each aggregator channel. These are outputs of the supplied profitability formulas, not causal estimates of commission effects.

Channel mix is notably similar across the four subregions. Aggregator order share ranges from 60.8% to 61.5%, and mean venue-level ADI ranges from 62.3% to 62.4%. Cuisine and segment results show more variation: Kebabs/Mediterranean, Japanese, and Thai have the highest aggregator order shares, while Ghost Kitchens have the highest segment-level share. At the 70% ADI threshold, 603 venues (35.55%) are flagged. Their mean modeled net margin is higher than that of the other venues, so the data does not support a claim that high-ADI venues are less profitable.

## 1. Introduction and Scope

The dataset represents four fulfillment channels: **In-Store**, **Uber Eats**, **DoorDash**, and **Self-Delivery**. This analysis describes the supplied venue-level aggregates and provides an operational baseline for channel mix and modeled profitability.

The data can show channel composition and formula-based profit differences. It cannot establish that aggregator orders cannibalize walk-in orders, explain why a venue uses a channel, or measure changes over time. The report therefore avoids causal and temporal conclusions.

### Research objectives

1. Quantify orders, revenue, and modeled net profit by channel.
2. Compare channel mix across the dataset's four subregions.
3. Compare channel mix across the observed cuisine and business-segment categories.
4. Identify venues meeting the specified aggregator-dependence threshold and describe their modeled margins.

## 2. Data and Methodology

### 2.1 Dataset and validation

The analysis uses `data/processed/restaurants_kpi.csv`, containing 1,696 unique restaurant IDs. The source fields have no missing values for the required audit columns. Channel order counts sum exactly to `MonthlyOrders` for all 1,696 venues. Revenue and net-profit formula audits found no discrepancies greater than $1.

**Source share fields failed normalization.** The four supplied share columns sum to between 1.03 and 1.55 across venues; none sum to 1.00 within a 0.005 tolerance (0.5 percentage points). The earlier audit's 0.5 threshold was 0.5 on a 0–1 scale, equivalent to 50 percentage points, not 0.5 percentage points. Accordingly, all channel-share results in this report are recomputed from reconciled order counts; the supplied share columns are not used.

The observed subregions are **CBD**, **North Shore**, **South Auckland**, and **West Auckland**. The observed segments are **Cafe**, **Full-service**, **Ghost Kitchen**, and **QSR**. “Central Auckland,” “Casual Dining,” and other categories not present in the data are not inferred.

### 2.2 Metrics

- **Channel order share:** channel orders divided by all orders in the relevant group.
- **Aggregator Dependence Index (ADI):** `(Uber Eats orders + DoorDash orders) / MonthlyOrders`.
- **In-Store Reliance Ratio (IRR):** `In-Store orders / MonthlyOrders`.
- **Diversification score:** `1 - sum(channel share²)` across the four channels. The theoretical maximum for four equally represented channels is 0.75.
- **Modeled net margin:** sum of channel net profits divided by sum of channel revenue.
- **High-risk flag:** venue ADI greater than or equal to 0.70. This is the chosen operational threshold, not a threshold statistically estimated from the data.

Profit formulas follow the supplied model: In-Store profit deducts COGS and OPEX; aggregator profit also deducts commission; Self-Delivery profit deducts delivery cost. Commission rates in the dataset range from 27% to 33%.

## 3. Findings

### 3.1 Overall channel performance

| Channel | Orders | Order share | Revenue (NZD) | Revenue share | Modeled net profit (NZD) | Profit share | Modeled net margin |
|---|---:|---:|---:|---:|---:|---:|---:|
| In-Store | 371,391 | 18.39% | $14,284,378.07 | 18.37% | $3,828,417.36 | 48.67% | 26.80% |
| Uber Eats | 800,353 | 39.64% | $30,816,371.49 | 39.64% | $258,488.08 | 3.29% | 0.84% |
| DoorDash | 436,135 | 21.60% | $16,789,380.95 | 21.60% | $151,122.25 | 1.92% | 0.90% |
| Self-Delivery | 411,255 | 20.37% | $15,849,176.29 | 20.39% | $3,628,278.44 | 46.12% | 22.89% |
| **Total** | **2,019,134** | **100.00%** | **$77,739,306.80** | **100.00%** | **$7,866,306.13** | **100.00%** | **10.12%** |

Uber Eats and DoorDash together represent 61.24% of orders and 61.24% of revenue, but 5.21% of modeled net profit. In-Store has the highest modeled channel margin, followed by Self-Delivery. The margin gap is consistent with the commission deduction in the supplied formulas; this comparison does not, by itself, prove that commissions cause the full difference.

**Self-Delivery break-even comparison.** The recorded per-order delivery cost ranges from $0.89 to $5.31 (mean $3.12). At each venue's AOV and commission rate, estimated commission on an order equals `AOV × CommissionRate`; this exceeds recorded delivery cost for all 1,696 venues. The mean AOV is $38.52 and the mean estimated commission at AOV is $11.56. The implied break-even order value (`DeliveryCostPerOrder / CommissionRate`) averages $10.42 (range $2.70–$19.67). This is a simplified modeled comparison: it assumes the recorded per-order delivery cost is marginal and excludes capacity, service-level, and customer-acquisition effects not represented in the data.

### 3.2 Subregion channel mix

| Subregion | Venues | Orders | In-Store | Uber Eats | DoorDash | Self-Delivery | Mean ADI | Mean IRR | Mean delivery radius |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| CBD | 410 | 473,976 | 18.3% | 39.6% | 21.8% | 20.2% | 62.4% | 17.6% | 10.6 km |
| North Shore | 383 | 463,406 | 18.7% | 39.7% | 21.4% | 20.1% | 62.3% | 17.8% | 10.6 km |
| South Auckland | 441 | 529,249 | 18.0% | 39.7% | 21.5% | 20.8% | 62.4% | 17.2% | 10.3 km |
| West Auckland | 462 | 552,503 | 18.5% | 39.6% | 21.6% | 20.3% | 62.3% | 17.5% | 10.7 km |

Uber Eats is the largest channel in every subregion. The channel shares, mean ADI, and average delivery radii are similar across these groups. These data do not support the draft's proposed urban-versus-suburban explanation: CBD does not have the shortest mean delivery radius, and suburban areas do not show materially higher mean ADI.

Detailed output: [subregion_channel_mix.csv](data/eda_outputs/subregion_channel_mix.csv).

### 3.3 Cuisine and business-segment patterns

Cuisine channel share is calculated from each cuisine's aggregate order counts. “Aggregator share” is Uber Eats plus DoorDash.

| Cuisine | Venues | Orders | In-Store | Uber Eats | DoorDash | Self-Delivery | Aggregator share | Modeled net margin |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Burgers | 375 | 484,875 | 23.4% | 34.5% | 19.2% | 23.0% | 53.6% | 12.40% |
| Chicken Dishes | 148 | 182,973 | 23.6% | 45.9% | 19.1% | 11.5% | 65.0% | 7.86% |
| Chinese | 218 | 261,406 | 17.5% | 41.2% | 20.6% | 20.6% | 61.8% | 10.11% |
| Indian | 329 | 354,051 | 12.5% | 43.7% | 26.2% | 17.5% | 70.0% | 8.31% |
| Japanese | 120 | 134,875 | 12.8% | 48.0% | 26.2% | 13.1% | 74.2% | 8.49% |
| Kebabs/Mediterranean | 167 | 181,890 | 12.7% | 48.0% | 26.2% | 13.1% | 74.2% | 5.31% |
| Pizza | 219 | 286,445 | 23.8% | 26.7% | 15.2% | 34.3% | 41.9% | 14.49% |
| Thai | 120 | 132,619 | 12.4% | 43.8% | 26.3% | 17.5% | 70.1% | 8.45% |

Kebabs/Mediterranean and Japanese have the highest aggregator order shares, followed by Thai and Indian. Burgers are less aggregator-heavy than those categories, and Pizza has the highest Self-Delivery share (34.3%) and the lowest aggregator share (41.9%). This contradicts the draft's blanket characterization of Burgers and Pizza as the most aggregator-heavy categories.

| Segment | Venues | Orders | In-Store | Uber Eats | DoorDash | Self-Delivery | Aggregator share | Mean ADI | Modeled net margin |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Cafe | 504 | 601,725 | 18.7% | 39.5% | 21.6% | 20.2% | 61.1% | 62.0% | 16.22% |
| Full-service | 452 | 593,042 | 25.7% | 36.1% | 19.6% | 18.6% | 55.7% | 56.4% | -5.76% |
| Ghost Kitchen | 197 | 208,769 | 6.2% | 45.2% | 24.8% | 23.7% | 70.1% | 70.5% | 22.20% |
| QSR | 543 | 615,598 | 15.1% | 41.2% | 22.5% | 21.2% | 63.7% | 64.7% | 15.14% |

Ghost Kitchens have the highest aggregator share and lowest In-Store share. Full-service venues have the highest In-Store share, while the aggregated Full-service modeled net margin is negative. The dataset does not support the draft's claim that Cafes are the most In-Store reliant segment. The negative Full-service result should be investigated at venue and cost-component level before being treated as an operational conclusion.

Detailed outputs: [cuisine_channel_mix.csv](data/eda_outputs/cuisine_channel_mix.csv) and [segment_channel_mix.csv](data/eda_outputs/segment_channel_mix.csv).

### 3.4 Aggregator-dependence risk

At the specified threshold of ADI ≥ 70%, **603 of 1,696 venues (35.55%)** are flagged. Their mean ADI is 73.96%; the other venues' mean ADI is 55.93%.

| Cohort | Venues | Mean modeled net margin | Median modeled net margin |
|---|---:|---:|---:|
| ADI ≥ 70% | 603 | 13.11% | 13.26% |
| ADI < 70% | 1,093 | 8.97% | 13.75% |

The high-ADI cohort has a higher mean margin but a slightly lower median margin. Therefore, the draft's claim that high-risk venues exhibit significantly lower margins is unsupported; no statistical significance test or causal analysis was performed. The risk flag describes channel concentration, not financial distress.

Examples with the highest ADI:

| Restaurant ID | Restaurant | Subregion | Cuisine | Segment | ADI |
|---:|---|---|---|---|---:|
| 26614 | Spice Bistro | South Auckland | Kebabs/Mediterranean | Ghost Kitchen | 82.67% |
| 26560 | Lucky Chicken Dishes Diner | South Auckland | Chicken Dishes | Ghost Kitchen | 82.64% |
| 25262 | Golden Corner | West Auckland | Japanese | Ghost Kitchen | 82.59% |
| 26539 | Urban Chicken Dishes Diner | North Shore | Chicken Dishes | Ghost Kitchen | 82.57% |
| 26073 | Souvlaki Corner | North Shore | Kebabs/Mediterranean | Ghost Kitchen | 82.54% |
| 26512 | Lucky Chicken Dishes Bistro | North Shore | Chicken Dishes | Ghost Kitchen | 81.82% |
| 25824 | Golden Corner | North Shore | Japanese | Ghost Kitchen | 81.75% |
| 25195 | Classic Chicken Dishes Tavern | West Auckland | Chicken Dishes | Ghost Kitchen | 81.74% |
| 26206 | Sakura House | South Auckland | Japanese | Ghost Kitchen | 81.10% |
| 25088 | Ottoman Cafe | West Auckland | Kebabs/Mediterranean | Ghost Kitchen | 81.06% |

Full list of all 603 flagged venues: [high_risk_restaurants.csv](data/eda_outputs/high_risk_restaurants.csv).

## 4. Recommendations

1. **Use ADI as a concentration alert, not a profitability proxy.** Review the 603 venues above the 70% threshold, but assess margin and demand individually; the flagged group does not have a lower mean modeled margin in this dataset.
2. **Pilot direct-order conversion with measurement.** Test loyalty or direct-order prompts among high-ADI venues and track repeat orders, channel mix, customer retention, and net contribution. The current cross-sectional data cannot show that aggregator orders are cannibalizing In-Store demand.
3. **Evaluate Self-Delivery using venue-level marginal costs.** The supplied cost and commission fields favor Self-Delivery at the recorded AOV for every venue under the stated break-even assumption. Validate actual driver, dispatch, service, and capacity costs before scaling. The dataset does not substantiate a universal 6–8 km delivery-radius cap.
4. **Tailor tests by observed category mix.** Consider dependency-reduction experiments for Kebabs/Mediterranean, Japanese, Thai, and Indian venues. For Pizza, evaluate its relatively high Self-Delivery share before assuming aggregators are the dominant opportunity.
5. **Investigate Full-service modeled losses and share-field quality.** The aggregate Full-service modeled net margin is -5.76%, and the supplied share columns are inconsistent with normalized order shares. Reconcile underlying cost allocations and source share definitions before operational or investment decisions.
6. **Create a time-series baseline.** Retain monthly venue-level observations, actual commissions, realized delivery costs, and customer/channel migration measures. This is necessary to test changes over time, estimate channel economics, and evaluate whether interventions work.

## 5. Limitations

- The data contains one aggregated record per venue and no observation date or historical series; it cannot measure growth, seasonality, or channel migration.
- Channel shares were recalculated from order counts because the supplied share fields do not normalize.
- Profit is computed from the supplied accounting formulas; it is not independently audited cash profit.
- The risk threshold is a stated rule, not a statistically selected breakpoint.
- Subregion, cuisine, and segment comparisons are descriptive and unadjusted for venue size, costs, or other confounders.
- The per-order Self-Delivery comparison assumes recorded delivery cost is variable and comparable with the commission applied to an order at AOV; unrecorded service and capacity costs may change the result.
For the source file, see [multi_channel_order_performance_report.md](multi_channel_order_performance_report.md).
