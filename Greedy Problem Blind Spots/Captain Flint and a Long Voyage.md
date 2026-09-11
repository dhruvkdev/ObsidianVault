
![[Pasted image 20260911115102.png]]


### My solution idea:
 since 8 and 9 are the only single digit numbers with 4 bits, it's always better to choose among them, 9 will result in bigger number so we'll choose it, we'll choose 8 in case if we have to delete <= 3 bits from the last, and choose 0 in case if we have to delete all 4 bits, which makes sense, right??
 
 WRONG!

#### Blind Spot:
How the hell is 0 contributing 4 bits??
It will be always 8 (minimum) which will contribute 4 bit. Hence, we cannot have 4 bits for 0. These are some real blind spots.

```cpp
void solve() {
    int n;
    cin>>n;
    int x = n / 4;
    int y = (n % 4 ? 1 : 0);
    for(int i = 0; i < n - x - y; i++)cout<<9;
    for(int i = 0; i < y; i++)cout<<8;
    for(int i = 0; i < x; i++)cout<<8;
    cout<<"\n";
}
```