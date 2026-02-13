# Core Theory: The Mathematics of Dependence

Once you have defined your problem, the next step is understanding the "engine" of this methodology: **The Copula**. The power of this approach lies in its ability to separate the behavior of individual variables (Marginals) from their interaction (Dependence).

---

## 1. Sklar’s Theorem: The "Magic" of Separation

The foundation of all copula modeling is **Sklar’s Theorem**. it states that any multivariate joint distribution $F(x_1, \ldots, x_n)$ can be uniquely decomposed into its marginal properties and its dependence structure.

$$F(x_1, \ldots, x_n) = C(F_1(x_1), F_2(x_2), \ldots, F_n(x_n)) = C(u_1, u_2, \ldots, u_n)$$

* **$F_i(x_i) = u_i$**: The marginal Cumulative Distribution Function (CDF). This transforms any variable—regardless of its units or distribution—into a **Uniform [0, 1]** variable.
* **$C$**: The Copula. This is the joint distribution of those uniform variables. 

> **Insight:** This means you can model the "physics" of the dependence (the Copula) separately from the "statistics" of the individual variables (the Marginals).

---

## 2. Copula Properties

To be a valid Copula, the function $C(u_1, \ldots, u_n)$ must satisfy three core conditions:

1.  **Uniform Marginals**: If you look at one variable in isolation within the copula, it must be Uniform $[0, 1]$.
2.  **Boundary Conditions**: 
    * If any $u_i = 0$, the joint probability is $0$ (the "Grounded" property).
    * If all $u_i = 1$ except one, the copula equals the value of that remaining $u_i$.
3.  **2-Increasing (Monotonicity)**: For any "rectangle" in the probability space, the probability must be non-negative. This ensures the model is physically and mathematically possible.

---

## 3. From Probabilities to Likelihood: Copula Density

While the Copula ($C$) deals with cumulative probabilities, the **Copula Density** ($c$) is what we use for Bayesian inference and likelihood estimation.

$$c(u_1, \ldots, u_n) = \frac{\partial^n C(u_1, \ldots, u_n)}{\partial u_1 \cdots \partial u_n}$$

The density $c$ tells you how "concentrated" the dependence is at certain points. 
* If $c = 1$ everywhere, the variables are **independent**.
* If $c > 1$ in the corners, you have **tail dependence** (extremes happening together).

---

## 4. Reconstructing the Joint Density

This is the formula used in the **Likelihood function** of your Bayesian model. To get the full joint density ($f$) of your real-world variables, you multiply the copula density by all individual marginal densities:

$$f(x_1, \ldots, x_n) = c(u_1, \ldots, u_n) \times \prod_{i=1}^{n} f_{X_i}(x_i)$$



---

## 5. Empirical vs. Parametric: Which to Use?

In the workflow, you will encounter two types of copulas. Understanding the difference is vital for choosing the right one for your application.

### The Empirical Copula ($C_n$)
This is a non-parametric "snapshot" of your raw data. It is calculated directly from the ranks of your observations:

$$C_n(u_1, u_2) = \frac{1}{n} \sum_{i=1}^{n} \mathbf{1}(U_{1,i} \le u_1, U_{2,i} \le u_2)$$

* **Best for**: Visualizing the "true" shape of dependence without assumptions, identifying tail dependence (upper vs. lower), and selecting a candidate parametric family.

### The Parametric Copula ($C_\theta$)
This is a mathematical function (like Gumbel, Clayton, or Gaussian) defined by a parameter $\theta$.

* **Best for**: **Forecasting** (it provides a smooth density), **Conditional distributions** (it allows for calculus/derivatives), and **Extrapolation** (estimating risks beyond the observed data).

| Feature | Empirical Copula | Parametric Copula |
| :--- | :--- | :--- |
| **Data Requirements** | High (needs many points) | Moderate |
| **Flexibility** | Perfectly matches observed data | Limited to family shape |
| **Derivative/Density** | Non-existent (step function) | Smooth and analytical |
| **Goal** | Diagnosis & Validation | Prediction & Bayesian Inference |

---

## Next Steps
In the next section, we will look at **Step 2: Marginal Distributions**, where we learn how to transform our raw hydrologic data ($X$) into the Uniform space ($u$) required by these formulas.