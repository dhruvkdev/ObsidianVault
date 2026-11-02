Naive Bayes is a probabilistic classifier based on Bayes' Theorem, relying on the strong assumption that features are conditionally independent given the class.

## Core Mathematics

**Bayes' Theorem** defines the posterior probability of class $y$ given feature vector $X = (x_1, x_2, \dots, x_n)$:

$$P(y \vert{} X) = \frac{P(X \vert{} y) P(y)}{P(X)}$$

**The "Naive" Assumption:**

The algorithm assumes conditional independence of every feature $x_i$ given class $y$:

$$P(X \vert{} y) = \prod_{i=1}^{n} P(x_i \vert{} y)$$

Substituting this into Bayes' Theorem yields the proportional relationship:

$$P(y \vert{} x_1, \dots, x_n) \propto P(y) \prod_{i=1}^{n} P(x_i \vert{} y)$$

## The Decision Rule (MAP)

To classify a new observation, the algorithm uses the **Maximum A Posteriori (MAP)** decision rule. Since the evidence $P(X)$ is constant across all classes, it is dropped:

$$\hat{y} = \arg\max_{y} \left( P(y) \prod_{i=1}^{n} P(x_i \vert{} y) \right)$$

_Note: To prevent numerical underflow with small probabilities, implementation is typically done in log-space:_

$$\hat{y} = \arg\max_{y} \left( \log P(y) + \sum_{i=1}^{n} \log P(x_i \vert{} y) \right)$$

## Common Event Models (Distributions)

The calculation of the likelihood $P(x_i \vert{} y)$ depends on the data type:

### 1. Gaussian Naive Bayes (Continuous Data)

Assumes features follow a normal distribution. Let $\mu_y$ be the mean and $\sigma_y^2$ be the variance of feature $x_i$ for class $y$:

$$P(x_i \vert{} y) = \frac{1}{\sqrt{2\pi\sigma_y^2}} \exp\left(-\frac{(x_i - \mu_y)^2}{2\sigma_y^2}\right)$$

### 2. Multinomial Naive Bayes (Count Data)

Used for discrete counts (e.g., word frequencies). The likelihood of feature $x_i$ is its relative frequency in class $y$. To handle unseen features, **Laplace (Additive) Smoothing** parameter $\alpha$ is applied:

$$P(x_i \vert{} y) = \frac{N_{yi} + \alpha}{N_y + \alpha n}$$

- $N_{yi}$: Count of feature $x_i$ in class $y$.
    
- $N_y$: Total count of all features in class $y$.
    
- $n$: Total number of distinct features.
    
- $\alpha$: Smoothing prior ($\alpha=1$ for Laplace).
    

### 3. Bernoulli Naive Bayes (Binary Data)

Used when features are boolean variables ($x_i \in \{0, 1\}$).

$$P(x_i \vert{} y) = P(i \vert{} y)^{x_i} (1 - P(i \vert{} y))^{(1 - x_i)}$$

