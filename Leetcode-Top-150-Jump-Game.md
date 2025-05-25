# My Approach
<!-- Describe your approach to solving the problem. -->

```
function canJump(nums):
    if length(nums) == 1:
        return true

    lastReachableIndex = length(nums) - 1

    for currentIndex from (length(nums) - 2) down to 0:
        if nums[currentIndex] + currentIndex >= lastReachableIndex:
            lastReachableIndex = currentIndex

    if lastReachableIndex == 0:
        return true
    else:
        return false
```

# Complexity
- Time complexity:
<!-- Add your time complexity here, e.g. $$O(n)$$ -->
O(n)

- Space complexity:
<!-- Add your space complexity here, e.g. $$O(n)$$ -->
O(1)

# Code
[Solution](https://github.com/cbhutad/gym/blob/main/programming_problems/leetcode/top_150/jump_game.cpp)