Arrays can be created as 
```
arr = np.array([1, 2, 3])
```

Random arrays can be created as:
```
arr = np.random.randint(0, 101, 10)
print(arr)
```
This means `Create a random integer array of size 10, and values between 0-100`.

## Arrays in Range
`np.arange(start, stop, step)`
- `start` → starting value (default = 0)
- `stop` → ending value (**excluded**)
- `step` → increment/decrement (default = 1)

Code:
```
import numpy as np  
  
arr = np.arange(10)  
print(arr)
```

Output:
```
[0 1 2 3 4 5 6 7 8 9]
```

## Sorting a numpy array

If an arr is one dimensional, we can just use
```
np.sort(arr)
```

If it is a matrix, we can specify axis:
- `axis 0 = column`
- `axis 1 = row`
```
mat = np.array([[1, 2, 3], [4, 5, 6], [7, 4, 2]])
mat = np.sort(mat, axis=0)
print("Sorted 2D Array by column:\n",mat)
```

## Filter with mask

```
print("arr with values greater than 38:\n", arr[arr > 38])
```

Here, arr is a numpy array and arr > 38 is an expression which is evaluated as True or False.


### np.where()
np.where() returns the indices of the truly evaluated expression.

```
arr_where = np.where(arr > 38)
print("Array elements greater than 38 are:\n", arr[arr_where])
```

```
arr_where = np.where(arr > 38, True, False)
print(arr_where)
```
When the condition (arr > 38) is true, we put a True in the array, else False.
Output:
```
[False False False False True True True True True True]
```

### Array Combining
- `np.concatenate`
- `hstack: Adds Column`
- `vstack: Adds Row`
```
arr1 = np.array([1, 2, 3])
arr2 = np.array([5, 8, 6])
print("Concatenated Array: ", np.concatenate((arr1, arr2)))

Concatenated Array: [1 2 3 5 8 6]
```

```
arr1 = np.array([[1,2], [3,4]])
col = np.array([8,9])
print("Row Concatenation:\n", np.vstack((arr1, col))) # Make sure to give the arguments in the vstack as tuple.


Row Concatenation: [[1 2] [3 4] [8 9]]
```


### Array Deletion

This `np.delete(array, index position)` function returns the modified array.

```
arr1 = np.array([1,2,7,3,4,5])
dlt = np.delete(arr1, 2)
print(dlt)


[1 2 3 4 5]
```

