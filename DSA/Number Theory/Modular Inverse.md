
## Fermat's Little Theorem

Used for finding Modular Multiplicative Inverse. 
A [modular multiplicative inverse](http://en.wikipedia.org/wiki/Modular_multiplicative_inverse) of an integer  $a$  is an integer  $x$  such that  $a \cdot x$  is congruent to  $1$  modular some modulus  $m$ . To write it in a formal way: we want to find an integer  $x$  so that 
$$ a \cdot x = 1 \space (mod \space m)$$

It can be proven that the modular inverse exists if and only if  $a$  and  $m$  are relatively prime (i.e.  $\gcd(a, m) = 1$ ).

### Fermat's Theorem

>Modular Inverse of $a$ mod $m$ is $a^{m-2}$  mod $m$ , where $m$ is a prime number.


## Finding the modular inverse for prime moduli using Euclidean Division

Given a prime modulus  $m > a$  (or we can apply modulo to make it smaller in 1 step), according to [Euclidean Division](https://en.wikipedia.org/wiki/Euclidean_division)

 $$m = k \cdot a + r$$ 

where  $k = \left\lfloor \frac{m}{a} \right\rfloor$  and  $r = m \bmod a$ , then

 $$ \begin{align*} & \implies & 0 & \equiv k \cdot a + r & \mod m \\ & \iff & r & \equiv -k \cdot a & \mod m \\ & \iff & r \cdot a^{-1} & \equiv -k & \mod m \\ & \iff & a^{-1} & \equiv -k \cdot r^{-1} & \mod m \end{align*} $$ 

Note that this reasoning does not hold if  $m$  is not prime, since the existence of  $a^{-1}$  does not imply the existence of  $r^{-1}$  in the general case. To see this, lets try to calculate  $5^{-1}$  modulo  $12$  with the above formula. We would like to arrive at  $5$ , since  $5 \cdot 5 \equiv 1 \bmod 12$ . However,  $12 = 2 \cdot 5 + 2$ , and we have  $k=2$  and  $r=2$ , with  $2$  being not invertible modulo  $12$ .

If the modulus is prime however, all  $a$  with  $0 < a < m$  are invertible modulo  $m$ , and we can have the following recursive function (in C++) for computing the modular inverse for number  $a$  with respect to  $m$.

```
int inv(int a) {
  return a <= 1 ? a : m - (long long)(m/a) * inv(m % a) % m;
}
```

Applying this formula, we can also precompute the modular inverse for every number in the range  $[1, m-1]$  in  $O(m)$ .

```
inv[1] = 1;
for(int a = 2; a < m; ++a)
    inv[a] = m - (long long)(m/a) * inv[m%a] % m;
```
