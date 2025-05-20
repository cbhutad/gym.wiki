# My Approach
<!-- Describe your approach to solving the problem. -->

```
function removeDuplicates(nums):
    currentval = nums[0]
    total_count = 1
    count = 1

    for i from 1 to length(nums) - 1:
        if nums[i] == currentval:
            if count < 2:
                total_count += 1
            else:
                nums[i] = 10001  // mark as excess duplicate
            count += 1
        else:
            if count > 2:
                nums[i - 1] = 10001  // mark the last of the previous run as extra
            currentval = nums[i]
            total_count += 1
            count = 1

    sort(nums)
    return total_count

```

# Complexity
- Time complexity:
<!-- Add your time complexity here, e.g. $$O(n)$$ -->
    - Loop: O(n), where n is the size of nums.
    - Sort: O(n log n), since the entire array is sorted at the end.
    - Total: O(n log n) (dominated by sorting)

- Space complexity:
<!-- Add your space complexity here, e.g. $$O(n)$$ -->
O(1)

# Code
[Solution](https://github.com/cbhutad/gym/blob/main/programming_problems/leetcode/top_150/remove_duplicates_from_sorted_array_2.cpp)