How to write a neural network using Tensorflow.
```python
x = np.array([[200.0, 17.0]])
layer_1 = Dense(units=3, activation = 'sigmoid') # Dense means new layer, and units = 3 means that there are 3 neurons in this layer.
a1 = layer_1(x)

layer_2 = Dense(units = 1, activation = 'sigmoid')
a2 = layer_2(a1)

if a2 >= 0.5:
	yhat = 1
else yhat = 0
```

![[Pasted image 20260827122537.png]]


## Tensorflow's Data Representation
![[Pasted image 20260827122950.png]]

By representing the data in terms of matrices is computationally efficient for Tensorflow.

![[Pasted image 20260827123404.png]]


### Simpler way to build a neural network in Tensorflow

![[Pasted image 20260827123707.png]]

