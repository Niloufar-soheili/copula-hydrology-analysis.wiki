# Step 2: Marginal Distributions & The Transformation

Before we can model how variables $X$ and $Y$ interact, we must first understand how they behave individually. In the Copula world, this is known as "fitting the marginals."

---

## 1. The Goal: Probability Integral Transform (PIT)

To use a copula, our data must be in the "Uniform Space" ($0$ to $1$). We achieve this using the **Probability Integral Transform**. 

If $X$ is a random variable with a continuous CDF $F_X$, then the transformed variable $U = F_X(X)$ is uniformly distributed on $[0, 1]$.

$$u_i = F_X(x_i; \theta)$$

Essentially, we are converting our raw data (e.g., $m^3/s$ or $mm$) into **percentiles**.

---

## 2. Choosing the Right Marginal Model

You have two primary paths for modeling marginals. Your choice depends on whether you want a purely data-driven approach or a smooth, parametric model for forecasting.

### A. Parametric Marginals (Recommended for Bayesian Forecasting)
You fit a known statistical distribution to your data.
* **Common Hydrologic Distributions**: 
    * **Gamma / Pearson Type III**: Great for skewed streamflow or rainfall.
    * **Lognormal**: Standard for many hydrologic variables.
    * **GEV (Generalized Extreme Value)**: Essential if you are focusing on floods or droughts.
* **Estimation**: Use Maximum Likelihood Estimation (MLE) or L-Moments to find the parameters ($\alpha, \beta, \text{etc.}$).

### B. Empirical Marginals (Non-parametric)
You use the ranks of the data without assuming a distribution shape.
* **Formula**: $u_i = \frac{rank(x_i)}{n + 1}$
* **Pros**: Perfectly captures any weird "bumps" in your data; no distribution bias.
* **Cons**: Cannot extrapolate beyond the highest/lowest values in your record.

---

## 3. The Implementation Workflow

To ensure a high-quality marginal fit, follow these three sub-steps for each variable:

### Sub-step 1: Candidate Selection
Don't just pick one distribution. Select 3–4 candidates based on the physical nature of your data (e.g., if the data cannot be negative, don't use a Normal distribution).

### Sub-step 2: Goodness-of-Fit (GoF) Tests
Evaluate which distribution represents your data most accurately:
* **Visual Check**: Compare the empirical CDF vs. the parametric CDF. Use **P-P plots** or **Q-Q plots**.
* **Statistical Tests**: Use **Kolmogorov-Smirnov (K-S)** or **Anderson-Darling (A-D)** tests. 
* **Information Criteria**: Use **AIC** or **BIC** to penalize for over-fitting.



### Sub-step 3: Transformation to $U$-Space
Once the best marginal $F(x)$ is selected, transform your entire dataset into uniform vectors:
* $\mathbf{u} = F_X(\mathbf{x})$
* $\mathbf{v} = F_Y(\mathbf{y})$

---

## 4. Why This Matters for Bayesian Inference

In the **Bayesian Copula** approach, the parameters of these marginals can be treated as "nuisance parameters" or estimated simultaneously with the copula parameter. 

If you are following the **Madadgar & Moradkhani** approach:
1.  You fit the marginals first (Inference Functions for Margins - IFM).
2.  The resulting $u$ and $v$ values are fed into the Copula Likelihood.
3.  The final forecast $f(y|x)$ is "wrapped" back into the original scale using the **Inverse CDF** ($F_Y^{-1}$).

> **Warning:** If your marginals don't pass the GoF tests, the "Uniform" variables won't actually be uniform. This will create "ghost" dependencies in your copula that don't exist in reality.

---

## Next Steps
Now that your variables are transformed into the $U \in [0, 1]$ space, we can move to **Step 3: Copula Selection & Fitting**, where we choose the mathematical shape of the dependence.