## Network Architecture

The slide demonstrates a two-layer neural network model predicting outcomes based on two input features.

- **Input ($\vec{x}$):** A 1D array representing 2 features (e.g., temperature and duration).
    
- **Layer 1:** A hidden layer with 3 units (neurons). Outputs activation vector $\vec{a}^{[1]}$.
    
- **Layer 2:** An output layer with 1 unit. Outputs final activation $\vec{a}^{[2]}$.
    

## Mathematical Formulation

For a given layer $l$ and unit $j$, the activation is calculated as:

$$a_j^{[l]} = g(\vec{w}_j^{[l]} \cdot \vec{x} + b_j^{[l]})$$

_(Where $g$ represents the activation function, in this case, a sigmoid)._

For Layer 1, the activations for the three individual units are computed as:

- **Unit 1:** $a_1^{[1]} = g(\vec{w}_1^{[1]} \cdot \vec{x} + b_1^{[1]})$
    
- **Unit 2:** $a_2^{[1]} = g(\vec{w}_2^{[1]} \cdot \vec{x} + b_2^{[1]})$
    
- **Unit 3:** $a_3^{[1]} = g(\vec{w}_3^{[1]} \cdot \vec{x} + b_3^{[1]})$
    

## NumPy Implementation (Layer 1)

The handwritten annotations emphasize using 1D arrays for the parameters. The math is translated into Python code sequentially for each unit before being aggregated into a single output array `a1`.

```python
import numpy as np

# Input features (1D array)
x = np.array([200, 17])

# --- Unit 1 ---
w1_1 = np.array([1, 2])
b1_1 = np.array([-1])
z1_1 = np.dot(w1_1, x) + b1_1
a1_1 = sigmoid(z1_1)

# --- Unit 2 ---
w1_2 = np.array([-3, 4])
b1_2 = np.array([1])
z1_2 = np.dot(w1_2, x) + b1_2
a1_2 = sigmoid(z1_2)

# --- Unit 3 ---
w1_3 = np.array([5, -6])
b1_3 = np.array([2])
z1_3 = np.dot(w1_3, x) + b1_3
a1_3 = sigmoid(z1_3)

# --- Layer 1 Output Vector ---
a1 = np.array([a1_1, a1_2, a1_3])
```

## Variable Naming Convention

The slide includes a specific mapping for translating superscripts/subscripts into code variables since standard programming languages do not support bracketed superscripts in variable names:

- **Mathematical notation:** $\vec{w}_1^{[2]}$ (Weight vector for Layer 2, Unit 1)
    
- **Python equivalent:** `w2_1` (`[layer]_unit`)

![[Pasted image 20260904055351.png]]

![[Pasted image 20260904055746.png]]

![[Pasted image 20260904061039.png]]

![[Pasted image 20260904061243.png]]

![[Pasted image 20260904061801.png]]