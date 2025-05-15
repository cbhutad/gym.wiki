# Approach
<!-- Describe your approach to solving the problem. -->

```
function removeElement(nums, val):
    size = length of nums
    count = 0          // to track number of valid elements
    i = 0              // pointer from start
    j = size - 1       // pointer from end
    flag = false       // to check if replacement occurred

    while i <= j:
        flag = false

        if nums[i] == val:
            while j > i:
                if nums[j] != val:
                    nums[i] = nums[j]
                    nums[j] = val
                    flag = true
                    j = j - 1
                    break
                else:
                    j = j - 1

            if i == j and not flag:
                count = count - 1  // handles final val element

        count = count + 1
        i = i + 1

    return count
```

# Complexity
Time complexity:
<!-- Add your time complexity here, e.g. $$O(n)$$ -->
Worst Case:
- Outer while (i <= j) loop runs O(n) times.
- Inner while (j > i) may run O(n) times in total across all iterations, since j moves leftward and each element is only visited once.

Space complexity:
<!-- Add your space complexity here, e.g. $$O(n)$$ -->
O(1)

# Code
[Solution](https://github.com/cbhutad/gym/blob/main/programming_problems/leetcode/top_150/remove_element.cpp)