# Approach
<!-- Describe your approach to solving the problem. -->

```
Function lengthOfLastWord(s: string) -> integer
    Initialize count = 0

    For i from length(s) - 1 down to 0:
        If s[i] is a space and count is 0:
            Continue  // Skip trailing spaces
        Else if s[i] is a space:
            Break  // End of the last word
        Else:
            Increment count by 1

    Return count
```

# Complexity
- Time complexity:
<!-- Add your time complexity here, e.g. $$O(n)$$ -->
O(n)

- Space complexity:
<!-- Add your space complexity here, e.g. $$O(n)$$ -->
O(1)

# Code
[Solution](https://github.com/cbhutad/gym/blob/main/programming_problems/leetcode/top_150/length_of_last_word.cpp)