# Popular Dynamic Programming Problems with Recursion and Memoization

Dynamic Programming (DP) is a powerful technique that breaks down complex problems into simpler overlapping subproblems and stores their solutions to avoid redundant computations. Below are popular DP problems with recursive solutions enhanced by memoization.

## 1. Fibonacci Numbers

### Problem Description
Calculate the nth Fibonacci number where F(0) = 0, F(1) = 1, and F(n) = F(n-1) + F(n-2) for n > 1.

### Solution

```java
class Solution {
    public int fib(int n) {
        // Create memoization array
        Integer[] memo = new Integer[n + 1];
        return fibMemo(n, memo);
    }
    
    private int fibMemo(int n, Integer[] memo) {
        // Base cases
        if (n == 0) return 0;
        if (n == 1) return 1;
        
        // If value already calculated, return it
        if (memo[n] != null) {
            return memo[n];
        }
        
        // Calculate and store result
        memo[n] = fibMemo(n - 1, memo) + fibMemo(n - 2, memo);
        return memo[n];
    }
}
```

### Time and Space Complexity
- Time Complexity: O(n)
- Space Complexity: O(n)

## 2. Climbing Stairs

### Problem Description
You are climbing a staircase. It takes n steps to reach the top. Each time you can either climb 1 or 2 steps. In how many distinct ways can you climb to the top?

### Solution

```java
class Solution {
    public int climbStairs(int n) {
        Integer[] memo = new Integer[n + 1];
        return climbMemo(n, memo);
    }
    
    private int climbMemo(int n, Integer[] memo) {
        // Base cases
        if (n <= 0) return 0;
        if (n == 1) return 1;
        if (n == 2) return 2;
        
        // If value already calculated, return it
        if (memo[n] != null) {
            return memo[n];
        }
        
        // Calculate and store result
        memo[n] = climbMemo(n - 1, memo) + climbMemo(n - 2, memo);
        return memo[n];
    }
}
```

### Time and Space Complexity
- Time Complexity: O(n)
- Space Complexity: O(n)

## 3. Coin Change

### Problem Description
You are given an integer array `coins` representing coins of different denominations and an integer `amount` representing a total amount of money. Return the fewest number of coins needed to make up that amount. If that amount of money cannot be made up by any combination of the coins, return -1.

### Solution

```java
class Solution {
    public int coinChange(int[] coins, int amount) {
        // Create memoization HashMap to store amount -> min coins
        HashMap<Integer, Integer> memo = new HashMap<>();
        int result = coinChangeMemo(coins, amount, memo);
        return result == Integer.MAX_VALUE ? -1 : result;
    }
    
    private int coinChangeMemo(int[] coins, int amount, HashMap<Integer, Integer> memo) {
        // Base case
        if (amount == 0) return 0;
        if (amount < 0) return Integer.MAX_VALUE;
        
        // If result is already calculated, return it
        if (memo.containsKey(amount)) {
            return memo.get(amount);
        }
        
        int minCoins = Integer.MAX_VALUE;
        
        // Try each coin
        for (int coin : coins) {
            int result = coinChangeMemo(coins, amount - coin, memo);
            
            // If it's possible to make change with this coin
            if (result != Integer.MAX_VALUE) {
                minCoins = Math.min(minCoins, result + 1);
            }
        }
        
        // Store result in memo
        memo.put(amount, minCoins);
        return minCoins;
    }
}
```

### Time and Space Complexity
- Time Complexity: O(amount * coins.length)
- Space Complexity: O(amount)

## 4. Knapsack Problem (0/1)

### Problem Description
Given weights and values of n items, put these items in a knapsack of capacity W to get the maximum total value. You cannot break an item - either pick it completely or don't pick it at all.

### Solution

