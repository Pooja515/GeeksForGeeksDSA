## 01. Stock Buy and Sell – Max K Transactions Allowed

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/maximum-profit4657/1?source=gfg-160-problems)

### Problem Description

**Task:** Given an array prices[], where prices[i] represents the price of a stock on the i-th day, and an integer k representing the maximum number of transactions allowed, find the maximum profit that can be earned by performing at most k transactions.

> **Note:** A transaction consists of buying and subsequently selling a stock and new transaction can start only when the previous transaction has been completed.

#### Examples

##### Example 1

- **Input:**
```text
prices[] = [10, 22, 5, 80], k = 2
```
- **Output:**
```text
87 Explaination:1st transaction: Buy at 10 and sell at 22. 2nd transaction: Buy at 5 and sell at 80. Total Profit will be 12 + 75 = 87.
```

##### Example 2

- **Input:**
```text
prices[] = [20, 25, 30, 40, 10, 20], k = 3
```
- **Output:**
```text
30 Explaination:1st transaction: Buy at 20 and sell at 40. 2nd transaction: Buy at 10 and sell at 20. Total Profit will be 20 + 10 = 30.
```

##### Example 3

- **Input:**
```text
prices[] = [90, 80, 70, 60, 50], k = 1Output: 0 Explaination: Selling price is decreasing continuously leading to loss. So seller cannot have any profit.
```

#### Constraints

- **1.** `1 ≤ prices.size() ≤ 10³¹ ≤ k ≤ 2001 ≤ prices[i] ≤ 10³`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n * k)
- **Expected Auxiliary Space Complexity:** O(k)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-16 02:32:45
- **Status:** Correct
- **Marks:** 8

```java
class Solution {
    int[][][] memo;
  int maxProfit(int prices[], int k) { 
      
      memo= new int[prices.length][2][k+1];
      
      for(int[][] r : memo){
          for(int[] rows : r){
              Arrays.fill(rows,-1);
          }
      }
      
      return f(0, 1, k, prices); 
      
  }

  int f(int i, int buy, int k, int[] prices) {

    if (i == prices.length || k == 0)
      return 0;
      
      
    if(memo[i][buy][k] != -1) return memo[i][buy][k];

    if (buy == 1) {

      int buytoday = -prices[i] + f(i + 1, 0, k, prices);
      int notbuy = 0 + f(i + 1, 1, k, prices);

      return memo[i][buy][k] =Math.max(buytoday, notbuy);
    } else {
      int selltoday = prices[i] + f(i + 1, 1, k - 1, prices);
      int notsell = 0 + f(i + 1, 0, k, prices);

      return memo[i][buy][k] = Math.max(selltoday, notsell);
    }
  }
}
```

*Generated on: 16/12/2026, 03:12:10*