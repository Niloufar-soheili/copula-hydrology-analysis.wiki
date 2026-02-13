# Copula Fundamentals

## 1. Sklar’s Theorem (Multivariate)


\[
F(x_1, \ldots, x_n) = C(u_1, \ldots, u_n)
\]



## 2. Copula Properties
- Uniform marginals
- 2-increasing
- Boundary conditions

## 3. Copula Density


\[
c(u_1, \ldots, u_n) = \frac{\partial^n C}{\partial u_1 \cdots \partial u_n}
\]



## 4. Joint Density via Copula


\[
f(x_1, \ldots, x_n)
= c(u_1, \ldots, u_n) \prod f_{X_i}(x_i)
\]



## 5. Empirical Copula


\[
C_n(u_1, u_2) = \frac{1}{n} \sum 1(U_{1,i} \le u_1, U_{2,i} \le u_2)
\]



Use empirical copulas for:
- Visualization
- Tail behavior
- Model selection

Use parametric copulas for:
- Conditional distributions
- Forecasting
- Extrapolation
