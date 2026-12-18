## 01. Next Greater Element

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/next-larger-element-1587115620/1?source=gfg-160-problems)

### Problem Description

**Task:** You are given an array arr[] of integers, the task is to find the next greater for each element of the array in order of their appearance in the array. Next greater element of an element in the array is the nearest element on the right which is greater than the current element.If there does not exist next greater of current element, then next greater element for current element is -1.ExamplesInput: arr[] = [1, 3, 2, 4]

#### Examples

##### Example 1

- **Output:**
```text
[3, 4, 4, -1]
```
- **Explanation:** The next larger element to 1 is 3, 3 is 4, 2 is 4 and for 4, since it doesn't exist, it is -1.

##### Example 2

- **Input:**
```text
arr[] = [6, 8, 0, 1, 3]
```
- **Output:**
```text
[-1, -1, -1, -1]
```
- **Explanation:** There is no next greater element for any of the elements in the array, so all are -1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-18 11:42:53
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    public ArrayList<Integer> nextLargerElement(int[] arr) {
       Deque<Integer> st = new ArrayDeque<>();
    
      Integer[] ans = new Integer[arr.length];
      Arrays.fill(ans,-1);
        
        for(int i=0;i<arr.length;i++){
            while(!st.isEmpty() && arr[i] > arr[st.peek()]){
                int ind = st.pop();
                ans[ind] = arr[i];
            }
            st.push(i);
        }
        
       return new ArrayList<>(Arrays.asList(ans));
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-18 11:42:47
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public ArrayList<Integer> nextLargerElement(int[] arr) {
       Deque<Integer> st = new ArrayDeque<>();
    
      Integer[] ans = new Integer[arr.length];
      Arrays.fill(ans,-1);
        
        for(int i=0;i<arr.length;i++){
            while(!st.isEmpty() && arr[i] > arr[st.peek()]){
                int ind = st.pop();
                ans[ind] = arr[i];
            }
            st.push(i);
        }
        
       return new ArrayList<>(Arrays.asList(ans));
    }
}
```

*Generated on: 18/12/2026, 11:43:23*