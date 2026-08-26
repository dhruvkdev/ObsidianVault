### Notation
- **Layer Numbering:** Denoted by superscript square brackets (e.g., $[1]$, $[2]$).
- **Input Layer:** Layer 0 is represented as the input vector $\vec{x}$.
- **Activation Vector:** The output of a layer is a vector of its neurons' activation values, denoted as $\vec{a}^{[l]}$ for layer $l$.

### Layer Computations
- **Parameters:** Each neuron $j$ in layer $l$ has its own weight vector $\vec{w}_j^{[l]}$ and bias $b_j^{[l]}$.
- **Linear Step:** The intermediate value $z$ is the dot product of the weights and inputs, plus the bias: 
  $z = \vec{w}_j^{[l]} \cdot \vec{x} + b_j^{[l]}$
- **Activation Step:** The neuron's output is calculated by passing $z$ through an activation function $g(z)$. 
  - *Example for neuron 1, layer 1:* $a_1^{[1]} = g(\vec{w}_1^{[1]} \cdot \vec{x} + b_1^{[1]})$

### Activation Function
- The slide uses the **sigmoid** activation function to output a value between 0 and 1:
  $g(z) = \frac{1}{1 + e^{-z}}$

### Example Output
- The individual activations combine to form the layer's output vector. For example:
  $\vec{a}^{[1]} = \begin{bmatrix} 0.3 \\ 0.7 \\ 0.2 \end{bmatrix}$


# Neural Network Notation

### General Activation Formula
The activation value for a specific neuron across any hidden layer is generalized by the following formula:

$$a_j^{[l]} = g(\vec{w}_j^{[l]} \cdot \vec{a}^{[l-1]} + b_j^{[l]})$$

### Variable Breakdown
- $a_j^{[l]}$: Activation value of layer $l$, unit (neuron) $j$.
- $g$: The activation function (e.g., sigmoid).
- $\vec{w}_j^{[l]}, b_j^{[l]}$: The parameters (weight vector $\vec{w}$ and bias $b$) specific to layer $l$, unit $j$.
- $\vec{a}^{[l-1]}$: The output vector from the previous layer ($l-1$). **Note:** This serves as the input data for the current layer $l$.

---
### Reference Image
![[Pasted image 20260826193626.png]]

![[Pasted image 20260826193845.png]]

![[Pasted image 20260826194443.png]]

![[Pasted image 20260826194811.png]]