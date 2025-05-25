# My Approach
<!-- Describe your approach to solving the problem. -->

```
function rotate(nums, k):
    k = k mod length(nums)
    
    reverse(nums, 0, length(nums) - 1)      // Step 1: reverse the whole array
    reverse(nums, 0, k - 1)                 // Step 2: reverse the first k elements
    reverse(nums, k, length(nums) - 1)      // Step 3: reverse the remaining elements

function reverse(nums, start, end):
    while start < end:
        swap nums[start] and nums[end]
        start = start + 1
        end = end - 1

```

# Complexity
- Time complexity:
<!-- Add your time complexity here, e.g. $$O(n)$$ -->
    - Each call to reverse is O(n) in the worst case, where n is the size of the subarray.
    - You perform 3 reverse operations:
        - One over the entire array → O(n)
        - One over the first k elements → O(k)
        - One over the remaining n-k elements → O(n-k). total is O(n)

- Space complexity:
<!-- Add your space complexity here, e.g. $$O(n)$$ -->
O(1)

# Code
[Solution](https://github.com/cbhutad/gym/blob/main/programming_problems/leetcode/top_150/rotate_array.cpp)