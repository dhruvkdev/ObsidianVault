![[Pasted image 20260806042143.png]]

$$f_{w, b}(\vec{x}) = w_1 \cdot x_1 + w_2 \cdot x_2 + \dots + w_n \cdot x_n$$
$$f_{w, x}(\vec{x}) = \vec{w} \cdot \vec{x} + b$$

![[Pasted image 20260808012430.png]]

![[Pasted image 20260808012812.png]]

## Gradient Descent for multiple linear regression
$$\vec{w} = [w_1, \dots, w_n]$$
$$f_{\vec{w}, b}(\vec{x}) = \vec{w} \cdot \vec{x} + b$$
*Algorithm:*
Repeat{
	$$w_j = w_j - \alpha \frac{\delta}{\delta w_j}J(\vec{w}, b)$$
	$$b = b - \alpha \frac{\delta}{\delta b}J(\vec{w}, b)$$
}

![[Pasted image 20260808174242.png]]

# Notation

This section summarizes the notation used throughout the course, including notation for models with multiple features.

## General Notation

|Symbol|Description|Python|
|---|---|---|
|$a$|Scalar (non-bold)|—|
|$\mathbf{a}$|Vector (bold)|—|
|$\mathbf{A}$|Matrix (bold capital)|—|

## Regression Notation

|   |   |   |
|---|---|---|
|Symbol|Description|Python|
|$\mathbf{X}$|Training example matrix|`X_train`|
|$\mathbf{y}$|Training example targets|`y_train`|
|$\mathbf{x}^{(i)}$|$i$th training example|`X[i]`|
|$y^{(i)}$|Target value for the $i$th training example|`y[i]`|
|$m$|Number of training examples|`m`|
|$n$|Number of features in each training example|`n`|
|$\mathbf{w}$|Parameter: weight vector|`w`|
|$b$|Parameter: bias|`b`|
|$f_{\mathbf{w},b}(\mathbf{x}^{(i)})$|Model's prediction for the $i$th training example|`f_wb`|

### Model Function

For a model with multiple features, the prediction is given by:
$$
\mathbf{w} \cdot \mathbf{x}^{(i)} + b  
$$

where:

- $\mathbf{w}$ is the **weight vector**
- $\mathbf{x}^{(i)}$ is the **$i^{th}$ training example**
- $b$ is the **bias**
- $f_{\mathbf{w},b}(\mathbf{x}^{(i)})$ is the **model's prediction**
- $\mathbf{w} \cdot \mathbf{x}^{(i)}$ is the **dot product** of the weight vector and the feature vector
- $m$ is the number of training examples
- $n$ is the number of features

> **Key idea:**  
> With multiple features, $\mathbf{w}$ and $\mathbf{x}$ are vectors rather than single numbers. The model computes their dot product and then adds the bias $b$.

![[Pasted image 20260821194337.png]]
