# Buy and Sell Stock Problems - Solutions in Java

This document covers the classic "Buy and Sell Stock" problems and their solutions in Java. These problems are common in coding interviews and test your understanding of array traversal, dynamic programming, and greedy algorithms.

## Problem 1: Best Time to Buy and Sell Stock (Single Transaction)

### Problem Statement
You are given an array `prices` where `prices[i]` is the price of a given stock on the `i`th day. You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock. Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return 0.

### Solution

```java
public class BestTimeToBuyAndSellStock {
    public int maxProfit(int[] prices) {
        if (prices == null || prices.length <= 1) {
            return 0;
        }
        
        int minPrice = prices[0];
        int maxProfit = 0;
        
        for (int i = 1; i < prices.length; i++) {
            // Update maxProfit if selling at current price gives better profit
            maxProfit = Math.max(maxProfit, prices[i] - minPrice);
            
            // Update minPrice if current price is lower
            minPrice = Math.min(minPrice, prices[i]);
        }
        
        return maxProfit;
    }
}
```

### Explanation
- Time Complexity: O(n) where n is the length of the prices array
- Space Complexity: O(1)
- The algorithm makes a single pass through the array, keeping track of the minimum price seen so far and the maximum profit that can be achieved.

## Problem 2: Best Time to Buy and Sell Stock II (Multiple Transactions)

### Problem Statement
You are given an array `prices` where `prices[i]` is the price of a given stock on the `i`th day. On each day, you may decide to buy and/or sell the stock. You can only hold at most one share of the stock at any time. However, you can buy it and then immediately sell it on the same day. Return the maximum profit you can achieve.

### Solution

```java
public class BestTimeToBuyAndSellStockII {
    public int maxProfit(int[] prices) {
        if (prices == null || prices.length <= 1) {
            return 0;
        }
        
        int totalProfit = 0;
        
        for (int i = 1; i < prices.length; i++) {
            // If current price is higher than previous day's price,
            // we can make a profit by buying on previous day and selling today
            if (prices[i] > prices[i - 1]) {
                totalProfit += prices[i] - prices[i - 1];
            }
        }
        
        return totalProfit;
    }
}
```

### Explanation
- Time Complexity: O(n)
- Space Complexity: O(1)
- This is a greedy approach. We simply add up all the positive price differences between consecutive days, which effectively captures all possible profitable transactions.

## Problem 3: Best Time to Buy and Sell Stock III (At Most Two Transactions)

### Problem Statement
You are given an array `prices` where `prices[i]` is the price of a given stock on the `i`th day. Find the maximum profit you can achieve. You may complete at most two transactions.

Note: You may not engage in multiple transactions simultaneously (i.e., you must sell the stock before you buy again).

### Solution

```java
public class BestTimeToBuyAndSellStockIII {
    public int maxProfit(int[] prices) {
        if (prices == null || prices.length <= 1) {
            return 0;
        }
        
        int n = prices.length;
        
        // firstBuy: maximum profit after first buy
        // firstSell: maximum profit after first sell
        // secondBuy: maximum profit after second buy
        // secondSell: maximum profit after second sell
        int firstBuy = Integer.MIN_VALUE, firstSell = 0;
        int secondBuy = Integer.MIN_VALUE, secondSell = 0;
        
        for (int price : prices) {
            // Maximum profit if we buy the stock so far
            firstBuy = Math.max(firstBuy, -price);
            
            // Maximum profit if we sell the stock so far
            firstSell = Math.max(firstSell, firstBuy + price);
            
            // Maximum profit if we buy the stock again after first sell
            secondBuy = Math.max(secondBuy, firstSell - price);
            
            // Maximum profit if we sell the stock again
            secondSell = Math.max(secondSell, secondBuy + price);
        }
        
        return secondSell;
    }
}
```

### Explanation
- Time Complexity: O(n)
- Space Complexity: O(1)
- We use four variables to track the maximum profit at each stage of the two possible transactions.
- The key insight is to view buying a stock as spending money (negative profit), and selling as gaining money (positive profit).

## Problem 4: Best Time to Buy and Sell Stock IV (At Most K Transactions)

### Problem Statement
You are given an integer array `prices` where `prices[i]` is the price of a given stock on the `i`th day, and an integer `k`. Find the maximum profit you can achieve. You may complete at most `k` transactions.

Note: You may not engage in multiple transactions simultaneously (i.e., you must sell the stock before you buy again).

### Solution

```java
public class BestTimeToBuyAndSellStockIV {
    public int maxProfit(int k, int[] prices) {
        if (prices == null || prices.length <= 1 || k <= 0) {
            return 0;
        }
        
        int n = prices.length;
        
        // If k is large enough, we can make as many transactions as we want
        // This is equivalent to Problem 2 (unlimited transactions)
        if (k >= n / 2) {
            int maxProfit = 0;
            for (int i = 1; i < n; i++) {
                if (prices[i] > prices[i - 1]) {
                    maxProfit += prices[i] - prices[i - 1];
                }
            }
            return maxProfit;
        }
        
        // dp[i][j] represents the max profit using at most i transactions up to day j
        int[][] dp = new int[k + 1][n];
        
        for (int i = 1; i <= k; i++) {
            int maxDiff = -prices[0]; // Initialize with buying on first day
            
            for (int j = 1; j < n; j++) {
                // Either don't transact on day j, or sell on day j
                dp[i][j] = Math.max(dp[i][j - 1], prices[j] + maxDiff);
                
                // Update maxDiff to account for buying on day j
                maxDiff = Math.max(maxDiff, dp[i - 1][j] - prices[j]);
            }
        }
        
        return dp[k][n - 1];
    }
}
```

