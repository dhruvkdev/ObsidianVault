
![[Pasted image 20260722004624.png]]

Representing the model:
![[Pasted image 20260722005141.png]]

# Notation

> [!info]
> This note summarizes the notation used throughout the course.

## General Notation

| Symbol       | Description       | Python (if applicable) |
| ------------ | ----------------- | ---------------------- |
| $a$          | Scalar (non-bold) |                        |
| $\mathbf{a}$ | Vector (bold)     |                        |

---

## Regression Notation

| Symbol               | Description                                                                             | Python       |
| -------------------- | --------------------------------------------------------------------------------------- | ------------ |
| $\mathbf{x}$         | Training example feature values (Size in 1000 sqft)                                     | `x_train`    |
| $\mathbf{y}$         | Training example targets (Price in \$1000s)                                             | `y_train`    |
| $x^{(i)},\; y^{(i)}$ | $i^\text{th}$ training example                                                          | `x_i`, `y_i` |
| $m$                  | Number of training examples                                                             | `m`          |
| $w$                  | Model parameter: weight                                                                 | `w`          |
| $b$                  | Model parameter: bias                                                                   | `b`          |
| $f_{w,b}(x^{(i)})$   | Model prediction for the $i^\text{th}$ example, where $f_{w,b}(x^{(i)}) = wx^{(i)} + b$ | `f_wb`       |

---

## Key Formula

$$
f_{w,b}(x) = wx + b
$$

Where:
- $w$ = weight
- $b$ = bias
- $x$ = input feature
- $f_{w,b}(x)$ = predicted output


## Cost Function:

![[Pasted image 20260722011618.png]]

The cost function curve with $w$ and $b$ as variables:
![[Pasted image 20260722013143.png]]

