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

