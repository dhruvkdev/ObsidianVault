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
We cannot use the same cost function as in [[MLAI/Regression Model/Linear Regression|Linear Regression]] because then the cost function would turn out to be non-convex.
![[Pasted image 20260817191804.png]]

Let's call this internal of the Cost function to be equal to Loss Function.
$$L = \frac{1}{2} \cdot (f_{\vec{w}, b} (\vec{x})^i - y^i)^2$$
$$=> J = \frac{1}{m} \cdot \sum L$$

By changing the definition of the Loss Function to:
![[Pasted image 20260817192351.png]]

![[Pasted image 20260817192451.png]]

![[Pasted image 20260817192641.png]]

![[Pasted image 20260817193519.png]]


![[Pasted image 20260817193915.png]]

### Gradient Descent
![[Pasted image 20260817195920.png]]

![[Pasted image 20260817200025.png]]

Also the feature scaling can be used here in the logistic regression as well.

![[Pasted image 20260821194825.png]]![[Pasted image 20260821194916.png]]
