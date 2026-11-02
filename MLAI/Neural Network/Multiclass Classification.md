Where y can take fixed but more than 2 values as a output.
![[Pasted image 20260906162938.png]]


## Softmax
![[Pasted image 20260906163304.png]]

![[Pasted image 20260906163514.png]]

![[Pasted image 20260906163748.png]]

![[Pasted image 20260906163907.png]]

### Numerical Roundoff Errors in Logistic Loss
## Core Concept

When calculating logistic loss in machine learning models, computing the sigmoid activation ($a$) separately from the cross-entropy loss can lead to **numerical roundoff errors**. This happens because of floating-point precision limits when dealing with very small or very large numbers (e.g., calculations like $1 + \frac{1}{10,000}$ or $1 - \frac{1}{10,000}$).

A more numerically stable approach combines the activation and the loss calculation into a single mathematical step using the raw **logit** ($z$).

## The Math

**1. Standard Logistic Regression Activation:**

$$a = g(z) = \frac{1}{1 + e^{-z}}$$

**2. Original Loss (Prone to roundoff errors):**

The standard formula computes $a$ first, then plugs it into the loss function:

$$loss = -y \log(a) - (1 - y)\log(1 - a)$$

**3. More Accurate Loss (Combined):**

By substituting the formula for $a$ directly into the loss equation, deep learning frameworks can mathematically simplify the expression under the hood to prevent precision loss. In this context, $z$ is referred to as the **logit**.

$$loss = -y \log\left(\frac{1}{1 + e^{-z}}\right) - (1 - y)\log\left(1 - \frac{1}{1 + e^{-z}}\right)$$

## Code Implementation (TensorFlow / Keras)

To apply this more accurate computation in code, you must change the final layer's activation from `sigmoid` to `linear` and set `from_logits=True` in your loss function.

#### ❌ Less Accurate (Original) Implementation
```python
model = Sequential([
    Dense(units=25, activation='relu'),
    Dense(units=15, activation='relu'),
    Dense(units=1, activation='sigmoid') # Computes intermediate value 'a'
])

model.compile(loss=BinaryCrossEntropy())
```

#### ✅ More Numerically Accurate Implementation

```python
model = Sequential([
    Dense(units=25, activation='relu'),
    Dense(units=15, activation='relu'),
    Dense(units=1, activation='linear') # Outputs the raw logit 'z'
])

# from_logits=True tells the loss function to handle the sigmoid transformation internally
model.compile(loss=BinaryCrossEntropy(from_logits=True))
```

## Numerically Accurate Implementation of Softmax

## Core Concept

In a standard softmax regression, calculating the intermediate activations ($a_1, \dots, a_{10}$) before passing them to the loss function can lead to numerical roundoff errors due to floating-point precision limits. A more numerically stable approach calculates the loss directly from the raw logits ($z_1, \dots, z_{10}$), allowing the framework to optimize the math under the hood.

## The Math

**1. Standard Softmax Regression (Prone to roundoff)**

First, compute the activations:

$$(a_1, \dots, a_{10}) = g(z_1, \dots, z_{10})$$

Then, calculate the loss based on the target class $y$:

$$Loss = L(\vec{a}, y) = \begin{cases} -\log a_1 & \text{if } y = 1 \\ \vdots \\ -\log a_{10} & \text{if } y = 10 \end{cases}$$

**2. More Accurate Loss (Combined)**

By substituting the softmax equation directly into the loss function, the calculation bypasses the intermediate $a$ values, relying entirely on the raw logits ($z$):

$$L(\vec{a}, y) = \begin{cases} -\log\left(\frac{e^{z_1}}{e^{z_1} + \dots + e^{z_{10}}}\right) & \text{if } y = 1 \\ \vdots \\ -\log\left(\frac{e^{z_{10}}}{e^{z_1} + \dots + e^{z_{10}}}\right) & \text{if } y = 10 \end{cases}$$

## Code Implementation (TensorFlow / Keras)

To implement this more accurate computation, you must change the output layer's activation from `softmax` to `linear` and explicitly tell the loss function to handle the logit transformation by setting `from_logits=True`.

