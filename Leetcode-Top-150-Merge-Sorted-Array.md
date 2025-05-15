# Approach
<!-- Describe your approach to solving the problem. -->

```
function merge(nums1, m, nums2, n):
    idx1 = m - 1          // Set idx1 to the last valid index of nums1
    idx2 = n - 1          // Set idx2 to the last index of nums2
    index = m + n - 1     // Set the index to the last position of nums1

// Merge the elements from the end of nums1 and nums2
while idx1 >= 0 AND idx2 >= 0:
    if nums1[idx1] >= nums2[idx2]:
        nums1[index] = nums1[idx1]  // Place the larger element at the correct position
        idx1--  // Move the pointer in nums1
    else:
        nums1[index] = nums2[idx2]  // Place the larger element at the correct position
        idx2--  // Move the pointer in nums2
    index--  // Move the index of the merged array backwards

// If there are any remaining elements in nums1
while idx1 >= 0:
    nums1[index] = nums1[idx1]  // Copy the remaining elements from nums1
    idx1--  // Move the pointer in nums1
    index--  // Move the index of the merged array backwards

// If there are any remaining elements in nums2
while idx2 >= 0:
    nums1[index] = nums2[idx2]  // Copy the remaining elements from nums2
    idx2--  // Move the pointer in nums2
    index--  // Move the index of the merged array backwards
```

# Complexity
- Time complexity:
<!-- Add your time complexity here, e.g. $$O(n)$$ -->
O(m+n)

- Space complexity:
<!-- Add your space complexity here, e.g. $$O(n)$$ -->
O(1)

# Code
[Solution](https://github.com/cbhutad/gym/blob/main/programming_problems/leetcode/top_150/merge_sorted_arrays.cpp)