# Defining the Problem: What Are You Trying to Model?

The purpose of this framework is to build a **rigorous, step‑by‑step methodology** for forecasting a future hydrologic variable using **copula‑based dependence modeling** within a **Bayesian inference structure**.  
A clear problem definition is the foundation of the entire workflow — every later choice (data preparation, marginals, copula family, conditional structure) depends on how you define the problem here.

---

## 1. Clarify the forecasting question

Begin with a single, precise sentence:

> **“I want to forecast \(Y\) using information from \(X\) (and possibly \(Z\)) at time scale \(T\), in order to obtain probability statement \(S\).”**

This sentence forces you to articulate:
- what you want to predict,
- what information you will condition on,
- the time scale of interest,
- and the type of probability output you need.

### Examples from real hydrologic applications

- **Seasonal streamflow forecasting**  
  - \(Y\): spring seasonal flow (or spring SSI)  
  - \(X\): winter flow, or (fall, winter) flows  
  - Goal: predictive distribution of spring flow or drought category.

- **Compound flooding**  
  - \(Y\): coastal water level or inundation indicator  
  - \(X\): storm surge, rainfall, river discharge  
  - Goal: joint/conditional probabilities of “high surge + heavy rain” events.

- **Hydrologic drought monitoring**  
  - \(Y\): future drought index (SSI, SPI)  
  - \(X\): past flows, precipitation, climate indices (ENSO, PDO)  
  - Goal: probability of entering a drought category next season.

- **Probabilistic rating curve**  
  - \(Y\): discharge \(Q\)  
  - \(X\): stage \(H\)  
  - Goal: full predictive distribution \(f_{Q|H}(q \mid h^\ast)\).

Keep this one‑sentence definition visible — it will guide every technical decision.

---

## 2. Choose the variables (X, Y, …) with purpose

Once the forecasting question is clear, identify the **target** variable and the **predictors**.  
Choose variables with a physical, hydrologic, or climatological rationale for dependence.

### Common, research‑tested pairings

- **Streamflow forecasting**  
  Seasonal or monthly flows predicted from antecedent flows, snowpack, precipitation, or climate indices.

- **Stage–discharge (rating curves)**  
  Discharge \(Q\) predicted from stage \(H\); sometimes extended with sediment, temperature, or rising/falling limb indicators.

- **Rainfall–temperature / rainfall–ET**  
  Used to study joint wet/dry and warm/cold behavior, snowmelt regimes, or evapotranspiration.

- **Surge–rainfall (compound flooding)**  
  Joint behavior of storm surge and rainfall during coastal storms.

- **Climate indices and local hydrology**  
  ENSO, PDO, NAO as predictors for seasonal streamflow or drought indices.

### Practical checks when selecting variables

- Is there a **physical mechanism** linking them?  
- Does the **dependence matter** for decisions (e.g., joint extremes)?  
- Are the records **long, consistent, and reliable**?

---

## 3. Choose the time scale — and understand “independent samples”

Copulas do **not** require the underlying hydrologic process to be independent in time.  
They **do** require that the *sample you feed into the copula* behaves like approximately independent draws from a stationary joint distribution.

In practice:

> **Each row of your dataset should represent one multivariate observation that is “independent enough” from the next.**

### Common time scales and why they work

- **Seasonal totals (3‑month flows)**  
  Reduces serial dependence; widely used in seasonal drought forecasting.

- **Monthly values**  
  Good balance between sample size and reduced autocorrelation.

- **Daily values**  
  High information content but often strong autocorrelation; requires thinning, blocking, or event‑based extraction.

- **Event‑based peaks (floods, surges)**  
  One observation per event; standard for extremes and compound flooding.

- **Gauging events (rating curves)**  
  Each \(H, Q\) pair is one observation; avoid dense clusters from a single hydrograph unless modeled explicitly.

### How to diagnose and address serial dependence

1. Plot time series of each variable.  
2. Compute the autocorrelation function (ACF).  
3. If strong serial dependence exists:
   - **Aggregate** (daily → monthly/seasonal),  
   - **Block** (annual maxima/minima),  
   - **Subsample** (every \(k\)-th observation),  
   - or **model nonstationarity** explicitly.

The goal is not perfect independence — just a defensible approximation.

---

## 4. Define the modeling objective precisely

Your objective determines the copula structure and how you will use it.

### Joint probability



\[
P(X \le x,\; Y \le y)
\]



Used for compound risk, joint exceedance, and multivariate thresholds.

### Conditional distribution (forecasting)



\[
f_{Y\mid X}(y \mid x^\ast)
\]



Used for seasonal forecasting, probabilistic rating curves, and climate‑conditioned predictions.

### Return period of compound events



\[
T = \frac{1}{P(X > x,\; Y > y)}
\]



Used for flood risk, infrastructure design, and compound extremes.

### Probabilistic rating curve



\[
f_{Q\mid H}(q \mid h^\ast)
\]



Replaces a deterministic rating curve with a full uncertainty distribution.

---

## 5. Step‑wise structure from the beginning (no repetition later)

### **Step 0 — Define the problem clearly**
Record:
- variables (X, Y, …),
- time scale,
- modeling objective (joint, conditional, return period, rating curve).

This is your contract with the model.

### **Step 1 — Explore dependence and time structure**
Before fitting any copula:
- Plot time series (trends, seasonality, regime shifts).  
- Plot scatterplots (overall and seasonal subsets).  
- Compute dependence measures (Pearson, Spearman, Kendall).  
- Check serial dependence (ACF).  
- Decide whether aggregation or subsampling is needed.

This ensures the data you feed into the copula are appropriate for the assumptions.

---

## What you should have by the end of this page

- A precise one‑sentence forecasting question.  
- A justified choice of variables and time scale.  
- A clear probability objective (joint, conditional, return period, rating curve).  
- Evidence that your sample is approximately i.i.d. and stationary.  
- A first understanding of the dependence structure.

Only after this foundation is set should you move on to marginal modeling and copula construction.