```java
class Solution {
    public int knapsack(int[] values, int[] weights, int capacity) {
        // Create memoization map (index, remaining capacity) -> max value
        HashMap<String, Integer> memo = new HashMap<>();
        return knapsackMemo(values, weights, capacity, 0, memo);
    }
    
    private int knapsackMemo(int[] values, int[] weights, int capacity, int index, 
                            HashMap<String, Integer> memo) {
        // Base case: no more items or no capacity left
        if (index == values.length || capacity == 0) {
            return 0;
        }
        
        // Create a key for the current state
        String key = index + "," + capacity;
        
        // If result is already calculated, return it
        if (memo.containsKey(key)) {
            return memo.get(key);
        }
        
        // If current item's weight exceeds remaining capacity, skip it
        if (weights[index] > capacity) {
            int result = knapsackMemo(values, weights, capacity, index + 1, memo);
            memo.put(key, result);
            return result;
        }
        
        // We have two choices: take the current item or skip it
        // Calculate max value for both choices and take the maximum
        int takeItem = values[index] + knapsackMemo(values, weights, 
                                                   capacity - weights[index], index + 1, memo);
        int skipItem = knapsackMemo(values, weights, capacity, index + 1, memo);
        
        int maxValue = Math.max(takeItem, skipItem);
        memo.put(key, maxValue);
        return maxValue;
    }
}
```

### Time and Space Complexity
- Time Complexity: O(n * capacity)
- Space Complexity: O(n * capacity)

## 5. Longest Common Subsequence

### Problem Description
Given two strings `text1` and `text2`, return the length of their longest common subsequence. A subsequence is a sequence that can be derived from another sequence by deleting some or no elements without changing the order of the remaining elements.

### Solution

```java
class Solution {
    public int longestCommonSubsequence(String text1, String text2) {
        // Create memoization map
        Integer[][] memo = new Integer[text1.length()][text2.length()];
        return lcsMemo(text1, text2, 0, 0, memo);
    }
    
    private int lcsMemo(String text1, String text2, int i, int j, Integer[][] memo) {
        // Base case: if either string reaches the end
        if (i == text1.length() || j == text2.length()) {
            return 0;
        }
        
        // If result is already calculated, return it
        if (memo[i][j] != null) {
            return memo[i][j];
        }
        
        int result;
        
        // If current characters match
        if (text1.charAt(i) == text2.charAt(j)) {
            result = 1 + lcsMemo(text1, text2, i + 1, j + 1, memo);
        } else {
            // Characters don't match, try both possibilities
            result = Math.max(lcsMemo(text1, text2, i + 1, j, memo), 
                             lcsMemo(text1, text2, i, j + 1, memo));
        }
        
        // Store result in memo
        memo[i][j] = result;
        return result;
    }
}
```

### Time and Space Complexity
- Time Complexity: O(m * n) where m and n are the lengths of the two strings
- Space Complexity: O(m * n)

## 6. Longest Increasing Subsequence

### Problem Description
Given an integer array `nums`, return the length of the longest strictly increasing subsequence.

### Solution

```java
class Solution {
    public int lengthOfLIS(int[] nums) {
        // Create memoization array
        Integer[] memo = new Integer[nums.length];
        
        // Try LIS starting at each position
        int max = 0;
        for (int i = 0; i < nums.length; i++) {
            max = Math.max(max, lisMemo(nums, i, memo));
        }
        
        return max;
    }
    
    private int lisMemo(int[] nums, int start, Integer[] memo) {
        // If result is already calculated, return it
        if (memo[start] != null) {
            return memo[start];
        }
        
        // Base case: every number by itself forms an LIS of length 1
        int maxLength = 1;
        
        // Check all subsequent positions for potential extending sequence
        for (int next = start + 1; next < nums.length; next++) {
            if (nums[next] > nums[start]) {
                maxLength = Math.max(maxLength, 1 + lisMemo(nums, next, memo));
            }
        }
        
        // Store result in memo
        memo[start] = maxLength;
        return maxLength;
    }
}
```

### Alternative Solution (More Efficient)

