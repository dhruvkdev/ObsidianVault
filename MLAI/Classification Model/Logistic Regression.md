We use the `sigmoid` function for classification problems.

![[Pasted image 20260816160127.png]]

![[Pasted image 20260816160256.png]]

### Interpretation of Logistic Regression Output

A logistic regression model applies the **sigmoid function** to the familiar linear regression model:

$$  
f_{\mathbf{w},b}(\mathbf{x}^{(i)}) = g(\mathbf{w}\cdot\mathbf{x}^{(i)} + b)  
$$

where

$$  
g(z)=\frac{1}{1+e^{-z}}  
$$

![[Pasted image 20260816161210.png]]

## When does the Model predict 1?
$$  
f_{\mathbf{w},b}(\mathbf{x}) = g(\mathbf{w}\cdot\mathbf{x}+b)  
$$

Let:

$$  
z=\mathbf{w}\cdot\mathbf{x}+b  
$$

Then:

$$  
g(z)=\frac{1}{1+e^{-z}}  
$$

So:

$$  
f_{\mathbf{w},b}(\mathbf{x})  
= \frac{1}{1+e^{-(\mathbf{w}\cdot\mathbf{x}+b)}}  
= P(y=1\mid x;\mathbf{w},b)  
$$

### Prediction

Use **0.5 as the threshold**:

$$  
f_{\mathbf{w},b}(\mathbf{x})\geq0.5  
\Rightarrow \hat{y}=1  
$$

$$  
f_{\mathbf{w},b}(\mathbf{x})<0.5  
\Rightarrow \hat{y}=0  
$$

Since:

$$  
g(z)\geq0.5 \iff z\geq0  
$$

Therefore:

$$  
\mathbf{w}\cdot\mathbf{x}+b\geq0  
\Rightarrow \hat{y}=1  
$$

$$  
\mathbf{w}\cdot\mathbf{x}+b<0  
\Rightarrow \hat{y}=0  
$$

![[Pasted image 20260816162705.png]]

![[Pasted image 20260816162835.png]]

## Cost Function
We cannot use the same cost function as in [[MLAI/Regression Model/Linear Regression|Linear Regression]] because 