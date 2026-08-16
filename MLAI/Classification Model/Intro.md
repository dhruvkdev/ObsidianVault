Classification in supervised machine learning, focusing on binary classification where the output variable can take only two possible values.

Examples of classification problems are things like: identifying email as Spam or Not Spam or determining if a tumor is malignant or benign. In particular, these are examples of _binary_ classification where there are two possible outcomes. Outcomes can be described in pairs of 'positive'/'negative' such as 'yes'/'no, 'true'/'false' or '1'/'0'.

### Classification and Binary Classification

- Classification predicts discrete categories rather than continuous values, unlike regression.
- Binary classification involves two classes, often labeled as 0 or 1, false or true, negative or positive.

### Limitations of Linear Regression for Classification
- Linear regression predicts continuous values and is not well-suited for classification tasks.
- Using linear regression for classification can lead to poor decision boundaries that shift undesirably when new data points are added.
![[Pasted image 20260816155504.png]]

#### Introduction to Logistic Regression
- Logistic regression is a popular algorithm designed specifically for binary classification.
- It outputs values between 0 and 1, representing probabilities, which helps avoid the issues seen with linear regression in classification.