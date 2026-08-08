Using intuition to design new features, by transforming or combining different original features.

**Feature engineering** is the process of using existing features to create **new, more useful features** for a machine learning model.

> **Key idea:** Instead of only changing the values of features, we can change **how we represent the data** to make the model work better.

---

## Why Feature Engineering?

Sometimes the original features do not provide the model with the most useful representation of the problem.

For example, suppose we want to predict the price of a house using:

- Size
    
- Bedrooms
    
- Floors
    
- Age
    

We could create a new feature that combines some of this information.

For example:

$$  
x_5 = \text{size} \times \text{floors}  
$$

This new feature could help the model capture information that the original features do not represent as effectively.

---

## Example: Housing Prices

Suppose we have:

$$  
x_1 = \text{size}  
$$

$$  
x_2 = \text{number of bedrooms}  
$$

$$  
x_3 = \text{number of floors}  
$$

$$  
x_4 = \text{age}  
$$

We can create new features:

$$  
x_5 = x_1 \times x_3  
$$

or

$$  
x_5 = \frac{x_1}{x_2}  
$$

For example, `size / bedrooms` could represent the **average living space per bedroom**.

---

## Feature Engineering + Linear Regression

A standard linear regression model looks like:

# $$  
f_{\mathbf{w},b}(\mathbf{x})

w_1x_1+w_2x_2+\cdots+w_nx_n+b  
$$

After feature engineering, we can add new features:

# $$  
f_{\mathbf{w},b}(\mathbf{x})

w_1x_1+w_2x_2+\cdots+w_nx_n+w_{n+1}x_{n+1}+b  
$$

The model is still **linear in its parameters**, even if the new features are combinations of the original features.

---

## Polynomial Features

Feature engineering can also be used to create polynomial features.

For example, if:

$$  
x_1 = \text{size}  
$$

we could create:

$$  
x_2 = x_1^2  
$$

and use:

# $$  
f_{w,b}(x)

w_1x+w_2x^2+b  
$$

This allows a linear regression model to represent a **curved relationship**.

We can also create:

$$  
x^3,\quad x^4,\quad \ldots  
$$

---

## Feature Engineering vs Feature Scaling

These are different concepts:

### Feature Engineering

Creates **new features** from existing data.

$$  
x_3 = x_1x_2  
$$

### Feature Scaling

Changes the **scale** of an existing feature.

# $$  
x_{\text{scaled}}

\frac{x-\mu}{\sigma}  
$$

A typical workflow is:

**Raw data → Feature engineering → Feature scaling → Model training**

---

## Important Considerations

Good engineered features should:

- Have a meaningful relationship with the target.
    
- Provide useful information to the model.
    
- Avoid unnecessary complexity.
    
- Be calculated consistently for both training and new data.
    

Too many engineered features can lead to **overfitting** and make the model unnecessarily complicated.

---

> **Key takeaway:**  
> **Feature engineering = creating better input features from the available data so the model can learn the underlying relationship more effectively.**