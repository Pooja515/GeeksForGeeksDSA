## 01. Stock Buy and Sell – Max 2 Transactions Allowed

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/buy-and-sell-a-share-at-most-twice/1?source=gfg-160-problems)

### Problem Description

**Task:** In daily share trading, a trader buys shares and sells them on the same day. If the trader is allowed to make at most 2 transactions in a day, find out the maximum profit that a share trader could have made. You are given an array prices[] representing stock prices throughout the day. Note that the second transaction can only start after the first one is complete (buy- > sell- > buy- > sell).Examples:Input: prices[] = [10, 22, 5, 75, 65, 80]

#### Examples

##### Example 1

- **Output:**
```text
100
```
- **Explanation:** Trader will buy at 2 and sells at 30. Profit earned in 1st transaction = 30 - 2 = 28. Then he buys at 8 and sell at 80. Profit earned in 2nd transaction = 80 - 8 = 72. Total profit earned = 28 + 72 = 100.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-16 00:38:02
- **Status:** Correct
- **Marks:** 8

```java
class Solution {
  static int[][][] memo;
  public static int maxProfit(int[] prices) {

    memo = new int[prices.length][2][3];

    for (int[][] r : memo) {
      for (int[] d : r) {
        Arrays.fill(d, -1);
      }
    }

    return f(0, 1, 2, prices);
  }

  static int f(int i, int buy, int trans, int[] prices) {
    if (i == prices.length || trans == 0)
      return 0;

    if (memo[i][buy][trans] != -1)
      return memo[i][buy][trans];

    if (buy == 1) {
      int buytoday = -prices[i] + f(i + 1, 0, trans, prices);
      int notbuy = 0 + f(i + 1, 1, trans, prices);

      return memo[i][buy][trans] = Math.max(buytoday, notbuy);
    }

    else {
      int selltoday = prices[i] + f(i + 1, 1, trans - 1, prices);
      int notsell = 0 + f(i + 1, 0, trans, prices);

      return memo[i][buy][trans] = Math.max(selltoday, notsell);
    }
  }
}
```

*Generated on: 16/12/2026, 03:11:34*