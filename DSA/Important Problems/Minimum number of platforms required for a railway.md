[TUF+](https://takeuforward.org/plus/dsa/problems/minimum-number-of-platforms-required-for-a-railway?subject=dsa&approach=optimal-approach)
Given the arrival and departure times of all trains reaching a particular railway station, determine the **minimum** number of platforms required so that no train is kept waiting. Consider all trains arrive and depart on the same day.

In any particular instance, the same platform cannot be used for both the departure of one train and the arrival of another train, necessitating the use of different platforms in such cases.

**Note:** Time intervals are in the minutes , **Leading zeros for minutes less than 1000 are optional (e.g., 0900 is the same as 900).**

### My idea
This is a very standard [[Greedy]] Problem.
My idea was to use priority queue to find the station with earliest departure time so that I can use that station to park my new train. 

```cpp[]
class Solution{
    public:
    int findPlatform(vector<int>& Arrival, vector<int>& Departure){
        //your code goes here
        int n = Arrival.size();
        priority_queue<int, vector<int>, greater<int>>pq;
        vector<vector<int>>schedule;
        schedule.reserve(n);
        for(int i=0; i<n; i++){
            schedule.push_back({Arrival[i], Departure[i]});
        }
        sort(schedule.begin(), schedule.end(), [](vector<int>& a, vector<int>& b){
            if(a[0] == b[0])return a[1] < b[1];
            return a[0] < b[0];
        });
        pq.push(schedule[0][1]);
        for(int i=1; i<n; i++){
            int curr = pq.top(); pq.pop();
            if(curr < schedule[i][0]){
                pq.push(schedule[i][1]);
            }else{
                pq.push(curr);
                pq.push(schedule[i][1]);
            }
        }
        return pq.size();
    }
};
```

This approach is actually just fine but there is a better approach which is a standard one.

## Standard Approach

[Striver TUF+](https://takeuforward.org/plus/dsa/problems/minimum-number-of-platforms-required-for-a-railway?subject=dsa&approach=optimal-approach&tab=editorial)

Start by sorting both the arrival and departure times. Once these times are sorted, it becomes much easier to keep track of the trains currently at the station. By moving through these sorted times, we can count how many trains have arrived but not yet departed at any given moment. The difference between the number of arrivals and departures at each point will tell us how many platforms are needed at that time. The highest number of platforms required during these times gives us the final answer.

```cpp[]
class Solution {
public:
//  To find number of platforms
    int findPlatform(vector<int>& Arrival, vector<int>& Departure) {
        int n = Arrival.size();
        
        // Sort both arrival and departure arrays
        sort(Arrival.begin(), Arrival.end());
        sort(Departure.begin(), Departure.end());

        int ans = 1;
        int count = 1;
        int i = 1, j = 0;
        
        // Iterate through the arrays
        while (i < n && j < n) {
            if (Arrival[i] <= Departure[j]) {
                // Increment count
                count++;
                i++;
            } else {
                // Decrement Count
                count--;
                j++;
            }
            // Find maximum
            ans = max(ans, count);
        }
        return ans;
    }
};
```