### Explanation
- Time Complexity: O(k * n) where n is the length of the prices array
- Space Complexity: O(k * n)
- We use dynamic programming to solve this problem.
- The optimization handles the case where k is very large, reducing to the unlimited transactions case.

## Problem 5: Best Time to Buy and Sell Stock with Cooldown

### Problem Statement
You are given an array `prices` where `prices[i]` is the price of a given stock on the `i`th day. Find the maximum profit you can achieve. You may complete as many transactions as you like (i.e., buy one and sell one share of the stock multiple times) with the following restrictions:

- After you sell your stock, you cannot buy stock on the next day (i.e., cooldown one day).
- You cannot engage in multiple transactions simultaneously.

### Solution

```java
public class BestTimeToBuyAndSellStockWithCooldown {
    public int maxProfit(int[] prices) {
        if (prices == null || prices.length <= 1) {
            return 0;
        }
        
        int n = prices.length;
        
        // buy[i]: maximum profit ending with buy or wait on day i
        // sell[i]: maximum profit ending with sell or wait on day i
        int[] buy = new int[n];
        int[] sell = new int[n];
        
        // Base cases
        buy[0] = -prices[0]; // First day, buy
        sell[0] = 0;         // First day, do nothing
        
        for (int i = 1; i < n; i++) {
            // Either wait or buy on day i
            buy[i] = Math.max(buy[i - 1], (i >= 2 ? sell[i - 2] : 0) - prices[i]);
            
            // Either wait or sell on day i
            sell[i] = Math.max(sell[i - 1], buy[i - 1] + prices[i]);
        }
        
        return sell[n - 1];
    }
}
```

### Explanation
- Time Complexity: O(n)
- Space Complexity: O(n)
- We use two arrays to track the maximum profit at each day.
- The cooldown period is handled by looking back two days in the sell array when buying.

## Problem 6: Best Time to Buy and Sell Stock with Transaction Fee

### Problem Statement
You are given an array `prices` where `prices[i]` is the price of a given stock on the `i`th day, and an integer `fee` representing a transaction fee. Find the maximum profit you can achieve. You may complete as many transactions as you like, but you need to pay the transaction fee for each transaction.

Note:
- You may not engage in multiple transactions simultaneously.
- The transaction fee is only charged when you sell the stock.

### Solution

```java
public class BestTimeToBuyAndSellStockWithTransactionFee {
    public int maxProfit(int[] prices, int fee) {
        if (prices == null || prices.length <= 1) {
            return 0;
        }
        
        int cash = 0;        // Maximum profit if we have no stock
        int hold = -prices[0]; // Maximum profit if we have stock
        
        for (int i = 1; i < prices.length; i++) {
            // Either keep cash, or sell stock
            cash = Math.max(cash, hold + prices[i] - fee);
            
            // Either keep holding, or buy stock
            hold = Math.max(hold, cash - prices[i]);
        }
        
        return cash;
    }
}
```

### Explanation
- Time Complexity: O(n)
- Space Complexity: O(1)
- We use two variables to track the maximum profit in two possible states: having cash or holding stock.
- The transaction fee is subtracted when selling the stock.

## Problem 7: Best Time to Buy and Sell Stock (Infinite Transactions with Cooldown)

### Problem Statement
You are given an array `prices` where `prices[i]` is the price of a given stock on the `i`th day. Find the maximum profit you can achieve. You may complete as many transactions as you like, but you must wait one day after selling before buying again.

### Solution

```java
public class BestTimeToBuyAndSellStockWithInfiniteTransactionsAndCooldown {
    public int maxProfit(int[] prices) {
        if (prices == null || prices.length <= 1) {
            return 0;
        }
        
        int n = prices.length;
        
        // rest: maximum profit in rest state (not buying or selling)
        // buy: maximum profit in buy state
        // sell: maximum profit in sell state
        int rest = 0, buy = -prices[0], sell = 0;
        
        for (int i = 1; i < n; i++) {
            int prevRest = rest;
            int prevBuy = buy;
            int prevSell = sell;
            
            // Either stay in rest state or come from sell state
            rest = Math.max(prevRest, prevSell);
            
            // Either stay in buy state or buy after rest
            buy = Math.max(prevBuy, prevRest - prices[i]);
            
            // Sell after buy
            sell = prevBuy + prices[i];
        }
        
        // Maximum profit will be either in rest or sell state
        return Math.max(rest, sell);
    }
}
```

