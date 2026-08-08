[[Multiple Linear Regression]]

# Housing Price Prediction

We use **housing price prediction** as our motivating example.
The dataset contains **3 training examples** and **4 features**:

|Size (sqft)|Bedrooms|Floors|Age|Price ($1000s)|
|--:|--:|--:|--:|--:|
|2104|5|1|45|460|
|1416|3|2|40|232|
|852|2|1|35|178|

The features are:

$$  
\mathbf{x} = [\text{size},\text{bedrooms},\text{floors},\text{age}]  
$$

We will use these values to train a **linear regression model** and predict prices for new houses.

For example:

$$  
\mathbf{x} = [1200, 3, 1, 40]  
$$

The model is:

$$  
f_{\mathbf{w},b}(\mathbf{x}) = \mathbf{w}\cdot\mathbf{x}+b  
$$

### Training Data

```python
X_train = np.array([
    [2104, 5, 1, 45],
    [1416, 3, 2, 40],
    [852, 2, 1, 35]
])

y_train = np.array([460, 232, 178])
```

Here, `X_train` contains the **features**, while `y_train` contains the **prices**.

> **Note:** Size is given in sqft instead of 1000 sqft, which will cause an issue addressed in the next lab.

```python
X_train = np.array([[2104, 5, 1, 45], [1416, 3, 2, 40], [852, 2, 1, 35]])
y_train = np.array([460, 232, 178])
```
## Parameter Vector $\mathbf{w}$ and $b$

- $\mathbf{w}$ is a vector with **$n$ elements**.
    
    - Each element is the parameter (weight) for one feature.
        
    - In our dataset, $n = 4$.
        
    - It is represented as a column vector:
        

$$  
\mathbf{w} =  
\begin{bmatrix}  
w_0 \  
w_1 \  
\vdots \  
w_{n-1}  
\end{bmatrix}  
$$

- $b$ is a **scalar parameter** called the bias.
For demonstration, $\mathbf{w}$ and $b$ are initialized with values close to the optimal solution.
In NumPy, $\mathbf{w}$ is a **1-D array**.
```python
b_init = 785.1811367994083
w_init = np.array([ 0.39133535, 18.75376741, -53.36032453, -26.42131618])
print(f"w_init shape: {w_init.shape}, b_init type: {type(b_init)}")
```
```python
def predict(x, w, b): 
    """
    single predict using linear regression
    Args:
      x (ndarray): Shape (n,) example with multiple features
      w (ndarray): Shape (n,) model parameters   
      b (scalar):             model parameter 
      
    Returns:
      p (scalar):  prediction
    """
    p = np.dot(x, w) + b     
    return p 
    
# get a row from our training data
x_vec = X_train[0,:]
print(f"x_vec shape {x_vec.shape}, x_vec value: {x_vec}")

# make a prediction
f_wb = predict(x_vec,w_init, b_init)
print(f"f_wb shape {f_wb.shape}, prediction: {f_wb}")   
```

# 4. Compute Cost With Multiple Variables

For multiple features, the cost function is:

## $$  
J(\mathbf{w}, b)

\frac{1}{2m}  
\sum_{i=0}^{m-1}  
\left(  
f_{\mathbf{w},b}(\mathbf{x}^{(i)}) - y^{(i)}  
\right)^2  
$$

where the model is:

## $$  
f_{\mathbf{w},b}(\mathbf{x}^{(i)})

\mathbf{w}\cdot\mathbf{x}^{(i)} + b  
$$

### Key Difference

Unlike the previous labs, $\mathbf{w}$ and $\mathbf{x}^{(i)}$ are **vectors** rather than scalars, allowing the model to work with **multiple features**.

```python
def compute_cost(X, y, w, b): 
    """
    compute cost
    Args:
      X (ndarray (m,n)): Data, m examples with n features
      y (ndarray (m,)) : target values
      w (ndarray (n,)) : model parameters  
      b (scalar)       : model parameter
      
    Returns:
      cost (scalar): cost
    """
    m = X.shape[0]
    cost = 0.0
    for i in range(m):                                
        f_wb_i = np.dot(X[i], w) + b           #(n,)(n,) = scalar (see np.dot)
        cost = cost + (f_wb_i - y[i])**2       #scalar
    cost = cost / (2 * m)                      #scalar    
    return cost
```

