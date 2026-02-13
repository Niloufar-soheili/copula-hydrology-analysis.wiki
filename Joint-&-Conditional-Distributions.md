# Joint & Conditional Distributions (Bayesian Core)

## 1. Joint Density


\[
f(x_1, \ldots, x_n)
= c(u_1, \ldots, u_n) \prod f_{X_i}(x_i)
\]



## 2. Conditional Density (General)


\[
f(x_n \mid x_{n-1}, \ldots, x_1)
= \frac{c(u_n, \ldots, u_1) f_{X_n}(x_n)}
       {c(u_{n-1}, \ldots, u_1)}
\]



## 3. First-Order Case


\[
f(x_{t_2} \mid x_{t_1})
= c(u_{t_2}, u_{t_1}) f_{X_{t_2}}(x_{t_2})
\]



## 4. Second-Order Case


\[
f(x_{t_3} \mid x_{t_2}, x_{t_1})
= \frac{c(u_{t_3}, u_{t_2}, u_{t_1}) f_{X_{t_3}}(x_{t_3})}
       {c(u_{t_2}, u_{t_1})}
\]



These formulas form the backbone of copula-based Bayesian forecasting.
