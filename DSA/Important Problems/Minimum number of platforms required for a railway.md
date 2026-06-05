[TUF+](https://takeuforward.org/plus/dsa/problems/minimum-number-of-platforms-required-for-a-railway?subject=dsa&approach=optimal-approach)
Given the arrival and departure times of all trains reaching a particular railway station, determine the **minimum** number of platforms required so that no train is kept waiting. Consider all trains arrive and depart on the same day.

In any particular instance, the same platform cannot be used for both the departure of one train and the arrival of another train, necessitating the use of different platforms in such cases.

**Note:** Time intervals are in the minutes , **Leading zeros for minutes less than 1000 are optional (e.g., 0900 is the same as 900).**

### My idea
My idea was to use priority queue to find the station with earliest departure time so that I can use that station to park my new train. 

```

```