# Gradient Descent With Multiple Variables

For multiple features, gradient descent updates **all parameters simultaneously**:

$$  
w_j := w_j - \alpha \frac{\partial J(\mathbf{w},b)}{\partial w_j}  
\qquad j=0,\dots,n-1  
$$

$$  
b := b - \alpha \frac{\partial J(\mathbf{w},b)}{\partial b}  
$$

Repeat until convergence.

### Gradients

# $$  
\frac{\partial J}{\partial w_j}

\frac{1}{m}  
\sum_{i=0}^{m-1}  
\left(f_{\mathbf{w},b}(\mathbf{x}^{(i)})-y^{(i)}\right)x_j^{(i)}  
$$

# $$  
\frac{\partial J}{\partial b}

\frac{1}{m}  
\sum_{i=0}^{m-1}  
\left(f_{\mathbf{w},b}(\mathbf{x}^{(i)})-y^{(i)}\right)  
$$

Where:

- $m$ = number of training examples
    
- $n$ = number of features
    
- $\alpha$ = learning rate
    
- $f_{\mathbf{w},b}(\mathbf{x}^{(i)})$ = model prediction
    
- $y^{(i)}$ = target value
    

## Computing the Gradient

The implementation typically uses:

1. An outer loop over the **$m$ training examples**.
    
2. Calculate and accumulate the gradient for $b$.
    
3. A second loop over the **$n$ features** to calculate each gradient for $w_j$.


```python
def compute_gradient(X, y, w, b): 
    """
    Computes the gradient for linear regression 
    Args:
      X (ndarray (m,n)): Data, m examples with n features
      y (ndarray (m,)) : target values
      w (ndarray (n,)) : model parameters  
      b (scalar)       : model parameter
      
    Returns:
      dj_dw (ndarray (n,)): The gradient of the cost w.r.t. the parameters w. 
      dj_db (scalar):       The gradient of the cost w.r.t. the parameter b. 
    """
    m,n = X.shape           #(number of examples, number of features)
    dj_dw = np.zeros((n,))
    dj_db = 0.

    for i in range(m):                             
        err = (np.dot(X[i], w) + b) - y[i]   
        for j in range(n):                         
            dj_dw[j] = dj_dw[j] + err * X[i, j]    
        dj_db = dj_db + err                        
    dj_dw = dj_dw / m                                
    dj_db = dj_db / m                                
        
    return dj_db, dj_dw
```

```python
def gradient_descent(X, y, w_in, b_in, cost_function, gradient_function, alpha, num_iters): 
    """
    Performs batch gradient descent to learn w and b. Updates w and b by taking 
    num_iters gradient steps with learning rate alpha
    
    Args:
      X (ndarray (m,n))   : Data, m examples with n features
      y (ndarray (m,))    : target values
      w_in (ndarray (n,)) : initial model parameters  
      b_in (scalar)       : initial model parameter
      cost_function       : function to compute cost
      gradient_function   : function to compute the gradient
      alpha (float)       : Learning rate
      num_iters (int)     : number of iterations to run gradient descent
      
    Returns:
      w (ndarray (n,)) : Updated values of parameters 
      b (scalar)       : Updated value of parameter 
      """
    
    # An array to store cost J and w's at each iteration primarily for graphing later
    J_history = []
    w = copy.deepcopy(w_in)  #avoid modifying global w within function
    b = b_in
    
    for i in range(num_iters):

        # Calculate the gradient and update the parameters
        dj_db,dj_dw = gradient_function(X, y, w, b)   ##None

        # Update Parameters using w, b, alpha and gradient
        w = w - alpha * dj_dw               ##None
        b = b - alpha * dj_db               ##None
      
        # Save cost J at each iteration
        if i<100000:      # prevent resource exhaustion 
            J_history.append( cost_function(X, y, w, b))

        # Print cost every at intervals 10 times or as many iterations if < 10
        if i% math.ceil(num_iters / 10) == 0:
            print(f"Iteration {i:4d}: Cost {J_history[-1]:8.2f}   ")
        
    return w, b, J_history #return final w,b and J history for graphing
```


