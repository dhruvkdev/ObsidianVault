
## Linear Regression Model

The prediction function for linear regression is:

$$
f_{w,b}(x^{(i)}) = wx^{(i)} + b
\tag{1}
$$

Where:

- $x^{(i)}$ = input feature
- $y^{(i)}$ = actual target value
- $w$ = weight (slope)
- $b$ = bias (intercept)

---

## Cost Function

The goal is to find the values of **$w$** and **$b$** that minimize the prediction error.

The cost function is:

$$
J(w,b)=\frac{1}{2m}\sum_{i=0}^{m-1}\left(f_{w,b}(x^{(i)})-y^{(i)}\right)^2
\tag{2}
$$

Where:

- $m$ = number of training examples
- Lower cost means better predictions.

> [!note]
> Gradient Descent minimizes this cost function by repeatedly adjusting $w$ and $b$.

---

# Gradient Descent Algorithm

Repeat until convergence:

$$
\begin{aligned}
w &= w-\alpha\frac{\partial J(w,b)}{\partial w} \\
b &= b-\alpha\frac{\partial J(w,b)}{\partial b}
\end{aligned}
\tag{3}
$$

Where:

- $\alpha$ = learning rate
- $\frac{\partial J}{\partial w}$ = slope with respect to $w$
- $\frac{\partial J}{\partial b}$ = slope with respect to $b$

> [!important]
> **Update $w$ and $b$ simultaneously.**
>
> Compute both gradients first, then update both parameters together.

---

# Gradient Equations

### Gradient with respect to $w$

$$
\frac{\partial J(w,b)}{\partial w}
=
\frac{1}{m}
\sum_{i=0}^{m-1}
(f_{w,b}(x^{(i)})-y^{(i)})x^{(i)}
\tag{4}
$$

### Gradient with respect to $b$

$$
\frac{\partial J(w,b)}{\partial b}
=
\frac{1}{m}
\sum_{i=0}^{m-1}
(f_{w,b}(x^{(i)})-y^{(i)})
\tag{5}
$$

---

# Implementation Plan

Implement three functions:

- `compute_gradient()`
- `compute_cost()`
- `gradient_descent()`

---

## Naming Convention

Python variable names:

| Mathematical Expression | Python Variable |
|--------------------------|-----------------|
| $\frac{\partial J}{\partial w}$ | `dj_dw` |
| $\frac{\partial J}{\partial b}$ | `dj_db` |

> **w.r.t.** = *With Respect To*

---

# compute_gradient()

This function calculates:

- $\frac{\partial J}{\partial w}$
- $\frac{\partial J}{\partial b}$

```python
def compute_gradient(x, y, w, b):
    """
    Computes the gradient for linear regression.

    Args:
        x (ndarray): Training data
        y (ndarray): Target values
        w (float): Weight
        b (float): Bias

    Returns:
        dj_dw (float): Gradient w.r.t. w
        dj_db (float): Gradient w.r.t. b
    """

    m = x.shape[0]

    dj_dw = 0
    dj_db = 0

    for i in range(m):

        f_wb = w * x[i] + b

        dj_dw += (f_wb - y[i]) * x[i]
        dj_db += (f_wb - y[i])

    dj_dw /= m
    dj_db /= m

    return dj_dw, dj_db
```

---

# Step-by-Step Explanation

For every training example:

1. Predict the output

$$
f_{w,b}=wx+b
$$

2. Compute the error

$$
\text{error}=f_{w,b}-y
$$

3. Accumulate gradients

For **$w$**:

$$
\text{error}\times x
$$

For **$b$**:

$$
\text{error}
$$

4. Average over all training examples.

---

# Why Gradient Descent Works

The gradient tells us the **direction of steepest increase** of the cost function.

Gradient Descent moves in the **opposite direction**, causing the cost to decrease.

> [!tip]
> Imagine the cost function as a bowl.
>
> - Positive gradient → move left.
> - Negative gradient → move right.
> - Zero gradient → you've reached the minimum.

---

# Key Takeaways

- Linear regression predicts:

$$
f(x)=wx+b
$$

- Cost measures prediction error.

- Gradient tells how to change parameters.

- Gradient Descent repeatedly updates:

$$
w=w-\alpha\frac{\partial J}{\partial w}
$$

$$
b=b-\alpha\frac{\partial J}{\partial b}
$$

- Compute gradients **before** updating parameters.

- Repeat until the gradients become close to zero.

---

# Summary

| Concept | Formula |
|----------|---------|
| Prediction | $f(x)=wx+b$ |
| Cost | $\frac{1}{2m}\sum(f-y)^2$ |
| Gradient (w) | $\frac{1}{m}\sum(f-y)x$ |
| Gradient (b) | $\frac{1}{m}\sum(f-y)$ |
| Update Rule | parameter = parameter − learning rate × gradient |

