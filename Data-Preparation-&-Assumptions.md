# Data Preparation & Assumptions

Copula modeling requires data that satisfy several structural assumptions.

## 1. Aggregation
Choose the time scale that reduces serial dependence:
- Seasonal totals (common in forecasting)
- Monthly averages
- Event-based maxima
- Individual gauging measurements (rating curves)

## 2. Continuity
Copulas assume continuous marginals.
- Streamflow, stage, discharge → continuous
- Precipitation → mixed (handle zeros separately)

## 3. Stationarity
The joint distribution should not drift over time.
Check:
- Trends
- Regime shifts
- Channel changes (rating curves)

If nonstationary:
- Restrict to stable periods
- Fit separate models per regime
- Include time as a covariate

## 4. Independence Across Observations
Each multivariate observation should be approximately independent.
- Seasonal flows → each year is one sample
- Rating curves → each gauging event is one sample

## 5. Exploratory Dependence
Before fitting a copula:
- Scatterplots
- Kendall’s τ, Spearman’s ρ
- Autocorrelation (ACF)

This ensures the data are suitable for copula modeling.
