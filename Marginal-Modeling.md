# Marginal Modeling

Copula modeling begins by transforming each variable to a uniform scale.

## 1. Sklar’s Theorem


\[
F(x_1, x_2) = C(F_1(x_1), F_2(x_2))
\]



## 2. Parametric Marginals
Fit distributions such as:
- Gamma
- Lognormal
- GEV
- Weibull

Select using:
- AIC
- K–S test
- QQ plots

Transform:


\[
u = F_X(x), \quad v = F_Y(y)
\]



Advantages:
- Smooth CDFs
- Extrapolation
- Closed-form densities (needed for conditional modeling)

## 3. Empirical Marginals
Use pseudo-observations:


\[
U_i = \frac{R_i}{n+1}
\]



Advantages:
- Nonparametric
- Great for diagnostics

Use empirical marginals for exploration; parametric marginals for forecasting.
