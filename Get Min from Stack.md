## 01. Get Min from Stack

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/get-minimum-element-from-stack/1?source=gfg-160-problems)

### Problem Description

**Task:** My SubmissionsRefresh Time (IST)StatusMarksLangTest CasesCode2026-12-18 09:01:50Correct4java1125 / 1125View

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** Not found
- **Expected Auxiliary Space Complexity:** Not found

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-18 09:01:50
- **Status:** Correct
- **Marks:** 4

```java
class SpecialStack {
    Deque<Integer> stack;
     Deque<Integer> minstack;
    
    SpecialStack() {
      stack = new ArrayDeque<>();
      minstack = new ArrayDeque<>();
    }

    void push(int x) {
        stack.push(x);
        if(minstack.isEmpty() || x <= minstack.peek()){
            minstack.push(x);
        }
    }

    void pop() {
       int removed = stack.pop();
       if(removed == minstack.peek()){
           minstack.pop();
       }
    }

    int peek() {
        return stack.isEmpty() ? -1:stack.peek();
    }

    boolean isEmpty() {
        return stack.isEmpty();
    }

    int getMin() {
       return minstack.isEmpty() ? -1:minstack.peek();
    }
}
```

*Generated on: 18/12/2026, 09:04:41*