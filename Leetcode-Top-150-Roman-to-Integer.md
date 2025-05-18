# Approach
<!-- Describe your approach to solving the problem. -->

```
function romanToInt(s):
    index ← 0
    value ← 0

    while index < length of s:
        if s[index] == 'I':
            if next character exists and s[index+1] == 'V':
                value += 4
                index += 2
            else if next character exists and s[index+1] == 'X':
                value += 9
                index += 2
            else:
                value += 1
                index += 1

        else if s[index] == 'V':
            value += 5
            index += 1

        else if s[index] == 'X':
            if next character exists and s[index+1] == 'L':
                value += 40
                index += 2
            else if next character exists and s[index+1] == 'C':
                value += 90
                index += 2
            else:
                value += 10
                index += 1

        else if s[index] == 'L':
            value += 50
            index += 1

        else if s[index] == 'C':
            if next character exists and s[index+1] == 'D':
                value += 400
                index += 2
            else if next character exists and s[index+1] == 'M':
                value += 900
                index += 2
            else:
                value += 100
                index += 1

        else if s[index] == 'D':
            value += 500
            index += 1

        else if s[index] == 'M':
            value += 1000
            index += 1

    return value

```

# Complexity
- Time complexity:
<!-- Add your time complexity here, e.g. $$O(n)$$ -->
O(n)

- Space complexity:
<!-- Add your space complexity here, e.g. $$O(n)$$ -->
O(1)

# Code
[Solution](https://github.com/cbhutad/gym/blob/main/programming_problems/leetcode/top_150/roman_to_integer.cpp)