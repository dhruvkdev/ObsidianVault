![[Pasted image 20260911213058.png]]

## Solution Idea:
First, let us try to find the maximum possible value of $x \oplus y$. On the one hand, it cannot be greater than x+y; on the other hand, we can always obtain exactly s=x+y by decreasing x to 0.

Now we need to find the minimum number of operations to obtain this sum. We can use the following relation: $x \oplus y$ is equal to the difference between x OR y and x AND y, where OR and AND denote bitwise OR and bitwise AND, respectively.

To obtain the required sum, each bit of s must be present in the bitwise OR, but not in the bitwise AND. In other words, each bit of s must be set in exactly one of the numbers x and y.

Therefore, we need to find the number closest to x (but not exceeding x) that may contain only those bits that are equal to 1 in s. We can find this number by the following greedy algorithm: iterate over the bits of s from the most significant to the least significant and add them to the number we are trying to build, making sure that it does not become greater than x.

## Code:
```cpp
void solve() {
    int a, b;
    cin>>a>>b;
    int s = a+b;
    for(int d = (1 << 30); d >= 1; d >>= 1){
        if((s & d) && a >= d){
            a -= d;
        }
    }
    cout<<s<<" "<<a<<"\n";
}
```
