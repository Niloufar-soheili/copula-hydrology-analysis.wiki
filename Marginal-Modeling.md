# Step 3: Copula Selection & Parameter Estimation

With your data now transformed into the Uniform space ($u, v$), you are ready to model the **dependence structure**. This step involves selecting a copula "family" and estimating the parameters that define the strength of the relationship.

---

## 1. Choosing a Copula Family

Different copula families represent different "shapes" of dependence. In hydrology, we rarely assume linear dependence. Instead, we look for **Tail Dependence**—the tendency for variables to "hang together" during extremes (like a severe drought or a massive flood).

### Common Copula Families in Hydrology

| Family | Dependence Shape | Best Use Case |
| :--- | :--- | :--- |
| **Gaussian (Normal)** | Symmetric, no tail dependence. | Variables that correlate in the "middle" but not at extremes. |
| **Student-t** | Symmetric, strong tail dependence. | Variables that often peak together (e.g., joint flood peaks). |
| **Clayton** | Strong **Lower** tail dependence. | Modeling droughts or low-flow events. |
| **Gumbel** | Strong **Upper** tail dependence. | Modeling compound floods or extreme rainfall. |
| **Frank** | Symmetric, weak tails. | Variables with strong dependence in the center of the distribution. |



---

## 2. Parameter Estimation ($\theta$)

The parameter $\theta$ (theta) controls the strength of the dependence. There are three common ways to estimate it:

### A. Inference Functions for Margins (IFM) 
1. Fit marginals first (as done in Step 2).
2. Estimate the copula parameter $\theta$ by maximizing the copula likelihood:
$$\hat{\theta} = \arg\max_\theta \sum_{i=1}^{n} \log c(u_i, v_i; \theta)$$

### B. Method of Moments (via Kendall’s $\tau$)
For many families, there is a direct mathematical link between the rank correlation (Kendall’s $\tau$) and the copula parameter $\theta$.
* *Example for Gumbel:* $\theta = 1 / (1 - \tau)$
* This is fast and robust, though sometimes less flexible than Likelihood methods.

### C. Bayesian Estimation (The "Full" Approach)
Instead of a single "best" $\theta$, you estimate the **Posterior Distribution** of $\theta$ using MCMC (Markov Chain Monte Carlo). 
* **Benefit**: This allows you to quantify the uncertainty in your dependence model, which is critical for risk management.

---

## 3. Goodness-of-Fit (GoF): Which Copula Wins?

Just like marginals, we must test if our chosen copula actually fits the data.

1.  **Akaike Information Criterion (AIC)**: Lower is better. It balances fit quality with model simplicity.
2.  **Cramér–von Mises Test ($S_n$)**: A statistical test that compares the Empirical Copula (your data) to the Parametric Copula (your model). A high p-value indicates a good fit.
3.  **Visual Check (K-Plot)**: Similar to a Q-Q plot, a K-Plot helps identify if the copula captures the correct level of association.

> **Key Rule**: Never pick a copula based on AIC alone. Always look at the **Scatter Plot** of your $(u, v)$ data. If your data shows a "cluster" in the bottom-left corner but your model doesn't, you need a different family (like Clayton).

---

## Next Steps
Now that we have a fitted model, it's time for the "Action Phase." We will move to **Step 4: Bayesian Inference and Forecasting**, where we generate the actual probability statements for your target variable.