```java
class Solution {
    public int lengthOfLIS(int[] nums) {
        Integer[] memo = new Integer[nums.length];
        return lisMemo(nums, -1, 0, memo);
    }
    
    private int lisMemo(int[] nums, int prevIndex, int currIndex, Integer[] memo) {
        // Base case: reached the end of array
        if (currIndex == nums.length) {
            return 0;
        }
        
        // If result is already calculated, return it
        if (prevIndex != -1 && memo[prevIndex] != null) {
            return memo[prevIndex];
        }
        
        // Two options: include current element or exclude it
        int taken = 0;
        
        // Include current element if it's greater than previous
        if (prevIndex == -1 || nums[currIndex] > nums[prevIndex]) {
            taken = 1 + lisMemo(nums, currIndex, currIndex + 1, memo);
        }
        
        // Exclude current element
        int notTaken = lisMemo(nums, prevIndex, currIndex + 1, memo);
        
        // Store result in memo
        if (prevIndex != -1) {
            memo[prevIndex] = Math.max(taken, notTaken);
        }
        
        return Math.max(taken, notTaken);
    }
}
```

### Time and Space Complexity
- Time Complexity: O(n²)
- Space Complexity: O(n)

## 7. Edit Distance

### Problem Description
Given two strings `word1` and `word2`, return the minimum number of operations required to convert `word1` to `word2`. You have three operations permitted on a word: insert a character, delete a character, or replace a character.

### Solution

```java
class Solution {
    public int minDistance(String word1, String word2) {
        // Create memoization table
        Integer[][] memo = new Integer[word1.length() + 1][word2.length() + 1];
        return editDistanceMemo(word1, word2, word1.length(), word2.length(), memo);
    }
    
    private int editDistanceMemo(String word1, String word2, int i, int j, Integer[][] memo) {
        // Base cases
        if (i == 0) return j; // Need to insert j characters
        if (j == 0) return i; // Need to delete i characters
        
        // If result is already calculated, return it
        if (memo[i][j] != null) {
            return memo[i][j];
        }
        
        // If last characters are the same, no operation needed for them
        if (word1.charAt(i - 1) == word2.charAt(j - 1)) {
            memo[i][j] = editDistanceMemo(word1, word2, i - 1, j - 1, memo);
            return memo[i][j];
        }
        
        // Calculate minimum of three operations
        int insert = editDistanceMemo(word1, word2, i, j - 1, memo); // Insert
        int delete = editDistanceMemo(word1, word2, i - 1, j, memo); // Delete
        int replace = editDistanceMemo(word1, word2, i - 1, j - 1, memo); // Replace
        
        // Choose minimum and add 1 for the current operation
        memo[i][j] = 1 + Math.min(Math.min(insert, delete), replace);
        return memo[i][j];
    }
}
```

### Time and Space Complexity
- Time Complexity: O(m * n)
- Space Complexity: O(m * n)

## 8. Palindrome Partitioning II

### Problem Description
Given a string `s`, partition `s` such that every substring of the partition is a palindrome. Return the minimum cuts needed for a palindrome partitioning.

### Solution

```java
class Solution {
    public int minCut(String s) {
        // Create memoization arrays
        Integer[] memo = new Integer[s.length()];
        Boolean[][] palindromeMemo = new Boolean[s.length()][s.length()];
        
        return minCutMemo(s, 0, memo, palindromeMemo) - 1; // -1 because we count partitions, not cuts
    }
    
    private int minCutMemo(String s, int start, Integer[] memo, Boolean[][] palindromeMemo) {
        // Base case: reached the end
        if (start >= s.length()) {
            return 0;
        }
        
        // If result is already calculated, return it
        if (memo[start] != null) {
            return memo[start];
        }
        
        int minCuts = Integer.MAX_VALUE;
        
        // Try all possible cuts from start to end
        for (int end = start; end < s.length(); end++) {
            if (isPalindrome(s, start, end, palindromeMemo)) {
                // Current substring is a palindrome, make a cut after it
                int cuts = 1 + minCutMemo(s, end + 1, memo, palindromeMemo);
                minCuts = Math.min(minCuts, cuts);
            }
        }
        
        // Store result in memo
        memo[start] = minCuts;
        return minCuts;
    }
    
    private boolean isPalindrome(String s, int start, int end, Boolean[][] memo) {
        // If result is already calculated, return it
        if (memo[start][end] != null) {
            return memo[start][end];
        }
        
        // Base cases
        if (start >= end) {
            memo[start][end] = true;
            return true;
        }
        
        // Check if current substring is palindrome
        if (s.charAt(start) == s.charAt(end)) {
            // Check if the inner substring is also a palindrome
            memo[start][end] = isPalindrome(s, start + 1, end - 1, memo);
        } else {
            memo[start][end] = false;
        }
        
        return memo[start][end];
    }
}
```

