# Optimized Approach
``` c++
class Solution {
public:
    string longestCommonPrefix(vector<string>& strs) {
        if (strs.empty()) return "";

        for (int i = 0; i < strs[0].size(); i++) {
            char c = strs[0][i];
            for (int j = 1; j < strs.size(); j++) {
                if (i >= strs[j].size() || strs[j][i] != c) {
                    return strs[0].substr(0, i);
                }
            }
        }
        return strs[0];  // All characters matched
    }
};

```

- Time Complexity
    - O(n * m)
    - n = number of strings
    - m = length of the shortest string (worst-case)

- Space Complexity
    - O(1) (excluding output)


# My Approach
<!-- Describe your approach to solving the problem. -->

```
function longestCommonPrefix(strs):
    i = 0
    flag = false

    // Outer loop: check each character position
    while i < length of strs[0]:
        for j from 1 to length of strs - 1:
            // If current string is shorter or mismatch found
            if i >= length of strs[j] OR strs[0][i] ≠ strs[j][i]:
                flag = true
                break
        if flag:
            break
        i += 1

    // Build result prefix from strs[0][0...i-1]
    result = ""
    for k from 0 to i - 1:
        result += strs[0][k]

    return result

```

# Complexity
- Time complexity:
<!-- Add your time complexity here, e.g. $$O(n)$$ -->
Let n be the number of strings and m be the length of the shortest string.
Worst case: all characters of the shortest string match → every character is compared with all strings.
O(m * n)

- Space complexity:
<!-- Add your space complexity here, e.g. $$O(n)$$ -->
Only a few variables and a result string that holds at most m characters.
Space Complexity: O(m) (for the result string)

# Code
[Solution](https://github.com/cbhutad/gym/blob/main/programming_problems/leetcode/top_150/longest_common_prefix.cpp)