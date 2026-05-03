Poisson regression is a generalised linear model (GLM) suited for **count outcome data** — where the response variable represents the number of times an event occurs within a fixed unit of observation (time, area, or person-at-risk). In epidemiology, it is the standard method for modelling **disease counts** as a function of exposure level and covariates.

## Research Objective

> **To model the relationship between disease count and exposure level (Low / Medium / High), adjusting for age group, sex, and smoking status, while accounting for differences in the population at risk.**

## Statistical Framework

$$
\log(\mu_i) = \log(n_i) + \beta_0 + \beta_1 \cdot \text{Exposure}_i + \beta_2 \cdot \text{Age}_i + \beta_3 \cdot \text{Sex}_i + \beta_4 \cdot \text{Smoking}_i
$$

where $\mu_i$ is the expected disease count, $n_i$ is the population at risk (offset), and the $\beta$s are regression coefficients.

---
