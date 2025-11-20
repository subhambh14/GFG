# Classic Backtracking Problems with Solutions

Backtracking is a systematic way to iterate through all possible configurations of a search space. It's particularly useful for solving combinatorial problems where we need to find all possible combinations or arrangements that satisfy certain constraints.

## 1. Combination Sum

### Problem Description
Given an array of distinct integers `candidates` and a target integer `target`, return a list of all unique combinations of `candidates` where the chosen numbers sum to `target`. You may return the combinations in any order. The same number may be chosen from `candidates` an unlimited number of times.

### Solution

```java
class Solution {
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(candidates, target, 0, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int[] candidates, int remain, int start, 
                          List<Integer> current, List<List<Integer>> result) {
        if (remain < 0) {
            return; // Exceeded the target, backtrack
        }
        if (remain == 0) {
            // Found a valid combination
            result.add(new ArrayList<>(current));
            return;
        }
        
        for (int i = start; i < candidates.length; i++) {
            // Add the current candidate to our combination
            current.add(candidates[i]);
            
            // Continue to use current number as it can be used multiple times
            backtrack(candidates, remain - candidates[i], i, current, result);
            
            // Backtrack: remove the number from our combination
            current.remove(current.size() - 1);
        }
    }
}
```

### Time and Space Complexity
- Time Complexity: O(N^(T/M)), where N is the number of candidates, T is the target, and M is the minimum value among candidates.
- Space Complexity: O(T/M) for the recursion stack.

## 2. Combination Sum II (No Duplicates)

### Problem Description
Given a collection of candidate numbers (`candidates`) and a target number (`target`), find all unique combinations in `candidates` where the candidate numbers sum to `target`. Each number in `candidates` may only be used once in the combination.

### Solution

```java
class Solution {
    public List<List<Integer>> combinationSum2(int[] candidates, int target) {
        Arrays.sort(candidates); // Sort to handle duplicates
        List<List<Integer>> result = new ArrayList<>();
        backtrack(candidates, target, 0, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int[] candidates, int remain, int start, 
                          List<Integer> current, List<List<Integer>> result) {
        if (remain < 0) {
            return;
        }
        if (remain == 0) {
            result.add(new ArrayList<>(current));
            return;
        }
        
        for (int i = start; i < candidates.length; i++) {
            // Skip duplicates
            if (i > start && candidates[i] == candidates[i-1]) {
                continue;
            }
            
            current.add(candidates[i]);
            // Move to next index as we can't reuse the same element
            backtrack(candidates, remain - candidates[i], i + 1, current, result);
            current.remove(current.size() - 1);
        }
    }
}
```

## 3. Permutations

### Problem Description
Given an array `nums` of distinct integers, return all possible permutations. You can return the answer in any order.

### Solution

```java
class Solution {
    public List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, new ArrayList<>(), result, new boolean[nums.length]);
        return result;
    }
    
    private void backtrack(int[] nums, List<Integer> current, 
                          List<List<Integer>> result, boolean[] used) {
        if (current.size() == nums.length) {
            result.add(new ArrayList<>(current));
            return;
        }
        
        for (int i = 0; i < nums.length; i++) {
            if (used[i]) continue; // Skip if already used
            
            // Use the current number
            used[i] = true;
            current.add(nums[i]);
            
            // Recursive call
            backtrack(nums, current, result, used);
            
            // Backtrack
            current.remove(current.size() - 1);
            used[i] = false;
        }
    }
}
```

### Time and Space Complexity
- Time Complexity: O(N!), where N is the length of the array
- Space Complexity: O(N) for the recursion stack

## 4. Permutations II (With Duplicates)

### Problem Description
Given a collection of numbers, `nums`, that might contain duplicates, return all possible unique permutations in any order.

### Solution

```java
class Solution {
    public List<List<Integer>> permuteUnique(int[] nums) {
        Arrays.sort(nums); // Sort to handle duplicates
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, new ArrayList<>(), result, new boolean[nums.length]);
        return result;
    }
    
    private void backtrack(int[] nums, List<Integer> current, 
                          List<List<Integer>> result, boolean[] used) {
        if (current.size() == nums.length) {
            result.add(new ArrayList<>(current));
            return;
        }
        
        for (int i = 0; i < nums.length; i++) {
            // Skip if already used or if it's a duplicate and previous duplicate is not used
            if (used[i] || (i > 0 && nums[i] == nums[i-1] && !used[i-1])) {
                continue;
            }
            
            used[i] = true;
            current.add(nums[i]);
            
            backtrack(nums, current, result, used);
            
            current.remove(current.size() - 1);
            used[i] = false;
        }
    }
}
```

