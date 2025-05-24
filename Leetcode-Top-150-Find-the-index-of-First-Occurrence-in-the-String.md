# Approach
<!-- Describe your approach to solving the problem. -->

```
find method from string class (for c++). If you forget the method below is how indexOf internally is implemented in java

function indexOf(source, target):
    sourceCount ← length of source
    targetCount ← length of target

    // Edge case: empty target string
    if targetCount == 0:
        return 0

    // If target is longer than source, no match possible
    if targetCount > sourceCount:
        return -1

    // Try all starting positions in source where target can fully fit
    for i from 0 to (sourceCount - targetCount):
        j ← 0

        // Compare characters of source and target
        while j < targetCount AND source[i + j] == target[j]:
            j ← j + 1

        // If full match found
        if j == targetCount:
            return i

    // No match found
    return -1

```

# Complexity
- Time complexity:
<!-- Add your time complexity here, e.g. $$O(n)$$ -->
    - O(n * m)
    - n is length of source
    - m is length of target

- Space complexity:
<!-- Add your space complexity here, e.g. $$O(n)$$ -->
    - O(1)

# Code
[Solution](https://github.com/cbhutad/gym/blob/main/programming_problems/leetcode/top_150/find_the_index_of_first_occurrence_in_the_string.cpp)