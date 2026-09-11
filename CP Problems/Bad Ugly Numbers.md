![[Pasted image 20260911193727.png]]

[Codeforces](https://codeforces.com/group/3Yfvg96Ezo/contest/314171/problem/T)

## Initial Idea:
My initial idea was put (n - 1)'s 5's in the beginning and a 7 in the end, and it should not be divisible by 5 as the last number is 7, and I thought that it should pass. 
BUT BUT BUT..
It is not very hard to doubt that a bunch of 5's and 7 will never be divisible by 7, and by some manual checking I found a number divisible by 7 (5555557).

### Observation
We can see that the number before 7 is something like $5 \cdot 11 \dots 1$, which sum of powers of 10 % 7. Also, I know that every number must form a cycle when done power i % x, where i can be from 0 to x+1. Within x+1, it will always form a cycle because of pigeonhole principle.
So, I got:
10^0 % 7 = 1
10^1 % 7 = 3
10^2 % 7 = 2
10^ 3 % 7 = 6
10^4 % 7 = 4
10^5 % 7 = 5
10^6 % 7 = 1
.
.
.

Hence, we get the cycle of length 6. Now, I suspected that if we take any higher terms, the modulo numbers are going to repeat only, so It'll be something like the sum of bunch of 1, 3, 2, 6, 4, 5 and maybe a few other numbers, any the problem with seven is that the sum of these numbers (1 + 3 + 2 + 6 + 4 + 5) = 21. Hence, whenever we take the number such that the full cycle is taken, we'll get a WA.

Now, I checked the same thing for 8.

1 1
10 2
100 4
1000 0
10000 0
100000 0
1000000 0
10000000 0
100000000 0


Here, we get the cycle of length 1, and the sum of numbers can be 1 or 3 or 7, and hence it can never be divisible to 8. So taking 8 is the correct solution here.

```cpp
void solve() {
    int n;
    cin>>n;
    if(n == 1)cout<<-1<<"\n";
    else{
        for(int i = 0; i < n-1; i++)cout<<5;
        cout<<8<<"\n";
    }
}
```

