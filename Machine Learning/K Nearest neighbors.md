**K-Nearest Neighbors (KNN)** is a simple, supervised machine learning algorithm used for both classification and regression tasks. It operates on the principle that similar data points exist in close proximity to each other.

It is characterized as a **non-parametric** and **lazy learning** algorithm:

- **Non-parametric:** It makes no explicit assumptions about the functional form or distribution of the underlying data.
    
- **Lazy learning (Instance-based):** There is no explicit "training" phase. The model simply stores the entire training dataset in memory and defers all computation until a prediction is requested.
    

## How the Algorithm Works

When making a prediction for a new, unseen query point, the algorithm follows these steps:

1. **Choose the number of neighbors ($K$):** Select an integer value for $K$.
    
2. **Calculate distance:** Compute the distance between the query point and every single point in the stored training dataset.
    
3. **Find nearest neighbors:** Sort the calculated distances in ascending order and select the top $K$ points (the closest neighbors).
    
4. **Aggregate the prediction:**
    
    - **For Classification:** The algorithm takes a majority vote. The query point is assigned to the class that is most frequent among its $K$ nearest neighbors.
        
    - **For Regression:** The algorithm calculates the mean (or median) of the continuous target values of the $K$ nearest neighbors.
        

## Common Distance Metrics

Because KNN relies entirely on calculating "closeness," the choice of distance metric is critical.

- **Euclidean Distance (L2 Norm):** The straight-line distance between two points. Most common for continuous, real-valued variables.
    
    $$d(x, y) = \sqrt{\sum_{i=1}^{n} (x_i - y_i)^2}$$
    
- **Manhattan Distance (L1 Norm):** The sum of absolute differences across all dimensions (like navigating a city grid). Useful for high-dimensional data.
    
    $$d(x, y) = \sum_{i=1}^{n} \vert{}x_i - y_i\vert{}$$
    
- **Minkowski Distance:** A generalized metric that includes Euclidean and Manhattan as special cases based on a parameter $p$.
    
    $$d(x, y) = \left( \sum_{i=1}^{n} \vert{}x_i - y_i\vert{}^p \right)^{\frac{1}{p}}$$
    

## Choosing the Right '$K$' Value

Selecting the optimal $K$ is a classic bias-variance tradeoff problem. $K$ is typically chosen via **cross-validation** (e.g., trying $K=1$ through $K=20$ and picking the one with the lowest validation error).

- **Small $K$ (e.g., $K=1$):** Low bias, high variance. The model is highly sensitive to noise in the data, leading to **overfitting**. Decision boundaries will be highly jagged.
    
- **Large $K$:** High bias, low variance. The model smooths over local variations, which can lead to **underfitting**. If $K$ is too large, classes with more samples will overwhelm the voting process.
    
- **Rule of Thumb:** $K = \sqrt{N}$ (where $N$ is the number of samples) is a common starting point.
    
- **Tie-breaking:** In binary classification, it is best practice to choose an **odd number** for $K$ to prevent tied votes.
    

## Pros and Cons

**Advantages:**

- Extremely simple to understand and implement.
    
- No mathematical assumptions about data distribution.
    
- Naturally handles multi-class classification out of the box.
    
- The model adapts naturally as new training data is added.
    

**Disadvantages:**

- **Computationally Expensive at Test Time:** Because it's a lazy learner, predicting a single new point requires calculating the distance to _every_ point in the training set ($O(Nd)$ time complexity).
    
- **High Memory Footprint:** Requires keeping the entire dataset in RAM.
    
- **Curse of Dimensionality:** In high-dimensional spaces, the concept of Euclidean distance breaks down (all points appear almost equidistant).
    
- **Sensitive to Imbalanced Data:** A frequent class can dominate the neighborhood of a query point simply because it has more instances overall.
    

## Data Preparation Best Practices

- **Feature Scaling (Crucial):** Because KNN relies on distance, features on larger scales (e.g., income in thousands) will mathematically dominate features on smaller scales (e.g., age in decades). You **must** normalize (Min-Max scaling) or standardize (Z-score) your data before applying KNN.
    
- **Dimensionality Reduction:** Use techniques like [[PCA]] or feature selection to drop irrelevant features, mitigating the curse of dimensionality and speeding up inference.
    
- **Missing Value Handling:** KNN cannot compute distances with missing variables. Imputation or row dropping is required prior to execution.
## Implementation with Scikit-Learn

This example uses the classic Iris dataset to demonstrate a standard KNN classification pipeline, including the crucial feature scaling step.

```python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import accuracy_score

# 1. Load the dataset
data = load_iris()
X = data.data
y = data.target

# 2. Split the data into training and testing sets
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

# 3. Feature Scaling (CRITICAL for KNN)
# We fit the scaler only on the training data to prevent data leakage, 
# then transform both the training and test sets.
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# 4. Initialize and Train the KNN Model
# n_neighbors is your 'K' value. 
# p=2 uses Euclidean distance (p=1 would be Manhattan).
knn = KNeighborsClassifier(n_neighbors=5, metric='minkowski', p=2)
knn.fit(X_train_scaled, y_train)

# 5. Make predictions on the test set
y_pred = knn.predict(X_test_scaled)

# 6. Evaluate the model
accuracy = accuracy_score(y_test, y_pred)
print(f"Model Accuracy: {accuracy:.2f}")
```

### Key Scikit-Learn Parameters

- `n_neighbors`: The $K$ value (default is 5).
    
- `weights`:
    
    - `'uniform'` (default): All points in the neighborhood are weighted equally.
        
    - `'distance'`: Closer neighbors have a greater influence than neighbors further away.
        
- `metric`: The distance metric to use (default is `'minkowski'`).
    
- `p`: Power parameter for the Minkowski metric. $p=1$ is Manhattan, $p=2$ is Euclidean.