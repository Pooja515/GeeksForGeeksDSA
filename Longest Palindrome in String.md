## 01. Longest Palindrome in String

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/longest-palindrome-in-a-string3411/1?source=gfg-160-problems)

### Problem Description

**Task:** Given a string s, your task is to find the longest palindromic substring within s. If there are multiple palindromic substrings with the same length, return the first occurrence of the longest palindromic substring from left to right.Examples :Input: s = “forgeeksskeegfor”

#### Examples

##### Example 1

- **Output:**
```text
“a”
```
- **Explanation:** "a", "b" and "c" are longest palindromic substrings of same length. So, the first occurrence is returned.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (3)

#### Solution 1 (Java)

- **Submitted:** 2026-12-16 12:05:14
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  int start =0, maxlen =0;
     public String longestPalindrome(String s) {
         for(int i=0;i<s.length();i++){
             expand(i,i,s);
             expand(i,i+1,s);
         }

         return s.substring(start,start + maxlen);
     }
     void expand(int l,int r,String s){
         while(l>= 0 && r<s.length() && s.charAt(l) == s.charAt(r)){
             l--;
             r++;
         }

         if(r-l-1 > maxlen){
             maxlen = r-l-1;
             start = l+1;
    }
  }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-16 11:20:59
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
  static int start , maxi;

  static String longestPalindrome(String s) {
      
      start =0;
      maxi=0;

    for (int i = 0; i < s.length(); i++) {
      expand(i, i, s);     // odd
      expand(i, i + 1, s); // even
    }

    return s.substring(start, start + maxi);
  }
  static void expand(int l, int r, String s) {
    while (l >= 0 && r < s.length() && s.charAt(l) == s.charAt(r)) {
      if (r - l + 1 > maxi) {
        maxi = r - l + 1;
        start = l;
      }
      l--;
      r++;
    }
  }
}
```

#### Solution 3 (Java)

- **Submitted:** 2026-12-16 11:20:13
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
  static int start = 0, maxi = 0;

  static String longestPalindrome(String s) {
      
      start =0;
      maxi=0;

    for (int i = 0; i < s.length(); i++) {
      expand(i, i, s);     // odd
      expand(i, i + 1, s); // even
    }

    return s.substring(start, start + maxi);
  }
  static void expand(int l, int r, String s) {
    while (l >= 0 && r < s.length() && s.charAt(l) == s.charAt(r)) {
      if (r - l + 1 > maxi) {
        maxi = r - l + 1;
        start = l;
      }
      l--;
      r++;
    }
  }
}
```

*Generated on: 16/12/2026, 12:05:40*