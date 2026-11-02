![[Pasted image 20261008160039.png]]

## 1. Core Concept

**Backpropagation** (short for "backward propagation of errors") is the algorithm used to train neural networks. It computes the gradient of the loss function with respect to the weights of the network.

Think of it as a two-way street:

1. **Forward Pass:** Data moves from input to output, making a prediction and calculating the error (Loss).
    
2. **Backward Pass:** The error moves from output back to input, calculating how much each weight contributed to that error (the gradients).
    

This gradient is then used by an optimization algorithm (like [[Gradient Descent]]) to update the weights and minimize the loss.

## 2. The Chain Rule: The Heart of Backprop

The entire backpropagation algorithm is just the systematic application of the **Chain Rule** from calculus.

If you have a function $f(g(x))$, the derivative of $f$ with respect to $x$ is:

$$\frac{\partial f}{\partial x} = \frac{\partial f}{\partial g} \cdot \frac{\partial g}{\partial x}$$

In a neural network, the loss $L$ depends on the output $y$, which depends on the hidden layer $h$, which depends on the weights $w$. Backprop calculates $\frac{\partial L}{\partial w}$ by chaining these derivatives backwards.

## 3. Step-by-Step Derivation (Single Neuron Example)

Let's look at a simple computational graph for a single neuron to see how the math works.

Assume a simple linear function followed by a non-linear activation, and a squared error loss:

- **Input:** $x$
    
- **Weight:** $w$
    
- **Linear combination:** $z = w \cdot x$
    
- **Activation (e.g., Sigmoid):** $a = \sigma(z)$
    
- **Target:** $y$
    
- **Loss (MSE):** $L = \frac{1}{2}(a - y)^2$
    

**Goal:** Find $\frac{\partial L}{\partial w}$ to update the weight $w$.

### Step 1: The Local Gradients (Forward Pass)

During the forward pass, we cache the "local gradients" at each node in our computational graph:

1. $\frac{\partial L}{\partial a} = (a - y)$
    
2. $\frac{\partial a}{\partial z} = \sigma'(z) = \sigma(z)(1 - \sigma(z))$
    
3. $\frac{\partial z}{\partial w} = x$
    

### Step 2: Multiplying Backwards (Backward Pass)

We chain these local gradients together from the output back to the weight:

$$\frac{\partial L}{\partial w} = \frac{\partial L}{\partial a} \cdot \frac{\partial a}{\partial z} \cdot \frac{\partial z}{\partial w}$$

Substituting the local gradients we found:

$$\frac{\partial L}{\partial w} = (a - y) \cdot (\sigma(z)(1 - \sigma(z))) \cdot x$$

This final value is the gradient. We use it to update the weight:

$$w_{new} = w_{old} - \alpha \frac{\partial L}{\partial w}$$

_(where $\alpha$ is the **Learning Rate**)_

## 4. Computational Graphs

Modern deep learning frameworks (like PyTorch or TensorFlow) don't make you calculate these derivatives by hand. They use **Computational Graphs**.

- A computational graph represents a mathematical expression as a directed acyclic graph (DAG).
    
- **Nodes:** Represent operations (e.g., addition, matrix multiplication, activation functions).
    
- **Edges:** Represent the data (tensors) flowing between operations.
    

By building this graph during the forward pass, the framework automatically knows exactly how to apply the chain rule backwards through every node to get the gradients for all weights simultaneously.

## 5. Potential Issues

- **Vanishing Gradients**: n deep networks, multiplying many small derivatives (like the derivative of the Sigmoid function, which is max 0.25) can cause the gradient to shrink to near zero by the time it reaches early layers. The network stops learning. _Solution: Use ReLU activations._
    
- **Exploding Gradients:** The opposite problem. Multiplying large derivatives can cause gradients to grow out of control, making the training unstable. _Solution: Gradient clipping, Batch Normalization._