### Explanation
- Time Complexity: O(n)
- Space Complexity: O(1)
- We use three variables to track the maximum profit in three states: rest, buy, and sell.
- The cooldown constraint is enforced by only allowing buying after a rest state.

## Problem 8: Maximum Profit by Buying and Selling Stocks with Atmost B Transactions

### Problem Statement
You are given an array of stock prices and an integer B. Your task is to find the maximum profit that you can make by buying and selling stocks with at most B transactions. Each transaction consists of buying one stock and selling it later.

### Solution

```java
public class MaxProfitWithAtMostBTransactions {
    public int maxProfit(int[] prices, int B) {
        if (prices == null || prices.length <= 1 || B <= 0) {
            return 0;
        }
        
        int n = prices.length;
        
        // If B is large enough, we can make as many transactions as we want
        if (B >= n / 2) {
            int maxProfit = 0;
            for (int i = 1; i < n; i++) {
                if (prices[i] > prices[i - 1]) {
                    maxProfit += prices[i] - prices[i - 1];
                }
            }
            return maxProfit;
        }
        
        // dp[i][j] represents the max profit using at most i transactions up to day j
        int[][] dp = new int[B + 1][n];
        
        for (int i = 1; i <= B; i++) {
            int maxDiff = -prices[0];
            
            for (int j = 1; j < n; j++) {
                dp[i][j] = Math.max(dp[i][j - 1], prices[j] + maxDiff);
                maxDiff = Math.max(maxDiff, dp[i - 1][j] - prices[j]);
            }
        }
        
        return dp[B][n - 1];
    }
}
```

### Explanation
- Time Complexity: O(B * n) where n is the length of the prices array
- Space Complexity: O(B * n)
- This solution is similar to Problem 4 (At Most K Transactions).
- We use dynamic programming with optimization to handle the case where B is large.

## Problem 9: Best Time to Buy and Sell Stocks with Two Transactions (Optimized)

### Problem Statement
Design an algorithm to find the maximum profit by buying and selling a share at most twice. The buying and selling must be in a range without overlapping transactions.

### Solution

```java
public class BestTimeToBuyAndSellStockIIIOptimized {
    public int maxProfit(int[] prices) {
        if (prices == null || prices.length <= 1) {
            return 0;
        }
        
        int n = prices.length;
        
        // left[i] represents maximum profit obtainable from [0...i]
        int[] left = new int[n];
        int leftMin = prices[0];
        
        for (int i = 1; i < n; i++) {
            left[i] = Math.max(left[i - 1], prices[i] - leftMin);
            leftMin = Math.min(leftMin, prices[i]);
        }
        
        // right[i] represents maximum profit obtainable from [i...n-1]
        int[] right = new int[n];
        int rightMax = prices[n - 1];
        
        for (int i = n - 2; i >= 0; i--) {
            right[i] = Math.max(right[i + 1], rightMax - prices[i]);
            rightMax = Math.max(rightMax, prices[i]);
        }
        
        // Find maximum combined profit
        int maxProfit = 0;
        for (int i = 0; i < n; i++) {
            maxProfit = Math.max(maxProfit, left[i] + (i + 1 < n ? right[i + 1] : 0));
        }
        
        return maxProfit;
    }
}
```

### Explanation
- Time Complexity: O(n)
- Space Complexity: O(n)
- We divide the problem into two subproblems: finding the maximum profit for the first transaction and for the second transaction.
- We compute the maximum profit obtainable from [0...i] and from [i+1...n-1] separately, then find the best way to combine them.

## Problem 10: Best Time to Buy and Sell Stocks with Multiple Transactions and Fixed Cost

### Problem Statement
You are given an array of stock prices over time, along with a fixed cost (C) for each transaction. The goal is to maximize profit considering that each transaction incurs the fixed cost. You may make as many transactions as you want.

### Solution

```java
public class BestTimeToBuyAndSellStockWithFixedCost {
    public int maxProfit(int[] prices, int C) {
        if (prices == null || prices.length <= 1) {
            return 0;
        }
        
        int totalProfit = 0;
        int i = 0;
        
        while (i < prices.length - 1) {
            // Find the next local minimum
            while (i < prices.length - 1 && prices[i] >= prices[i + 1]) {
                i++;
            }
            
            // If we've reached the end, break
            if (i == prices.length - 1) {
                break;
            }
            
            // We've found a potential buying position
            int buy = i++;
            
            // Find the next local maximum
            while (i < prices.length && prices[i] >= prices[i - 1]) {
                i++;
            }
            
            // We've found a potential selling position
            int sell = i - 1;
            
            // Calculate profit with transaction cost
            int profit = prices[sell] - prices[buy] - C;
            
            // Add to total profit only if this transaction is profitable
            if (profit > 0) {
                totalProfit += profit;
            }
        }
        
        return totalProfit;
    }
}
```

### Explanation
- Time Complexity: O(n)
- Space Complexity: O(1)
- We identify valleys (buy points) and peaks (sell points) in the price curve.
- For each potential transaction, we calculate the profit, including the fixed cost, and only include it if it's positive.
