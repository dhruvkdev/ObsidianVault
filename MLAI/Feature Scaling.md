![[Pasted image 20260808181212.png]]

When we have different features which can range between different values, it can cause gradient descent to run slowly. We rescale them, so they take comparable range of values, which can speed up the gradient descent significantly.



**Feature scaling** adjusts the range of features so that they have similar scales.

This is especially important for **gradient descent**, because features with very different ranges can make gradient descent converge slowly.

> **Goal:** Bring features to roughly comparable ranges, often around **$-1$ to $1$**.

---

## Why Feature Scaling?

Suppose a model has:

- Size: $300$–$2000$ sqft
    
- Bedrooms: $1$–$5
    
- Age: $1$–$100 years
    

The size feature has a much larger range than the others.

Without scaling, gradient descent can take an inefficient path toward the minimum.

**Feature scaling → faster and more efficient gradient descent.**

---

# 1. Divide by Maximum

Divide each feature value by the maximum value of that feature:

$$  
x_{\text{scaled}} = \frac{x}{x_{\max}}  
$$

This generally gives values between **0 and 1** when the feature is non-negative.

### Example

If the maximum house size is $2000$ sqft:

$$  
x_{\text{scaled}} = \frac{1500}{2000} = 0.75  
$$

---

# 2. Mean Normalization

Mean normalization centers the feature around zero.

# $$  
x_{\text{scaled}}

\frac{x-\mu}{x_{\max}-x_{\min}}  
$$

where:

- $\mu$ = mean of the feature
    
- $x_{\max}$ = maximum value
    
- $x_{\min}$ = minimum value
    

This typically produces values roughly between **$-1$ and $1$**.

---

# 3. Z-Score Normalization ⭐

Z-score normalization uses the **standard deviation**:

# $$  
x_{\text{scaled}}

\frac{x-\mu}{\sigma}  
$$

where:

- $\mu$ = mean
    
- $\sigma$ = standard deviation
    

The resulting values are centered around **0**.

Unlike the previous methods, there is **no fixed range**. Values can be less than $-1$ or greater than $1$.

---

## Which Method Should I Use?

|Method|Formula|Typical Range|
|---|---|---|
|Maximum scaling|$\frac{x}{x_{\max}}$|$0$ to $1$|
|Mean normalization|$\frac{x-\mu}{x_{\max}-x_{\min}}$|Roughly $-1$ to $1$|
|Z-score normalization|$\frac{x-\mu}{\sigma}$|Roughly centered around $0$|

**Z-score normalization is commonly used in machine learning.**

---

## Practical Guidelines

- Aim for feature values **roughly between $-1$ and $1$**.
    
- Exact ranges are not required.
    
- Features with **very large or very small ranges** benefit the most from scaling.
    
- Feature scaling usually makes **gradient descent converge faster**.
    
- It is generally safe and rarely harmful.
    

> **Key idea:** Feature scaling does not change the information in a feature. It only changes its numerical scale so that optimization works more efficiently.