## 5. Subsets

### Problem Description
Given an integer array `nums` of unique elements, return all possible subsets (the power set). The solution set must not contain duplicate subsets.

### Solution

```java
class Solution {
    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, 0, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int[] nums, int start, List<Integer> current, 
                          List<List<Integer>> result) {
        // Add the current subset
        result.add(new ArrayList<>(current));
        
        for (int i = start; i < nums.length; i++) {
            // Include nums[i]
            current.add(nums[i]);
            
            // Generate all subsets that include nums[i]
            backtrack(nums, i + 1, current, result);
            
            // Backtrack
            current.remove(current.size() - 1);
        }
    }
}
```

### Time and Space Complexity
- Time Complexity: O(2^N), where N is the length of the array
- Space Complexity: O(N) for the recursion stack

## 6. Subsets II (With Duplicates)

### Problem Description
Given an integer array `nums` that may contain duplicates, return all possible subsets (the power set). The solution set must not contain duplicate subsets.

### Solution

```java
class Solution {
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        Arrays.sort(nums); // Sort to handle duplicates
        List<List<Integer>> result = new ArrayList<>();
        backtrack(nums, 0, new ArrayList<>(), result);
        return result;
    }
    
    private void backtrack(int[] nums, int start, List<Integer> current, 
                          List<List<Integer>> result) {
        result.add(new ArrayList<>(current));
        
        for (int i = start; i < nums.length; i++) {
            // Skip duplicates
            if (i > start && nums[i] == nums[i-1]) {
                continue;
            }
            
            current.add(nums[i]);
            backtrack(nums, i + 1, current, result);
            current.remove(current.size() - 1);
        }
    }
}
```

## 7. N-Queens

### Problem Description
The n-queens puzzle is the problem of placing `n` queens on an `n x n` chessboard such that no two queens attack each other. Given an integer `n`, return all distinct solutions to the n-queens puzzle.

### Solution

```java
class Solution {
    public List<List<String>> solveNQueens(int n) {
        List<List<String>> result = new ArrayList<>();
        char[][] board = new char[n][n];
        
        // Initialize the board
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                board[i][j] = '.';
            }
        }
        
        backtrack(board, 0, result);
        return result;
    }
    
    private void backtrack(char[][] board, int row, List<List<String>> result) {
        if (row == board.length) {
            // We've placed queens in all rows, add the solution
            result.add(constructSolution(board));
            return;
        }
        
        for (int col = 0; col < board.length; col++) {
            if (isValid(board, row, col)) {
                // Place queen
                board[row][col] = 'Q';
                
                // Try to place queens in next rows
                backtrack(board, row + 1, result);
                
                // Backtrack
                board[row][col] = '.';
            }
        }
    }
    
    private boolean isValid(char[][] board, int row, int col) {
        // Check the column
        for (int i = 0; i < row; i++) {
            if (board[i][col] == 'Q') {
                return false;
            }
        }
        
        // Check upper-left diagonal
        for (int i = row - 1, j = col - 1; i >= 0 && j >= 0; i--, j--) {
            if (board[i][j] == 'Q') {
                return false;
            }
        }
        
        // Check upper-right diagonal
        for (int i = row - 1, j = col + 1; i >= 0 && j < board.length; i--, j++) {
            if (board[i][j] == 'Q') {
                return false;
            }
        }
        
        return true;
    }
    
    private List<String> constructSolution(char[][] board) {
        List<String> solution = new ArrayList<>();
        for (int i = 0; i < board.length; i++) {
            solution.add(new String(board[i]));
        }
        return solution;
    }
}
```

### Time and Space Complexity
- Time Complexity: O(N!), where N is the board size
- Space Complexity: O(N^2) for storing the board

## 8. Sudoku Solver

