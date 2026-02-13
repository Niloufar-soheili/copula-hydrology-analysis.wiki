# Step 4: Bayesian Inference & Rating Curve Application

This is the final **Action Phase** of the framework. We move from a theoretical copula model to a **predictive tool**. In this step, we focus on a practical hydrologic application—the **Rating Curve**—and use the copula formulation to obtain a **probabilistic discharge estimate** given a stage observation.

---

## 1. The Bayesian View of the Copula Model

Up to now, we have treated the model parameters as fixed. In a **Bayesian framework**, these parameters are treated as **random variables** with a posterior distribution.

Instead of a single "best-fit" rating curve, we obtain a **Posterior Predictive Distribution** for discharge ($q$) given an observed stage ($h^*$):

$$p(q \mid h^*, \text{data})$$

This approach offers two key advantages:
* **Explicit Uncertainty**: It accounts for limited historical data and model uncertainty.
* **Risk-Aware Decisions**: It allows us to calculate the probability of exceeding flood thresholds rather than just providing an average value.

---

## 2. Core Predictive Engine

We consider a bivariate copula model for stage ($H$) and discharge ($Q$). The relationship is defined by:
* **Marginals**: $F_{H}(h)$ and $F_{Q}(q)$.
* **Copula Density**: $c(u, v)$, where $u = F_{H}(h)$ and $v = F_{Q}(q)$.

The **conditional density of discharge given stage** is the engine of our predictive model:

$$f(q \mid h^{\ast}) = c(u^{\ast}, v) \cdot f_{Q}(q)$$


Where:
* $u^* = F_{H}(h^*)$ is the observed stage transformed to the uniform (percentile) scale.
* $v = F_{Q}(q)$ is the discharge transformed to the uniform scale.
* $f_{Q}(q)$ is the marginal density of the discharge.



---
## 3. Practical Simulation Recipe

To generate the forecast, we propagate posterior parameter samples $(k)$ through the following workflow:

### Sub-step 1: Stage Transformation
Transform the observed stage $h^{\ast}$ into the uniform space $u^{\ast}$ using the stage marginal CDF:

$$u^{\ast} = F_{H}(h^{\ast})$$

### Sub-step 2: Generate Conditional Samples
Use the copula model to generate a value $v^{(k)}$ from the conditional distribution of $V$ given $U = u^{\ast}$. This represents the likely "percentile" of discharge for that specific stage:

$$v^{(k)} \sim p(v \mid u^{\ast})$$

### Sub-step 3: Back-transform to Discharge
Convert the uniform value $v^{(k)}$ back into physical units ($m^{3}/s$) using the inverse marginal distribution of discharge:

$$q^{(k)} = F_{Q}^{-1}(v^{(k)})$$

---
## 4. Decision-Ready Metrics

The collection of all generated samples $\{q^{(k)}\}$ forms the **Full Predictive PDF**.

| Metric | Calculation | Interpretation |
| :--- | :--- | :--- |
| **Median Discharge** | 50th percentile of $\{q^{(k)}\}$ | The "best guess" discharge value. |
| **Uncertainty Band** | 5th–95th percentiles | The range of plausible discharge values. |
| **Flood Probability** | Fraction where $q^{(k)} > q_{flood}$ | Probability that the stage implies a flood. |
---