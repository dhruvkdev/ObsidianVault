
Every time the sliding window moves, we manually check all the elements within that window and pick the maximum.

- Loop through the array from index 0 to (length - window size)
- For each iteration, extract the subarray of window size
- Scan through that subarray to find the maximum element
- Store the maximum in the result array
- After the loop ends, return the result array
(Hello)[this]