### Time and Space Complexity
- Time Complexity: O(n²) where n is the length of the string
- Space Complexity: O(n²)

## 9. House Robber

### Problem Description
You are a professional robber planning to rob houses along a street. Each house has a certain amount of money stashed, the only constraint stopping you from robbing each of them is that adjacent houses have security systems connected and it will automatically contact the police if two adjacent houses were broken into on the same night. Given an array `nums` representing the amount of money of each house, return the maximum amount of money you can rob tonight without alerting the police.

### Solution

```java
class Solution {
    public int rob(int[] nums) {
        // Create memoization array
        Integer[] memo = new Integer[nums.length];
        return robMemo(nums, 0, memo);
    }
    
    private int robMemo(int[] nums, int index, Integer[] memo) {
        // Base case: no houses left
        if (index >= nums.length) {
            return 0;
        }
        
        // If result is already calculated, return it
        if (memo[index] != null) {
            return memo[index];
        }
        
        // Two options: rob current house or skip it
        int robCurrent = nums[index] + robMemo(nums, index + 2, memo); // Rob current house
        int skipCurrent = robMemo(nums, index + 1, memo); // Skip current house
        
        // Store the maximum in memo
        memo[index] = Math.max(robCurrent, skipCurrent);
        return memo[index];
    }
}
```

### Time and Space Complexity
- Time Complexity: O(n)
- Space Complexity: O(n)

## 10. House Robber II

### Problem Description
This is an extension of the House Robber problem. All houses at this place are arranged in a circle. That means the first house is the neighbor of the last one. Meanwhile, adjacent houses have a security system connected, and it will automatically contact the police if two adjacent houses were broken into on the same night. Given an array `nums` representing the amount of money of each house, return the maximum amount of money you can rob tonight without alerting the police.

### Solution

```java
class Solution {
    public int rob(int[] nums) {
        if (nums.length == 0) return 0;
        if (nums.length == 1) return nums[0];
        
        // Create memoization arrays
        Integer[] memo1 = new Integer[nums.length];
        Integer[] memo2 = new Integer[nums.length];
        
        // Two scenarios: 
        // 1. Rob from first house to second-last house
        // 2. Rob from second house to last house
        return Math.max(robMemo(nums, 0, nums.length - 2, memo1), 
                        robMemo(nums, 1, nums.length - 1, memo2));
    }
    
    private int robMemo(int[] nums, int start, int end, Integer[] memo) {
        // Base case: no houses left
        if (start > end) {
            return 0;
        }
        
        // If result is already calculated, return it
        if (memo[start] != null) {
            return memo[start];
        }
        
        // Two options: rob current house or skip it
        int robCurrent = nums[start] + 
                         (start + 2 <= end ? robMemo(nums, start + 2, end, memo) : 0);
        int skipCurrent = start + 1 <= end ? robMemo(nums, start + 1, end, memo) : 0;
        
        // Store the maximum in memo
        memo[start] = Math.max(robCurrent, skipCurrent);
        return memo[start];
    }
}
```

### Time and Space Complexity
- Time Complexity: O(n)
- Space Complexity: O(n)

