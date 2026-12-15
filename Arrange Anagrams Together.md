## 01. Arrange Anagrams Together

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/print-anagrams-together/1?source=gfg-160-problems)

### Problem Description

**Task:** Given an array arr[] of strings, group all anagrams together. Two strings are anagrams if they contain the same characters with the same frequencies, possibly in a different order.Return a 2D array, where each inner array contains a group of anagrams. The relative order of strings within each group should be the same as their order in arr.Examples:Input: arr[] = ["act", "god", "cat", "dog", "tac"]

#### Examples

##### Example 1

- **Output:**
```text
[["act", "cat", "tac"], ["god", "dog"]]
```
- **Explanation:** There are 2 groups of anagrams "god", "dog" make group 1. "act", "cat", "tac" make group 2.

##### Example 2

- **Input:**
```text
arr[] = ["no", "on", "is"]
```
- **Output:**
```text
[["is"], ["no", "on"]]
```
- **Explanation:** There are 2 groups of anagrams "is" makes group 1. "no", "on" make group 2.Input: arr[] = ["listen", "silent", "enlist", "abc", "cab", "bac", "rat", "tar", "art"]Output: [["abc", "cab", "bac"], ["listen", "silent", "enlist"], ["rat", "tar", "art"]]Explanation: Group 1: "abc", "bac", and "cab" are anagrams. Group 2: "listen", "silent", and "enlist" are anagrams. Group 3: "rat", "tar", and "art" are anagrams

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n*m*logm)
- **Expected Auxiliary Space Complexity:** O(n * m)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-16 03:41:20
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
   public ArrayList<ArrayList<String>> anagrams(String[] arr) {
       // List<List<String>> ans = new ArrayList<>();
        HashMap<String,ArrayList<String>> map = new HashMap<>();

        for(String s:arr){
            int[] freq=new int[26];
            for(int i=0;i<s.length();i++){
                freq[s.charAt(i)-'a']++;
            }

            StringBuilder str = new StringBuilder();
            for(int n:freq){
                str.append(n);
                str.append('#');
            }

            String key = str.toString();

            if(!map.containsKey(key)){
                 map.put(key,new ArrayList<>());
            }
            map.get(key).add(s);

            // map.putIfAbsent(key,new ArrayList<>());
          //  map.get(key).add(s);
        }  

        return new ArrayList<>(map.values());
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-16 03:37:06
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
  public ArrayList<ArrayList<String>> anagrams(String[] arr) {

    HashMap<String, ArrayList<String>> map = new HashMap<>();

    for (int i = 0; i < arr.length; i++) {
      int[] freq = new int[26];
      
      for (int j=0;j<arr[i].length();j++) {
        freq[arr[i].charAt(j) - 'a']++;
      }
      
      StringBuilder sb = new StringBuilder();
      
      for(int c:freq){
          sb.append(c);
          sb.append('#');
      }
      
      String key = sb.toString();
      
      
      map.putIfAbsent(key, new ArrayList<>());
      map.get(key).add(arr[i]);
    }
    
    return new ArrayList<>(map.values());
  }
}
```

*Generated on: 16/12/2026, 03:41:49*