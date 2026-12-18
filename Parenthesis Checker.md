## 01. Parenthesis Checker

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/parenthesis-checker2744/1?source=gfg-160-problems)

### Problem Description

**Task:** Given a string s, composed of different combinations of '(' , ')', '{', '}', '[', ']'. Determine whether the Expression is balanced or not.An expression is balanced if:Each opening bracket has a corresponding closing bracket of the same type.Opening brackets must be closed in the correct order.Examples :Input: s = "[{()}]"

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** All the brackets are well-formed.Input: s = "([]"Output: falseExplanation: The expression is not balanced as there is a missing ')' at the end.Input: s = "([{]})"Output: falseExplanation: The expression is not balanced as there is a closing ']' before the closing '}'.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-18 08:46:21
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public boolean isBalanced(String s) {
        Deque<Character> stack = new ArrayDeque<>();
        
        for(char c :s.toCharArray()){
            if(c == '(' || c=='{' || c== '['){
                stack.push(c);
            }
            else{
                if(stack.isEmpty()) return false;
                char top = stack.pop();
                
                if(c==')' && top != '(') return false;
                if(c=='}' && top != '{') return false;
                if(c==']' && top != '[') return false;
                
            }
        }
        return stack.isEmpty();
    }
}
```

*Generated on: 18/12/2026, 08:47:11*