## 11. Decode Ways

### Problem Description
A message containing letters from A-Z can be encoded into numbers using the mapping A -> 1, B -> 2, ..., Z -> 26. To decode an encoded message, all the digits must be grouped then mapped back into letters using the reverse of the mapping above. Given a string `s` containing only digits, return the number of ways to decode it.

### Solution

```java
class Solution {
    public int numDecodings(String s) {
        // Create memoization array
        Integer[] memo = new Integer[s.length()];
        return s.length() == 0 ? 0 : numDecodingsMemo(s, 0, memo);
    }
    
    private int numDecodingsMemo(String s, int index, Integer[] memo) {
        // Base case: reached the end of string successfully
        if (index == s.length()) {
            return 1;
        }
        
        // If result is already calculated, return it
        if (memo[index] != null) {
            return memo[index];
        }
        
        // If current digit is '0', no valid decoding possible starting here
        if (s.charAt(index) == '0') {
            memo[index] = 0;
            return 0;
        }
        
        // Try single digit decoding
        int count = numDecodingsMemo(s, index + 1, memo);
        
        // Try two-digit decoding if possible
        if (index + 1 < s.length()) {
            int twoDigit = Integer.parseInt(s.substring(index, index + 2));
            if (twoDigit <= 26) {
                count += numDecodingsMemo(s, index + 2, memo);
            }
        }
        
        // Store result in memo
        memo[index] = count;
        return count;
    }
}
```

### Time and Space Complexity
- Time Complexity: O(n)
- Space Complexity: O(n)

## 12. Unique Paths

### Problem Description
A robot is located at the top-left corner of a m x n grid. The robot can only move either down or right at any point in time. The robot is trying to reach the bottom-right corner of the grid. How many possible unique paths are there?

### Solution

```java
class Solution {
    public int uniquePaths(int m, int n) {
        // Create memoization array
        Integer[][] memo = new Integer[m][n];
        return uniquePathsMemo(0, 0, m, n, memo);
    }
    
    private int uniquePathsMemo(int i, int j, int m, int n, Integer[][] memo) {
        // Base case: destination reached
        if (i == m - 1 && j == n - 1) {
            return 1;
        }
        
        // Out of bounds
        if (i >= m || j >= n) {
            return 0;
        }
        
        // If result is already calculated, return it
        if (memo[i][j] != null) {
            return memo[i][j];
        }
        
        // Calculate paths by moving right and moving down
        int pathsRight = uniquePathsMemo(i, j + 1, m, n, memo);
        int pathsDown = uniquePathsMemo(i + 1, j, m, n, memo);
        
        // Store result in memo
        memo[i][j] = pathsRight + pathsDown;
        return memo[i][j];
    }
}
```

### Time and Space Complexity
- Time Complexity: O(m * n)
- Space Complexity: O(m * n)

## 13. Unique Paths II (With Obstacles)

### Problem Description
A robot is located at the top-left corner of a m x n grid. The robot can only move either down or right at any point in time. The robot is trying to reach the bottom-right corner of the grid. Now consider if some obstacles are added to the grids. How many unique paths would there be? An obstacle and space are marked as 1 and 0 respectively in the grid.

### Solution

```java
class Solution {
    public int uniquePathsWithObstacles(int[][] obstacleGrid) {
        int m = obstacleGrid.length;
        int n = obstacleGrid[0].length;
        
        // Create memoization array
        Integer[][] memo = new Integer[m][n];
        return uniquePathsMemo(0, 0, m, n, obstacleGrid, memo);
    }
    
    private int uniquePathsMemo(int i, int j, int m, int n, int[][] grid, Integer[][] memo) {
        // Base cases
        if (i >= m || j >= n || grid[i][j] == 1) {
            return 0; // Out of bounds or obstacle
        }
        
        if (i == m - 1 && j == n - 1) {
            return 1; // Destination reached
        }
        
        // If result is already calculated, return it
        if (memo[i][j] != null) {
            return memo[i][j];
        }
        
        // Calculate paths by moving right and moving down
        int pathsRight = uniquePathsMemo(i, j + 1, m, n, grid, memo);
        int pathsDown = uniquePathsMemo(i + 1, j, m, n, grid, memo);
        
        // Store result in memo
        memo[i][j] = pathsRight + pathsDown;
        return memo[i][j];
    }
}
```

