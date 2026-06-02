When we want to predict a certain behavior which depends on some input parameters and we want to try to fit a line or plane sort of from that.

Let's say $h$ is the output function we require, and $x_1$ and $x_2$ are the two independent functions, then $$h \space = \space \theta_1 \space + \space \theta_2 \cdot x_1 \space + \space \theta_3 \cdot x_2$$
$$h \space = \space \sum_{i=0}^{n} \theta_i \cdot x_i$$
where $x_0$ = 1, $x_0$ is a dummy feature which always takes the value 1.
and $\theta$ is called parameter.

#### Standard Notations
$m$ = no. of rows in the training dataset.
$x$ = inputs/features
$y$ = output/target variable
$(x, y)$ = training example
$(x^i, y^i)$ = $i^{th}$  training example

#### Our Aim
We want to choose such $\theta$'s such that $h(x)$ = $y$ and since $h$ is dependent on both $x$ and $y$, so $h_\theta(x)$ = $y$
So, we want to minimize,
$$J(\theta) =(1/2 \cdot \sum_{i=1}^m (h_\theta(x^i) - y)^2)$$
where $J$ is called $Cost \space Function$.

## Gradient Descent

![[Pasted image 20260602153203.png]]

In gradient descent we stand at a position, and we take the baby steps to minimize $J(\theta)$ as much as possible.

The Gradient Descent is defined as follows:
$$\theta_j := \theta_j - \alpha \cdot (\delta / \delta \theta_j) \cdot J(\theta)$$
where $\alpha$ is the learning rate.
In practice, $\alpha$ is generally set to $0.01$ 

On simplification,
$$\delta / \delta \theta_j = \sum_{i=1}^m(h_\theta(x^i) - y^i) \cdot x_j^i$$

Since we have the quadratic term in the $J(\theta)$, so it actually looks like this image, where the local minima is also the global minima.
![[Pasted image 20260602154746.png]]

This version of Gradient Descent is known as Batch Gradient Descent, since each iteration of gradient descent requires us to scan through the whole of dataset.

## Stochastic Gradient Descent

Stochastic gradient descent, we look for each data, and try to fit that data in the $\theta$'s.

![[Pasted image 20260602160347.png]]

It does not converge, but rather it takes a random path but on average gives the similar results.

Decrease the learning rate to optimize the algorithm rather than using mini batch gradient descent where we use stochastic gradient descent but for 100 data in batches , and for each batch, we use the batch gradient descent.

### Some important Linear Algebra.

if $f(A)$ = $tr(AB)$, where A, B are matrices and tr. = trace of a matrix.
then,
$$ \nabla_\theta \cdot f(\theta) = B^T$$

Also,
$$ \nabla_A tr.(AA^TC) = CA + C^TA$$

Also,
$$Z^TZ = \sum Z^2$$
## Normal Equations
These Normal Equations are only for Linear Regression, later Linear Regression will be used in a lot of other algorithms as well, but this method cannot be used there. 
These normal equations gives the most optimal $\theta$s in 1 go, rather than going iteratively.

$$J(\theta) =(1/2 \cdot \sum_{i=1}^m (h_\theta(x^i) - y)^2)$$
If we define matrix X as:
![[Pasted image 20260602163449.png|362]]

and matrix Y as:
![[Pasted image 20260602163530.png|208]]

then 
$$J(\theta) = 1/2 (X\theta - Y)^T(X\theta-Y)$$

$$=> \nabla_\theta J(\theta) = \nabla_\theta 1/2 (X\theta - Y)^T(X\theta - Y)$$
$$= \nabla_\theta 1/2 (\theta^TX^T - Y^T)(X\theta - Y)$$
$$ = X^TX\theta - X^TY$$
Now, to find the global minima, we put this derivative to $0$.
=> $X^TX\theta = X^TY$
=> $\theta = (X^TX)^{-1}(X^TY)$
If X is non-invertible, that means we have redundant features, that means some features are linearly dependent, we can get the pseudo-inverse. 
