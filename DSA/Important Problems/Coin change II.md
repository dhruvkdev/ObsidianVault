# Problem

Given:
- `coins[]`
- `amount`

Find the **number of distinct combinations** to make the amount.

- Each coin can be used **unlimited times**.
- Order **does not matter**.
- Return answer modulo **1e9+7**.

Example:

```
coins = [1,2,5]
amount = 5

Answer = 4

Combinations:
5
2+2+1
2+1+1+1
1+1+1+1+1
```

# DP State

### State

```
dp[j]
```

= Number of ways to make amount `j`
using coins processed so far.

---

# Transition

For every coin,

Two choices:

## Don't Take

Already computed from previous coins.

```
noTake = dp[j]
```

---

## Take

Since coin is unlimited,

after taking current coin,
we can still take it again.

Therefore:

```
take = ndp[j - coin]
```

Notice:

Not

```
dp[j - coin]
```

because that would prevent multiple usage.

This is the key observation.

---

Transition:

```
ndp[j] = noTake + take
```

---

# Why `ndp` instead of `dp`?

Suppose current coin = 2

To compute amount 8:

```
8
↓
take 2

Need ways for 6
```

Ways for 6 should already include using coin 2 multiple times.

That value is inside

```
ndp[6]
```

NOT

```
dp[6]
```

because `dp` only represents previous coins.

So:

```
take = ndp[j - coin]
```

This is what makes it **Unbounded Knapsack**.

---

# Base Case

Using only first coin:

Example:

```
coin = 3
```

Amounts:

```
0 1 2 3 4 5 6 7 8 9
```

Possible:

```
0 ✓
3 ✓
6 ✓
9 ✓
```

Initialize:

```cpp
for(int i=0;i<=amount;i++)
{
    if(i % coins[0] == 0)
        dp[i]=1;
}
```

Meaning:

There is exactly one way to make multiples of the first coin.

---

# Code Walkthrough

Initialization

```cpp
vector<int> dp(amount+1,0);

for(int i=0;i<=amount;i++)
{
    if(i%coins[0]==0)
        dp[i]=1;
}
```

---

For every remaining coin

```cpp
for(int i=1;i<n;i++)
```

Copy previous row

```cpp
vector<int> ndp = dp;
```

---

Process every amount

```cpp
for(int j=0;j<=amount;j++)
```

Don't take

```cpp
int noTake = dp[j];
```

Take

```cpp
int take = 0;

if(coins[i] <= j)
    take = ndp[j-coins[i]];
```

Store

```cpp
ndp[j] = (take + noTake)%mod;
```

Move to next row

```cpp
dp = ndp;
```

Return

```cpp
dp[amount]
```

---

# Why order is NOT counted?

We iterate

```
Coin
    Amount
```

NOT

```
Amount
    Coin
```

Because once a coin is processed,
we never go back to previous coins.

Thus

```
1+2
```

and

```
2+1
```

are counted only once.

---

# Complexity

Time

```
O(n × amount)
```

Space

```
O(amount)
```

---

# Similar Problems

- Coin Change I (Minimum Coins)
- Rod Cutting
- Unbounded Knapsack
- Perfect Sum (Count Subsets)
- Target Sum (Counting DP)

---

# Revision Notes (Most Important)

### 1. Identify the pattern

- Unlimited usage
- Count ways
- Order doesn't matter

→ **Unbounded Knapsack**

---

### 2. DP Meaning

```
dp[j]

= ways to make amount j
using processed coins
```

---

### 3. Transition

```
noTake = dp[j]

take = ndp[j-coin]

ndp[j] = take + noTake
```

---

### 4. Biggest Interview Trap

For **unbounded** problems:

```
take = current row
```

For **0/1 Knapsack**:

```
take = previous row
```

Remember:

```
Unlimited usage
↓

Current Row

0/1 usage
↓

Previous Row
```

---

### 5. Base Case

Only first coin:

```
Multiples of first coin
↓

Exactly one way
```

---

# Memory Trick

Think of each coin as "unlocking" new ways.

- **Don't take** → keep old combinations.
- **Take** → extend combinations already built using the current coin.

**Rule of thumb:**
- **Unlimited use** → stay in the **current row (`ndp`)**.
- **Single use (0/1)** → move to the **previous row (`dp`)**.