### Time and Space Complexity
- Time Complexity: O(m * n)
- Space Complexity: O(m * n)

## 14. Word Break

### Problem Description
Given a string `s` and a dictionary of strings `wordDict`, return true if `s` can be segmented into a space-separated sequence of one or more dictionary words. The same word in the dictionary may be reused multiple times in the segmentation.

### Solution

```java
class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {
        // Convert wordDict to a set for O(1) lookups
        Set<String> wordSet = new HashSet<>(wordDict);
        
        // Create memoization array
        Boolean[] memo = new Boolean[s.length()];
        
        return wordBreakMemo(s, wordSet, 0, memo);
    }
    
    private boolean wordBreakMemo(String s, Set<String> wordSet, int start, Boolean[] memo) {
        // Base case: reached the end of string
        if (start == s.length()) {
            return true;
        }
        
        // If result is already calculated, return it
        if (memo[start] != null) {
            return memo[start];
        }
        
        // Try all possible word endings from current position
        for (int end = start + 1; end <= s.length(); end++) {
            String word = s.substring(start, end);
            
            // If current substring is a word and remaining string can be broken
            if (wordSet.contains(word) && wordBreakMemo(s, wordSet, end, memo)) {
                memo[start] = true;
                return true;
            }
        }
        
        // No valid word break found
        memo[start] = false;
        return false;
    }
}
```

### Time and Space Complexity
- Time Complexity: O(n²) where n is the length of the string
- Space Complexity: O(n)

## 15. Maximum Subarray

### Problem Description
Given an integer array `nums`, find the contiguous subarray (containing at least one number) which has the largest sum and return its sum.

### Solution

```java
class Solution {
    public int maxSubArray(int[] nums) {
        // Create memoization array to store maximum sum ending at each index
        Integer[] memo = new Integer[nums.length];
        
        // Calculate max sum ending at each position
        maxSubArrayMemo(nums, nums.length - 1, memo);
        
        // Find the maximum among all positions
        int max = Integer.MIN_VALUE;
        for (int sum : memo) {
            max = Math.max(max, sum);
        }
        
        return max;
    }
    
    private int maxSubArrayMemo(int[] nums, int i, Integer[] memo) {
        // Base case: single element
        if (i == 0) {
            memo[i] = nums[i];
            return nums[i];
        }
        
        // If result is already calculated, return it
        if (memo[i] != null) {
            return memo[i];
        }
        
        // Calculate maximum sum ending at position i
        // Either extend previous subarray or start a new one
        memo[i] = Math.max(nums[i], nums[i] + maxSubArrayMemo(nums, i - 1, memo));
        return memo[i];
    }
}
```

### Alternative Solution (Kadane's Algorithm)

```java
class Solution {
    public int maxSubArray(int[] nums) {
        int maxSoFar = nums[0];
        int maxEndingHere = nums[0];
        
        for (int i = 1; i < nums.length; i++) {
            // Either extend previous subarray or start a new one
            maxEndingHere = Math.max(nums[i], maxEndingHere + nums[i]);
            // Update maximum sum found so far
            maxSoFar = Math.max(maxSoFar, maxEndingHere);
        }
        
        return maxSoFar;
    }
}
```

### Time and Space Complexity
- Time Complexity: O(n)
- Space Complexity: O(n) for recursive solution, O(1) for iterative Kadane's algorithm

These dynamic programming problems cover a wide range of classic patterns and techniques. Understanding these solutions will provide a strong foundation for tackling more complex DP problems.
