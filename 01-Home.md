
# Defining the Problem: What Are You Trying to Model?

The purpose of this framework is to build a step‑by‑step methodology for forecasting a future hydrologic variable using **copula‑based dependence modeling** within a **Bayesian inference structure**.  
A clear problem definition is the foundation of the entire workflow—every technical choice (data preparation, marginals, copula family, and conditional structure) depends on the logic established here.

---
## 1. Clarify the Forecasting Question

Begin with a single, precise sentence to ground your research:

> **“I want to forecast $Y$ using information from $X$ (and possibly $Z$) at time scale $T$, in order to obtain probability statement $S$.”**

This sentence forces you to articulate the target, the predictors, the temporal resolution, and the required output.

---

### Examples from Hydrologic Applications

* **Seasonal Streamflow Forecasting**
    * **$Y$ (Target):** Spring seasonal flow (or Spring SSI)
    * **$X$ (Predictor):** Winter flow (or Fall + Winter flows)
    * **Goal:** Obtain the predictive distribution of spring flow or drought category.

* **Compound Flooding**
    * **$Y$ (Target):** Coastal water level or inundation indicator.
    * **$X$ (Predictor):** Storm surge, rainfall, and/or river discharge.
    * **Goal:** Estimate joint/conditional probabilities of “high surge + heavy rain” events.

* **Hydrologic Drought Monitoring**
    * **$Y$ (Target):** Future drought index (SSI, SPI).
    * **$X$ (Predictor):** Past flows, precipitation, or climate indices (ENSO, PDO).
    * **Goal:** Calculate the probability of entering a specific drought category next season.

* **Probabilistic Stage Estimation (Inverse Rating Curve)**
    * **$Y$ (Target):** Stage ($H$).
    * **$X$ (Predictor):** Discharge ($Q$).
    * **Goal:** Generate a full predictive distribution $$f_{H \mid Q}(h \mid q^*)$$ to understand the water level uncertainty for a given flow rate.


---

## 2. Choose Variables ($X, Y, \dots$) with Purpose

Identify the **target** variable and the **predictors**. Choose variables with a physical, hydrologic, or climatological rationale for dependence.

### Common Research Pairings
* **Streamflow Forecasting**: Seasonal or monthly flows predicted from antecedent flows, snowpack, or climate indices.
* **Stage–Discharge (Rating Curves)**: Predicting Discharge ($Q$) from Stage ($H$).
* **Rainfall–Temperature / Rainfall–ET**: Studying joint wet/dry behavior or snowmelt regimes.
* **Surge–Rainfall**: Joint behavior of atmospheric and oceanic drivers during coastal storms.

### Practical Checks for Variable Selection
1.  **Physical Mechanism**: Is there a known process linking $X$ and $Y$?
2.  **Decision Relevance**: Does the dependence matter for stakeholders (e.g., joint extremes)?
3.  **Data Quality**: Are records long ($n > 30$), consistent, and station-reliable?

---

## 3. The Time Scale: Ensuring "Independent Samples"

Copulas do **not** require the underlying hydrologic process to be independent in time. However, they **do** require that the *samples fed into the model* behave like approximately **independent and identically distributed (i.i.d.)** draws from a stationary joint distribution.

> **Each row of your dataset should represent one multivariate observation that is “independent enough” from the next.**

### Addressing Serial Dependence (Autocorrelation)
If your data has high autocorrelation (e.g., daily streamflow), use these strategies:
* **Aggregation**: Move from daily $\rightarrow$ monthly or seasonal totals to reduce memory.
* **Blocking**: Use Annual Maxima or Peak-Over-Threshold (POT) events.
* **Subsampling**: Selecting every $k$-th observation to break the temporal link.



---
## 4. Define the Modeling Objective Precisely

The mathematical structure of your copula depends on whether you are analyzing joint risk or making a prediction.

| Objective | Mathematical Form | Primary Use Case |
| :--- | :--- | :--- |
| **Joint Probability** | $$P(X \le x, Y \le y)$$ | Compound risk and multivariate thresholds. |
| **Conditional Distribution** | $$f_{Y \mid X}(y \mid x^*)$$ | Seasonal forecasting and climate-conditioned predictions. |
| **Return Period** | $$T = \frac{1}{P(X > x, Y > y)}$$ | Infrastructure design for compound extremes. |
| **Probabilistic Rating Curve** | $$f_{Q \mid H}(q \mid h^*)$$ | Replacing deterministic curves with a full uncertainty PDF for Discharge. |

---

## 5. The Workflow

### **Step 0 — Define the Problem Clearly**
Record your variables ($X, Y$), time scale ($T$), and modeling objective (e.g., Conditional Distribution). This is your "contract" with the model to prevent scope creep.

### **Step 1 — Explore Dependence and Time Structure**
Before fitting any copula:
* **Plot Time Series**: Look for trends, seasonality, or regime shifts that might violate stationarity.
* **Scatterplots**: Plot overall and seasonal subsets.
* **Visualize the "Tail"**: Use **Rank-Scatter Plots** (Uniform Marginals) to check if dependence is stronger during extremes (tail dependence).
* **Quantify Association**: Compute Kendall’s $\tau$ or Spearman’s $\rho$. Avoid Pearson’s $r$ as it only captures linear correlation.
* **Verify IID Status**: Check the Autocorrelation Function (ACF) to ensure your samples are "independent enough".