### Problem Description
Write a program to solve a Sudoku puzzle by filling the empty cells. A sudoku solution must satisfy all of the following rules: Each of the digits 1-9 must occur exactly once in each row, each column, and each of the 9 3x3 sub-boxes of the grid.

### Solution

```java
class Solution {
    public void solveSudoku(char[][] board) {
        solve(board);
    }
    
    private boolean solve(char[][] board) {
        for (int row = 0; row < 9; row++) {
            for (int col = 0; col < 9; col++) {
                // Find an empty cell
                if (board[row][col] == '.') {
                    // Try placing digits 1-9
                    for (char num = '1'; num <= '9'; num++) {
                        if (isValid(board, row, col, num)) {
                            // Place the digit
                            board[row][col] = num;
                            
                            // Recursively try to solve the rest
                            if (solve(board)) {
                                return true;
                            }
                            
                            // If placing digit doesn't lead to a solution, backtrack
                            board[row][col] = '.';
                        }
                    }
                    // No valid digit found, trigger backtracking
                    return false;
                }
            }
        }
        // All cells filled
        return true;
    }
    
    private boolean isValid(char[][] board, int row, int col, char num) {
        // Check row
        for (int i = 0; i < 9; i++) {
            if (board[row][i] == num) {
                return false;
            }
        }
        
        // Check column
        for (int i = 0; i < 9; i++) {
            if (board[i][col] == num) {
                return false;
            }
        }
        
        // Check 3x3 box
        int boxRow = row - row % 3;
        int boxCol = col - col % 3;
        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++) {
                if (board[boxRow + i][boxCol + j] == num) {
                    return false;
                }
            }
        }
        
        return true;
    }
}
```

## 9. Letter Combinations of a Phone Number

### Problem Description
Given a string containing digits from 2-9 inclusive, return all possible letter combinations that the number could represent. Return the answer in any order.

### Solution

```java
class Solution {
    private static final String[] KEYS = {
        "", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"
    };
    
    public List<String> letterCombinations(String digits) {
        List<String> result = new ArrayList<>();
        if (digits == null || digits.length() == 0) {
            return result;
        }
        
        backtrack(digits, 0, new StringBuilder(), result);
        return result;
    }
    
    private void backtrack(String digits, int index, StringBuilder current, 
                          List<String> result) {
        if (index == digits.length()) {
            result.add(current.toString());
            return;
        }
        
        String letters = KEYS[digits.charAt(index) - '0'];
        for (char letter : letters.toCharArray()) {
            // Add the current letter
            current.append(letter);
            
            // Move to the next digit
            backtrack(digits, index + 1, current, result);
            
            // Backtrack
            current.deleteCharAt(current.length() - 1);
        }
    }
}
```

### Time and Space Complexity
- Time Complexity: O(4^N), where N is the length of the input string
- Space Complexity: O(N) for the recursion stack

## 10. Word Search

### Problem Description
Given an m x n grid of characters `board` and a string `word`, return `true` if `word` exists in the grid. The word can be constructed from letters of sequentially adjacent cells, where adjacent cells are horizontally or vertically neighboring. The same letter cell may not be used more than once.

### Solution

```java
class Solution {
    public boolean exist(char[][] board, String word) {
        for (int i = 0; i < board.length; i++) {
            for (int j = 0; j < board[0].length; j++) {
                if (backtrack(board, word, i, j, 0)) {
                    return true;
                }
            }
        }
        return false;
    }
    
    private boolean backtrack(char[][] board, String word, int row, int col, int index) {
        // Base cases
        if (index == word.length()) {
            return true;
        }
        
        if (row < 0 || row >= board.length || col < 0 || col >= board[0].length || 
            board[row][col] != word.charAt(index)) {
            return false;
        }
        
        // Mark the cell as visited
        char temp = board[row][col];
        board[row][col] = '#';
        
        // Try all four directions
        boolean found = backtrack(board, word, row + 1, col, index + 1) ||
                       backtrack(board, word, row - 1, col, index + 1) ||
                       backtrack(board, word, row, col + 1, index + 1) ||
                       backtrack(board, word, row, col - 1, index + 1);
        
        // Restore the cell
        board[row][col] = temp;
        
        return found;
    }
}
```

These examples demonstrate the power and versatility of backtracking to solve a wide range of combinatorial problems. By understanding these patterns, you can apply backtracking to many other similar problems.
