# Approach
<!-- Describe your approach to solving the problem. -->

```
Function removeDuplicates(nums: list of integers) -> integer:
    count = 1
    prevIndex = 0
    newIndex = 1
    n = length of nums

    While newIndex < n:
        If nums[newIndex] != nums[newIndex - 1]:
            count += 1
            If newIndex - 1 != prevIndex:
                nums[prevIndex + 1] = nums[newIndex]
            prevIndex += 1
        newIndex += 1

    Return count

```

# Complexity
Time complexity:
<!-- Add your time complexity here, e.g. $$O(n)$$ -->
Worst Case:
- The function iterates over the array exactly once.
- Each operation inside the loop (comparison and assignment) is constant time.

O(n)

Space complexity:
<!-- Add your space complexity here, e.g. $$O(n)$$ -->
O(1)

# Code
[Solution](https://github.com/cbhutad/gym/blob/main/programming_problems/leetcode/top_150/remove_duplicates_from_sorted_array.cpp)