#### ❌ Less Accurate Implementation
```python
model = Sequential([
    Dense(units=25, activation='relu'),
    Dense(units=15, activation='relu'),
    Dense(units=10, activation='softmax') # Outputs probabilities 'a'
])

model.compile(loss=SparseCategoricalCrossEntropy())
```

#### ✅ More Numerically Accurate Implementation
```python
model = Sequential([
    Dense(units=25, activation='relu'),
    Dense(units=15, activation='relu'),
    Dense(units=10, activation='linear') # Outputs raw logits 'z'
])

# from_logits=True instructs the loss function to apply the softmax internally
model.compile(loss=SparseCategoricalCrossEntropy(from_logits=True))
```

# Logistic Regression: Numerically Accurate Implementation

![[Pasted image 20260906165347.png]]

## Core Concept

To achieve a more numerically accurate logistic regression in TensorFlow/Keras, you should configure your model to output raw **logits** ($z$) rather than post-activation probabilities. This allows the loss function to handle the sigmoid calculation internally, reducing floating-point roundoff errors during training.

However, because the model now outputs logits, you must manually apply the sigmoid function during the **prediction** phase to retrieve probabilities.

## Code Implementation Pipeline

### 1. Model Definition

Set the final output layer's activation to `linear` so it outputs the raw logit ($z$).

```python
model = Sequential([
    Dense(units=25, activation='sigmoid'),
    Dense(units=15, activation='sigmoid'),
    Dense(units=1, activation='linear') # Outputs raw logit 'z'
])
```

### 2. Loss and Compilation

Import the loss function and set `from_logits=True`. This tells Keras to apply the sigmoid transformation directly within the cross-entropy calculation for maximum numerical stability.


```python
from tensorflow.keras.losses import BinaryCrossentropy

model.compile(optimizer=..., loss=BinaryCrossentropy(from_logits=True))
```

### 3. Training (Fit)

The training step remains identical to standard implementations.

```python
model.fit(X, Y, epochs=100)
```

### 4. Prediction

Since the trained model outputs logits ($z$), passing new data `X` through the model yields these raw values. To get the final probability $f(x)$, pass the logits through TensorFlow's sigmoid function.


```python
# 1. Get the raw logit (z) from the model
logit = model(X) 

# 2. Convert logit to probability
f_x = tf.nn.sigmoid(logit)
```

## Softmax Loss Function

The loss function associated with Softmax is the **cross-entropy loss**:

$$L(\mathbf{a}, y) = \begin{cases} -\log(a_1), & \text{if } y = 1 \\ \vdots & \\ -\log(a_N), & \text{if } y = N \end{cases} \quad \text{(3)}$$

- **Where:**
    
    - $y$ is the target category for the given example.
        
    - $\mathbf{a}$ is the output vector of the Softmax function (where all values are probabilities that sum to 1).
        

> **Course Reminder:**
> 
> - **Loss** applies to a single training example.
>     
> - **Cost** covers all training examples across the dataset.
>     

## Indicator Function

In equation (3) above, only the line corresponding to the true target category contributes to the loss (all other lines evaluate to zero).

To write a generalized cost equation, we use an **indicator function** that evaluates to $1$ when the index matches the target and $0$ otherwise:

$$\mathbb{I}\{y = j\} = \begin{cases} 1, & \text{if } y = j \\ 0, & \text{otherwise} \end{cases}$$

## Cost Function

Using the indicator function and averaging across all examples, the overall cost function $J(\mathbf{w}, b)$ is defined as:

$$J(\mathbf{w}, b) = -\frac{1}{m} \sum_{i=1}^{m} \sum_{j=1}^{N} \mathbb{I}\{y^{(i)} = j\} \log \left( \frac{e^{z_j^{(i)}}}{\sum_{k=1}^{N} e^{z_k^{(i)}}} \right) \quad \text{(4)}$$

- **Where:**
    
    - $m$ = total number of training examples
        
    - $N$ = total number of output classes/categories
        
    - $z^{(i)}$ = raw model outputs (logits) for example $i$

