### ReLU (Rectified Linear Unit)
g(z) = max(0, z)

![[Pasted image 20260906161021.png]]

#### For Output Layer
If working on a binary classification problem, use sigmoid function.
If working on a regression problem, where values can be positive as well as negative, use Linear activation function
If working on a regression problem, where values can never be negative, use ReLU.

#### For Hidden Layers
Use ReLU for the hidden layers almost always, only use sigmoid when we need to do binary classification problem.
![[Pasted image 20260906161604.png]]

![[Pasted image 20260906161649.png]]

## Why do we even need activation functions?
Because otherwise, neural network will be no other than a simple linear regression.
![[Pasted image 20260906161954.png]]

![[Pasted image 20260906162036.png]]

