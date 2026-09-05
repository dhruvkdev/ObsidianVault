![[Pasted image 20260904064351.png]]

![[Pasted image 20260904064729.png]]


![[Pasted image 20260904064946.png]]
The slide illustrates how to define a multi-layer neural network function $f(\vec{x})$ mapping inputs to a final output prediction. The architecture consists of three sequential layers:

- **Layer 1:** A hidden layer with 25 units. It takes the input $\vec{x}$, utilizes parameters $W^{[1]}$ and $\vec{b}^{[1]}$, and outputs activation vector $\vec{a}^{[1]}$.
    
- **Layer 2:** A hidden layer with 15 units. It takes $\vec{a}^{[1]}$ as input, utilizes parameters $W^{[2]}$ and $\vec{b}^{[2]}$, and outputs activation vector $\vec{a}^{[2]}$.
    
- **Layer 3 (Output Layer):** A final layer with 1 unit. It takes $\vec{a}^{[2]}$ as input, utilizes parameters $W^{[3]}$ and $\vec{b}^{[3]}$, and outputs the final scalar activation $\vec{a}^{[3]}$, which represents the model's prediction $f(\vec{x})$.
    

## TensorFlow/Keras Implementation

The conceptual diagram translates directly into TensorFlow code using the Keras API. The model is built by passing a list of `Dense` layers to the `Sequential` constructor, matching the number of units and activation function (sigmoid) for each layer step-by-step.


```python
import tensorflow as tf
from tensorflow.keras import Sequential
from tensorflow.keras.layers import Dense

model = Sequential([
    Dense(units=25, activation='sigmoid'),
    Dense(units=15, activation='sigmoid'),
    Dense(units=1, activation='sigmoid'),
])
```

![[Pasted image 20260904065237.png]]

## Mathematical Formulations

The slide distinguishes between the loss computed for a single example and the overall cost across the entire dataset.

- **Loss Function ($L$):** Measures the error for a single training example by comparing the prediction $f(\vec{x})$ to the true target $y$. For a binary classification problem (like identifying handwritten digits), the model uses **logistic loss**, commonly referred to as **binary cross entropy**:
    
    $$L(f(\vec{x}), y) = -y\log(f(\vec{x})) - (1 - y)\log(1 - f(\vec{x}))$$
    
- **Cost Function ($J$):** Computes the average loss over the entire training set of $m$ examples.
    
    $$J(W, B) = \frac{1}{m} \sum_{i=1}^{m} L(f(\vec{x}^{(i)}), y^{(i)})$$
    
    The parameters $W$ and $B$ represent the collection of weights and biases across all layers of the network (e.g., $W^{[1]}, W^{[2]}, W^{[3]}$ and $\vec{b}^{[1]}, \vec{b}^{[2]}, \vec{b}^{[3]}$).
    

## TensorFlow/Keras Implementation

To apply these mathematical concepts in Keras, the desired loss function is passed into the `model.compile()` method. The choice depends entirely on the problem type.


```python
# Binary Classification (Categorical prediction)
from tensorflow.keras.losses import BinaryCrossentropy
model.compile(loss=BinaryCrossentropy())

# Regression (Predicting continuous numbers)
from tensorflow.keras.losses import MeanSquaredError
model.compile(loss=MeanSquaredError())
```

![[Pasted image 20260904065522.png]]

