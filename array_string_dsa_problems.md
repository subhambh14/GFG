# Major DSA Problems for Arrays and Strings

## Table of Contents

### Arrays
1. [Two Sum](#two-sum)
2. [Three Sum](#three-sum)
3. [Container With Most Water](#container-with-most-water)
4. [Maximum Subarray (Kadane's Algorithm)](#maximum-subarray)
5. [Merge Sorted Arrays](#merge-sorted-arrays)
6. [Rotate Array](#rotate-array)
7. [Remove Duplicates from Sorted Array](#remove-duplicates-from-sorted-array)
8. [Find Missing Number](#find-missing-number)
9. [Search in Rotated Sorted Array](#search-in-rotated-sorted-array)
10. [Maximum Product Subarray](#maximum-product-subarray)
11. [Best Time to Buy and Sell Stock](#best-time-to-buy-and-sell-stock)
12. [Majority Element (Boyer-Moore Voting Algorithm)](#majority-element)
13. [Find All Duplicates in an Array](#find-all-duplicates-in-an-array)
14. [Next Permutation](#next-permutation)
15. [Jump Game](#jump-game)
16. [Sort Colors (Dutch National Flag Algorithm)](#sort-colors)
17. [Sliding Window Maximum](#sliding-window-maximum)
18. [Spiral Matrix](#spiral-matrix)
19. [Subarray Sum Equals K](#subarray-sum-equals-k)
20. [Pascal's Triangle](#pascals-triangle)

### Strings
21. [Valid Anagram](#valid-anagram)
22. [Longest Substring Without Repeating Characters](#longest-substring-without-repeating-characters)
23. [Longest Palindromic Substring](#longest-palindromic-substring)
24. [Valid Parentheses](#valid-parentheses)
25. [Group Anagrams](#group-anagrams)
26. [String to Integer (atoi)](#string-to-integer-atoi)
27. [Count and Say](#count-and-say)
28. [Implement strStr() (KMP Algorithm)](#implement-strstr)
29. [Longest Common Prefix](#longest-common-prefix)
30. [Palindrome Permutation](#palindrome-permutation)
31. [Palindromic Substrings](#palindromic-substrings)
32. [Minimum Window Substring](#minimum-window-substring)
33. [Edit Distance (Levenshtein Distance)](#edit-distance)
34. [Regular Expression Matching](#regular-expression-matching)
35. [Decode Ways](#decode-ways)
36. [Reverse Words in a String](#reverse-words-in-a-string)
37. [String Compression](#string-compression)
38. [Wildcard Matching](#wildcard-matching)
39. [Longest Repeating Character Replacement](#longest-repeating-character-replacement)
40. [Integer to Roman](#integer-to-roman)

---

## Arrays

### Two Sum

**Problem:** Given an array of integers `nums` and an integer `target`, return indices of the two numbers such that they add up to `target`.

```java
public int[] twoSum(int[] nums, int target) {
    HashMap<Integer, Integer> map = new HashMap<>();
    
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (map.containsKey(complement)) {
            return new int[] { map.get(complement), i };
        }
        map.put(nums[i], i);
    }
    
    return new int[] {};
}
```

### Three Sum

**Problem:** Given an array `nums` of n integers, find all unique triplets in the array which gives the sum of zero.

```java
public List<List<Integer>> threeSum(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    if (nums.length < 3) return result;
    
    Arrays.sort(nums);
    
    for (int i = 0; i < nums.length - 2; i++) {
        // Skip duplicates
        if (i > 0 && nums[i] == nums[i-1]) continue;
        
        int left = i + 1;
        int right = nums.length - 1;
        
        while (left < right) {
            int sum = nums[i] + nums[left] + nums[right];
            
            if (sum < 0) {
                left++;
            } else if (sum > 0) {
                right--;
            } else {
                // Found a triplet
                result.add(Arrays.asList(nums[i], nums[left], nums[right]));
                
                // Skip duplicates
                while (left < right && nums[left] == nums[left+1]) left++;
                while (left < right && nums[right] == nums[right-1]) right--;
                
                left++;
                right--;
            }
        }
    }
    
    return result;
}
```

### Container With Most Water

**Problem:** Given n non-negative integers `a1, a2, ..., an`, where each represents a point at coordinate `(i, ai)`. n vertical lines are drawn such that the two endpoints of the line i is at `(i, ai)` and `(i, 0)`. Find two lines, which together with the x-axis forms a container, such that the container contains the most water.

```java
public int maxArea(int[] height) {
    int maxWater = 0;
    int left = 0;
    int right = height.length - 1;
    
    while (left < right) {
        int h = Math.min(height[left], height[right]);
        int w = right - left;
        maxWater = Math.max(maxWater, h * w);
        
        if (height[left] < height[right]) {
            left++;
        } else {
            right--;
        }
    }
    
    return maxWater;
}
```

### Maximum Subarray

**Problem:** Given an integer array `nums`, find the contiguous subarray (containing at least one number) which has the largest sum and return its sum. (Kadane's Algorithm)

```java
public int maxSubArray(int[] nums) {
    int maxSum = nums[0];
    int currentSum = nums[0];
    
    for (int i = 1; i < nums.length; i++) {
        currentSum = Math.max(nums[i], currentSum + nums[i]);
        maxSum = Math.max(maxSum, currentSum);
    }
    
    return maxSum;
}
```

### Merge Sorted Arrays

**Problem:** Given two sorted integer arrays `nums1` and `nums2`, merge `nums2` into `nums1` as one sorted array.

```java
public void merge(int[] nums1, int m, int[] nums2, int n) {
    int p1 = m - 1;
    int p2 = n - 1;
    int p = m + n - 1;
    
    while (p1 >= 0 && p2 >= 0) {
        if (nums1[p1] > nums2[p2]) {
            nums1[p] = nums1[p1];
            p1--;
        } else {
            nums1[p] = nums2[p2];
            p2--;
        }
        p--;
    }
    
    // Copy remaining elements from nums2 to nums1
    System.arraycopy(nums2, 0, nums1, 0, p2 + 1);
}
```

### Rotate Array

**Problem:** Given an array, rotate the array to the right by k steps, where k is non-negative.

```java
public void rotate(int[] nums, int k) {
    k %= nums.length;
    
    // Reverse the entire array
    reverse(nums, 0, nums.length - 1);
    // Reverse the first k elements
    reverse(nums, 0, k - 1);
    // Reverse the remaining elements
    reverse(nums, k, nums.length - 1);
}

private void reverse(int[] nums, int start, int end) {
    while (start < end) {
        int temp = nums[start];
        nums[start] = nums[end];
        nums[end] = temp;
        start++;
        end--;
    }
}
```

### Remove Duplicates from Sorted Array

**Problem:** Given a sorted array `nums`, remove the duplicates in-place such that each element appears only once and returns the new length.

```java
public int removeDuplicates(int[] nums) {
    if (nums.length == 0) return 0;
    
    int i = 0;
    for (int j = 1; j < nums.length; j++) {
        if (nums[j] != nums[i]) {
            i++;
            nums[i] = nums[j];
        }
    }
    
    return i + 1;
}
```

### Find Missing Number

**Problem:** Given an array containing n distinct numbers taken from `0, 1, 2, ..., n`, find the one that is missing from the array.

```java
public int missingNumber(int[] nums) {
    int n = nums.length;
    int expectedSum = n * (n + 1) / 2;
    int actualSum = 0;
    
    for (int num : nums) {
        actualSum += num;
    }
    
    return expectedSum - actualSum;
}
```

### Search in Rotated Sorted Array

**Problem:** Given a rotated sorted array `nums` and a target value, return the index if the target is found. If not, return -1.

```java
public int search(int[] nums, int target) {
    int left = 0;
    int right = nums.length - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (nums[mid] == target) {
            return mid;
        }
        
        // Check if the left side is sorted
        if (nums[left] <= nums[mid]) {
            // Check if target is in the left sorted portion
            if (nums[left] <= target && target < nums[mid]) {
                right = mid - 1;
            } else {
                left = mid + 1;
            }
        } 
        // Right side is sorted
        else {
            // Check if target is in the right sorted portion
            if (nums[mid] < target && target <= nums[right]) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
    }
    
    return -1;
}
```

### Maximum Product Subarray

**Problem:** Given an integer array `nums`, find the contiguous subarray within an array which has the largest product.

```java
public int maxProduct(int[] nums) {
    if (nums.length == 0) return 0;
    
    int maxSoFar = nums[0];
    int minSoFar = nums[0];
    int result = maxSoFar;
    
    for (int i = 1; i < nums.length; i++) {
        int curr = nums[i];
        int tempMax = Math.max(curr, Math.max(maxSoFar * curr, minSoFar * curr));
        minSoFar = Math.min(curr, Math.min(maxSoFar * curr, minSoFar * curr));
        
        maxSoFar = tempMax;
        result = Math.max(maxSoFar, result);
    }
    
    return result;
}
```

### Best Time to Buy and Sell Stock

**Problem:** You are given an array `prices` where `prices[i]` is the price of a given stock on the ith day. You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock.

```java
public int maxProfit(int[] prices) {
    if (prices.length == 0) return 0;
    
    int minPrice = prices[0];
    int maxProfit = 0;
    
    for (int i = 1; i < prices.length; i++) {
        if (prices[i] < minPrice) {
            minPrice = prices[i];
        } else {
            maxProfit = Math.max(maxProfit, prices[i] - minPrice);
        }
    }
    
    return maxProfit;
}
```

### Majority Element

**Problem:** Given an array of size n, find the majority element. The majority element is the element that appears more than ⌊n/2⌋ times. (Boyer-Moore Voting Algorithm)

```java
public int majorityElement(int[] nums) {
    int count = 0;
    Integer candidate = null;
    
    for (int num : nums) {
        if (count == 0) {
            candidate = num;
        }
        
        count += (num == candidate) ? 1 : -1;
    }
    
    return candidate;
}
```

### Find All Duplicates in an Array

**Problem:** Given an array of integers, 1 ≤ a[i] ≤ n (n = size of array), some elements appear twice and others appear once. Find all the elements that appear twice in this array.

```java
public List<Integer> findDuplicates(int[] nums) {
    List<Integer> result = new ArrayList<>();
    
    for (int i = 0; i < nums.length; i++) {
        int index = Math.abs(nums[i]) - 1;
        if (nums[index] < 0) {
            result.add(Math.abs(nums[i]));
        } else {
            nums[index] = -nums[index];
        }
    }
    
    return result;
}
```

### Next Permutation

**Problem:** Implement next permutation, which rearranges numbers into the lexicographically next greater permutation of numbers.

```java
public void nextPermutation(int[] nums) {
    // Find the first decreasing element from the right
    int i = nums.length - 2;
    while (i >= 0 && nums[i] >= nums[i + 1]) {
        i--;
    }
    
    if (i >= 0) {
        // Find the element just larger than nums[i]
        int j = nums.length - 1;
        while (nums[j] <= nums[i]) {
            j--;
        }
        swap(nums, i, j);
    }
    
    // Reverse the subarray starting at i+1
    reverse(nums, i + 1, nums.length - 1);
}

private void swap(int[] nums, int i, int j) {
    int temp = nums[i];
    nums[i] = nums[j];
    nums[j] = temp;
}

private void reverse(int[] nums, int start, int end) {
    while (start < end) {
        swap(nums, start, end);
        start++;
        end--;
    }
}
```

### Jump Game

**Problem:** Given an array of non-negative integers, you are initially positioned at the first index of the array. Each element in the array represents your maximum jump length at that position. Determine if you are able to reach the last index.

```java
public boolean canJump(int[] nums) {
    int maxReach = 0;
    
    for (int i = 0; i < nums.length; i++) {
        // If we can't reach the current position, return false
        if (i > maxReach) {
            return false;
        }
        
        maxReach = Math.max(maxReach, i + nums[i]);
        
        // If we can already reach the end, return true
        if (maxReach >= nums.length - 1) {
            return true;
        }
    }
    
    return true;
}
```

### Sort Colors

**Problem:** Given an array with n objects colored red, white or blue, sort them in-place so that objects of the same color are adjacent. Here, we will use the integers 0, 1, and 2 to represent the color red, white, and blue respectively. (Dutch National Flag Algorithm)

```java
public void sortColors(int[] nums) {
    int left = 0;       // boundary for 0s
    int right = nums.length - 1;  // boundary for 2s
    int current = 0;    // current element
    
    while (current <= right) {
        if (nums[current] == 0) {
            swap(nums, left, current);
            left++;
            current++;
        } else if (nums[current] == 2) {
            swap(nums, current, right);
            right--;
        } else { // nums[current] == 1
            current++;
        }
    }
}

private void swap(int[] nums, int i, int j) {
    int temp = nums[i];
    nums[i] = nums[j];
    nums[j] = temp;
}
```

### Sliding Window Maximum

**Problem:** Given an array `nums` and a sliding window of size k that is moving from the left of the array to the right, return the maximum element in each window.

```java
public int[] maxSlidingWindow(int[] nums, int k) {
    if (nums == null || k <= 0) {
        return new int[0];
    }
    
    int n = nums.length;
    int[] result = new int[n - k + 1];
    Deque<Integer> deque = new ArrayDeque<>();
    
    for (int i = 0; i < nums.length; i++) {
        // Remove elements outside the current window
        while (!deque.isEmpty() && deque.peek() < i - k + 1) {
            deque.poll();
        }
        
        // Remove smaller elements as they are not needed
        while (!deque.isEmpty() && nums[deque.peekLast()] < nums[i]) {
            deque.pollLast();
        }
        
        deque.offer(i);
        
        // Start storing results when the first window is complete
        if (i >= k - 1) {
            result[i - k + 1] = nums[deque.peek()];
        }
    }
    
    return result;
}
```

### Spiral Matrix

**Problem:** Given an m x n matrix, return all elements of the matrix in spiral order.

```java
public List<Integer> spiralOrder(int[][] matrix) {
    List<Integer> result = new ArrayList<>();
    if (matrix == null || matrix.length == 0) {
        return result;
    }
    
    int rows = matrix.length;
    int cols = matrix[0].length;
    int top = 0, bottom = rows - 1;
    int left = 0, right = cols - 1;
    
    while (top <= bottom && left <= right) {
        // Traverse right
        for (int j = left; j <= right; j++) {
            result.add(matrix[top][j]);
        }
        top++;
        
        // Traverse down
        for (int i = top; i <= bottom; i++) {
            result.add(matrix[i][right]);
        }
        right--;
        
        // Traverse left
        if (top <= bottom) {
            for (int j = right; j >= left; j--) {
                result.add(matrix[bottom][j]);
            }
            bottom--;
        }
        
        // Traverse up
        if (left <= right) {
            for (int i = bottom; i >= top; i--) {
                result.add(matrix[i][left]);
            }
            left++;
        }
    }
    
    return result;
}
```

### Subarray Sum Equals K

**Problem:** Given an array of integers and an integer k, find the total number of continuous subarrays whose sum equals to k.

```java
public int subarraySum(int[] nums, int k) {
    HashMap<Integer, Integer> map = new HashMap<>();
    map.put(0, 1); // Empty subarray
    
    int sum = 0;
    int count = 0;
    
    for (int num : nums) {
        sum += num;
        if (map.containsKey(sum - k)) {
            count += map.get(sum - k);
        }
        map.put(sum, map.getOrDefault(sum, 0) + 1);
    }
    
    return count;
}
```

### Pascal's Triangle

**Problem:** Given a non-negative integer numRows, generate the first numRows of Pascal's triangle.

```java
public List<List<Integer>> generate(int numRows) {
    List<List<Integer>> triangle = new ArrayList<>();
    
    if (numRows == 0) {
        return triangle;
    }
    
    // First row is always [1]
    triangle.add(Arrays.asList(1));
    
    for (int i = 1; i < numRows; i++) {
        List<Integer> row = new ArrayList<>();
        List<Integer> prevRow = triangle.get(i - 1);
        
        // First element is always 1
        row.add(1);
        
        // Middle elements
        for (int j = 1; j < i; j++) {
            row.add(prevRow.get(j - 1) + prevRow.get(j));
        }
        
        // Last element is always 1
        row.add(1);
        
        triangle.add(row);
    }
    
    return triangle;
}
```

## Strings

### Valid Anagram

**Problem:** Given two strings s and t, write a function to determine if t is an anagram of s.

```java
public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) {
        return false;
    }
    
    int[] count = new int[26];
    
    for (int i = 0; i < s.length(); i++) {
        count[s.charAt(i) - 'a']++;
        count[t.charAt(i) - 'a']--;
    }
    
    for (int num : count) {
        if (num != 0) {
            return false;
        }
    }
    
    return true;
}
```

### Longest Substring Without Repeating Characters

**Problem:** Given a string, find the length of the longest substring without repeating characters.

```java
public int lengthOfLongestSubstring(String s) {
    int n = s.length();
    int maxLength = 0;
    Map<Character, Integer> charMap = new HashMap<>();
    
    // Sliding window approach
    for (int j = 0, i = 0; j < n; j++) {
        if (charMap.containsKey(s.charAt(j))) {
            i = Math.max(charMap.get(s.charAt(j)) + 1, i);
        }
        maxLength = Math.max(maxLength, j - i + 1);
        charMap.put(s.charAt(j), j);
    }
    
    return maxLength;
}
```

### Longest Palindromic Substring

**Problem:** Given a string s, find the longest palindromic substring in s.

```java
public String longestPalindrome(String s) {
    if (s == null || s.length() < 1) return "";
    
    int start = 0, end = 0;
    
    for (int i = 0; i < s.length(); i++) {
        // Consider odd length palindromes
        int len1 = expandAroundCenter(s, i, i);
        // Consider even length palindromes
        int len2 = expandAroundCenter(s, i, i + 1);
        int len = Math.max(len1, len2);
        
        if (len > end - start) {
            start = i - (len - 1) / 2;
            end = i + len / 2;
        }
    }
    
    return s.substring(start, end + 1);
}

private int expandAroundCenter(String s, int left, int right) {
    while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
        left--;
        right++;
    }
    return right - left - 1;
}
```

### Valid Parentheses

**Problem:** Given a string containing just the characters '(', ')', '{', '}', '[' and ']', determine if the input string is valid.

```java
public boolean isValid(String s) {
    Stack<Character> stack = new Stack<>();
    
    for (char c : s.toCharArray()) {
        if (c == '(' || c == '[' || c == '{') {
            stack.push(c);
        } else {
            if (stack.isEmpty()) {
                return false;
            }
            
            char top = stack.pop();
            if ((c == ')' && top != '(') || 
                (c == ']' && top != '[') || 
                (c == '}' && top != '{')) {
                return false;
            }
        }
    }
    
    return stack.isEmpty();
}
```

### Group Anagrams

**Problem:** Given an array of strings, group anagrams together.

```java
public List<List<String>> groupAnagrams(String[] strs) {
    if (strs == null || strs.length == 0) {
        return new ArrayList<>();
    }
    
    Map<String, List<String>> map = new HashMap<>();
    
    for (String s : strs) {
        char[] chars = s.toCharArray();
        Arrays.sort(chars);
        String key = String.valueOf(chars);
        
        if (!map.containsKey(key)) {
            map.put(key, new ArrayList<>());
        }
        map.get(key).add(s);
    }
    
    return new ArrayList<>(map.values());
}
```

### String to Integer (atoi)

**Problem:** Implement the `myAtoi(string s)` function, which converts a string to a 32-bit signed integer.

```java
public int myAtoi(String s) {
    if (s == null || s.length() == 0) {
        return 0;
    }
    
    int index = 0;
    int sign = 1;
    int result = 0;
    
    // Skip leading whitespace
    while (index < s.length() && s.charAt(index) == ' ') {
        index++;
    }
    
    // Check sign
    if (index < s.length() && (s.charAt(index) == '+' || s.charAt(index) == '-')) {
        sign = s.charAt(index) == '-' ? -1 : 1;
        index++;
    }
    
    // Convert digits
    while (index < s.length() && Character.isDigit(s.charAt(index))) {
        int digit = s.charAt(index) - '0';
        
        // Check for overflow
        if (result > Integer.MAX_VALUE / 10 || 
            (result == Integer.MAX_VALUE / 10 && digit > Integer.MAX_VALUE % 10)) {
            return sign == 1 ? Integer.MAX_VALUE : Integer.MIN_VALUE;
        }
        
        result = result * 10 + digit;
        index++;
    }
    
    return sign * result;
}
```

### Count and Say

**Problem:** The count-and-say sequence is a sequence of digit strings defined by the recursive formula. Given a positive integer n, return the nth term of the count-and-say sequence.

```java
public String countAndSay(int n) {
    if (n == 1) {
        return "1";
    }
    
    String prev = countAndSay(n - 1);
    StringBuilder result = new StringBuilder();
    
    int count = 1;
    char current = prev.charAt(0);
    
    for (int i = 1; i < prev.length(); i++) {
        if (prev.charAt(i) == current) {
            count++;
        } else {
            result.append(count).append(current);
            current = prev.charAt(i);
            count = 1;
        }
    }
    
    result.append(count).append(current);
    return result.toString();
}
```

### Implement strStr()

**Problem:** Implement strStr(). Return the index of the first occurrence of needle in haystack, or -1 if needle is not part of haystack. (KMP Algorithm for efficient implementation)

```java
public int strStr(String haystack, String needle) {
    if (needle.isEmpty()) {
        return 0;
    }
    
    int m = haystack.length();
    int n = needle.length();
    
    // Compute longest prefix suffix array
    int[] lps = computeLPS(needle);
    
    int i = 0; // index for haystack
    int j = 0; // index for needle
    
    while (i < m) {
        if (needle.charAt(j) == haystack.charAt(i)) {
            i++;
            j++;
        }
        
        if (j == n) {
            return i - j;
        } else if (i < m && needle.charAt(j) != haystack.charAt(i)) {
            if (j != 0) {
                j = lps[j - 1];
            } else {
                i++;
            }
        }
    }
    
    return -1;
}

private int[] computeLPS(String needle) {
    int n = needle.length();
    int[] lps = new int[n];
    
    int len = 0;
    int i = 1;
    
    while (i < n) {
        if (needle.charAt(i) == needle.charAt(len)) {
            len++;
            lps[i] = len;
            i++;
        } else {
            if (len != 0) {
                len = lps[len - 1];
            } else {
                lps[i] = 0;
                i++;
            }
        }
    }
    
    return lps;
}
```

### Longest Common Prefix

**Problem:** Write a function to find the longest common prefix string amongst an array of strings.

```java
public String longestCommonPrefix(String[] strs) {
    if (strs == null || strs.length == 0) {
        return "";
    }
    
    // Take first string as reference
    String prefix = strs[0];
    
    for (int i = 1; i < strs.length; i++) {
        // Find common prefix between prefix so far and current string
        while (strs[i].indexOf(prefix) != 0) {
            prefix = prefix.substring(0, prefix.length() - 1);
            if (prefix.isEmpty()) {
                return "";
            }
        }
    }
    
    return prefix;
}
```

### Palindrome Permutation

**Problem:** Given a string, determine if a permutation of the string could form a palindrome.

```java
public boolean canPermutePalindrome(String s) {
    HashMap<Character, Integer> map = new HashMap<>();
    
    // Count character frequencies
    for (char c : s.toCharArray()) {
        map.put(c, map.getOrDefault(c, 0) + 1);
    }
    
    // Count characters with odd frequencies
    int oddCount = 0;
    for (int count : map.values()) {
        if (count % 2 != 0) {
            oddCount++;
        }
    }
    
    // For palindrome, at most one character can have odd frequency
    return oddCount <= 1;
}
```

### Palindromic Substrings

**Problem:** Given a string, your task is to count how many palindromic substrings in this string.

```java
public int countSubstrings(String s) {
    int count = 0;
    
    for (int i = 0; i < s.length(); i++) {
        // Count odd length palindromes
        count += expandAroundCenter(s, i, i);
        // Count even length palindromes
        count += expandAroundCenter(s, i, i + 1);
    }
    
    return count;
}

private int expandAroundCenter(String s, int left, int right) {
    int count = 0;
    
    while (left >= 0 && right < s.length() && s.charAt(left) == s.charAt(right)) {
        count++;
        left--;
        right++;
    }
    
    return count;
}
```

### Minimum Window Substring

**Problem:** Given two strings `s` and `t`, return the minimum window in `s` which will contain all the characters in `t`. If there is no such window in `s` that covers all characters in `t`, return the empty string `""`.

```java
public String minWindow(String s, String t) {
    if (s.isEmpty() || t.isEmpty()) {
        return "";
    }
    
    // Character frequencies in t
    Map<Character, Integer> targetMap = new HashMap<>();
    for (char c : t.toCharArray()) {
        targetMap.put(c, targetMap.getOrDefault(c, 0) + 1);
    }
    
    int required = targetMap.size(); // Number of unique characters in t
    int formed = 0; // Number of unique characters matched in window
    int left = 0, right = 0;
    
    // Window character frequencies
    Map<Character, Integer> windowMap = new HashMap<>();
    
    // Result variables
    int[] result = {-1, 0, 0}; // [window_size, left, right]
    
    while (right < s.length()) {
        char c = s.charAt(right);
        windowMap.put(c, windowMap.getOrDefault(c, 0) + 1);
        
        // Check if we've matched the required frequency of this character
        if (targetMap.containsKey(c) && windowMap.get(c).intValue() == targetMap.get(c).intValue()) {
            formed++;
        }
        
        // Try to minimize the window by moving left pointer
        while (left <= right && formed == required) {
            c = s.charAt(left);
            
            // Update minimum window
            if (result[0] == -1 || right - left + 1 < result[0]) {
                result[0] = right - left + 1;
                result[1] = left;
                result[2] = right;
            }
            
            // Remove left character from window
            windowMap.put(c, windowMap.get(c) - 1);
            if (targetMap.containsKey(c) && windowMap.get(c) < targetMap.get(c)) {
                formed--;
            }
            
            left++;
        }
        
        right++;
    }
    
    return result[0] == -1 ? "" : s.substring(result[1], result[2] + 1);
}
```

### Edit Distance

**Problem:** Given two strings `word1` and `word2`, return the minimum number of operations required to convert `word1` to `word2`. Operations allowed are: insert a character, delete a character, or replace a character.

```java
public int minDistance(String word1, String word2) {
    int m = word1.length();
    int n = word2.length();
    
    // dp[i][j] represents min operations to convert word1[0...i-1] to word2[0...j-1]
    int[][] dp = new int[m + 1][n + 1];
    
    // Base cases
    for (int i = 0; i <= m; i++) {
        dp[i][0] = i;  // Delete all characters from word1
    }
    
    for (int j = 0; j <= n; j++) {
        dp[0][j] = j;  // Insert all characters from word2
    }
    
    // Fill the dp table
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1.charAt(i - 1) == word2.charAt(j - 1)) {
                dp[i][j] = dp[i - 1][j - 1];  // No operation needed
            } else {
                dp[i][j] = 1 + Math.min(dp[i - 1][j - 1],  // Replace
                              Math.min(dp[i - 1][j],       // Delete
                                       dp[i][j - 1]));     // Insert
            }
        }
    }
    
    return dp[m][n];
}
```

### Regular Expression Matching

**Problem:** Given an input string `s` and a pattern `p`, implement regular expression matching with support for '.' and '*'.

```java
public boolean isMatch(String s, String p) {
    int m = s.length();
    int n = p.length();
    
    // dp[i][j] indicates if s[0...i-1] matches p[0...j-1]
    boolean[][] dp = new boolean[m + 1][n + 1];
    
    // Empty pattern matches empty string
    dp[0][0] = true;
    
    // Handle patterns like a*, a*b*, etc.
    for (int j = 1; j <= n; j++) {
        if (p.charAt(j - 1) == '*') {
            dp[0][j] = dp[0][j - 2];
        }
    }
    
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            char pc = p.charAt(j - 1);
            char sc = s.charAt(i - 1);
            
            if (pc == '*') {
                // Zero occurrence of the character before *
                dp[i][j] = dp[i][j - 2];
                
                // Character before * matches current character in s
                if (p.charAt(j - 2) == '.' || p.charAt(j - 2) == sc) {
                    dp[i][j] = dp[i][j] || dp[i - 1][j];
                }
            } else if (pc == '.' || pc == sc) {
                dp[i][j] = dp[i - 1][j - 1];
            }
        }
    }
    
    return dp[m][n];
}
```

### Decode Ways

**Problem:** A message containing letters from A-Z can be encoded as numbers. Given a non-empty string of digits, determine the total number of ways to decode it.

```java
public int numDecodings(String s) {
    if (s == null || s.length() == 0 || s.charAt(0) == '0') {
        return 0;
    }
    
    int n = s.length();
    int[] dp = new int[n + 1];
    dp[0] = 1;
    dp[1] = s.charAt(0) == '0' ? 0 : 1;
    
    for (int i = 2; i <= n; i++) {
        int oneDigit = Integer.parseInt(s.substring(i - 1, i));
        int twoDigits = Integer.parseInt(s.substring(i - 2, i));
        
        if (oneDigit >= 1) {
            dp[i] += dp[i - 1];
        }
        
        if (twoDigits >= 10 && twoDigits <= 26) {
            dp[i] += dp[i - 2];
        }
    }
    
    return dp[n];
}
```

### Reverse Words in a String

**Problem:** Given an input string, reverse the order of the words.

```java
public String reverseWords(String s) {
    if (s == null) return null;
    
    // Split by spaces and filter out empty strings
    String[] words = s.trim().split("\\s+");
    StringBuilder result = new StringBuilder();
    
    // Append words in reverse order
    for (int i = words.length - 1; i >= 0; i--) {
        result.append(words[i]);
        if (i > 0) {
            result.append(" ");
        }
    }
    
    return result.toString();
}
```

### String Compression

**Problem:** Implement a method to perform basic string compression using the counts of repeated characters.

```java
public String compress(String s) {
    if (s == null || s.length() <= 1) {
        return s;
    }
    
    StringBuilder compressed = new StringBuilder();
    int count = 1;
    char current = s.charAt(0);
    
    for (int i = 1; i < s.length(); i++) {
        if (s.charAt(i) == current) {
            count++;
        } else {
            compressed.append(current).append(count);
            current = s.charAt(i);
            count = 1;
        }
    }
    
    // Don't forget the last character
    compressed.append(current).append(count);
    
    // Return the original string if the compressed string is not smaller
    return compressed.length() < s.length() ? compressed.toString() : s;
}
```

### Wildcard Matching

**Problem:** Given an input string (`s`) and a pattern (`p`), implement wildcard pattern matching with support for '?' and '*'.

```java
public boolean isMatch(String s, String p) {
    int sLen = s.length();
    int pLen = p.length();
    
    // dp[i][j] means whether s[0...i-1] matches p[0...j-1]
    boolean[][] dp = new boolean[sLen + 1][pLen + 1];
    dp[0][0] = true;
    
    // Match empty string with patterns like "*", "**", etc.
    for (int j = 1; j <= pLen; j++) {
        if (p.charAt(j - 1) == '*') {
            dp[0][j] = dp[0][j - 1];
        }
    }
    
    for (int i = 1; i <= sLen; i++) {
        for (int j = 1; j <= pLen; j++) {
            if (p.charAt(j - 1) == '*') {
                // Two cases: 
                // 1. '*' matches no character in s: dp[i][j-1]
                // 2. '*' matches at least one character in s: dp[i-1][j]
                dp[i][j] = dp[i][j - 1] || dp[i - 1][j];
            } else if (p.charAt(j - 1) == '?' || p.charAt(j - 1) == s.charAt(i - 1)) {
                dp[i][j] = dp[i - 1][j - 1];
            }
        }
    }
    
    return dp[sLen][pLen];
}
```

### Longest Repeating Character Replacement

**Problem:** Given a string `s` and an integer `k`, return the length of the longest substring containing the same letter you can get after replacing at most `k` characters.

```java
public int characterReplacement(String s, int k) {
    int[] frequency = new int[26];
    int maxLength = 0;
    int maxFrequency = 0;
    int left = 0;
    
    for (int right = 0; right < s.length(); right++) {
        frequency[s.charAt(right) - 'A']++;
        
        // Track the highest frequency in the current window
        maxFrequency = Math.max(maxFrequency, frequency[s.charAt(right) - 'A']);
        
        // If invalid window (more than k replacements needed)
        if (right - left + 1 - maxFrequency > k) {
            frequency[s.charAt(left) - 'A']--;
            left++;
        }
        
        maxLength = Math.max(maxLength, right - left + 1);
    }
    
    return maxLength;
}
```

### Integer to Roman

**Problem:** Given an integer, convert it to a roman numeral.

```java
public String intToRoman(int num) {
    // Define symbol values in descending order
    int[] values = {1000, 900, 500, 400, 100, 90, 50, 40, 10, 9, 5, 4, 1};
    String[] symbols = {"M", "CM", "D", "CD", "C", "XC", "L", "XL", "X", "IX", "V", "IV", "I"};
    
    StringBuilder result = new StringBuilder();
    
    // Process each value-symbol pair
    for (int i = 0; i < values.length; i++) {
        // Add the symbol as many times as possible
        while (num >= values[i]) {
            num -= values[i];
            result.append(symbols[i]);
        }
    }
    
    return result.toString();
}
```

## Additional Array and String Problems

### Trapping Rain Water

**Problem:** Given n non-negative integers representing an elevation map where the width of each bar is 1, compute how much water it can trap after raining.

```java
public int trap(int[] height) {
    if (height == null || height.length < 3) {
        return 0;
    }
    
    int left = 0, right = height.length - 1;
    int leftMax = 0, rightMax = 0;
    int water = 0;
    
    while (left < right) {
        if (height[left] < height[right]) {
            if (height[left] >= leftMax) {
                leftMax = height[left];
            } else {
                water += leftMax - height[left];
            }
            left++;
        } else {
            if (height[right] >= rightMax) {
                rightMax = height[right];
            } else {
                water += rightMax - height[right];
            }
            right--;
        }
    }
    
    return water;
}
```

### Product of Array Except Self

**Problem:** Given an integer array `nums`, return an array `answer` such that `answer[i]` is equal to the product of all the elements of `nums` except `nums[i]`.

```java
public int[] productExceptSelf(int[] nums) {
    int n = nums.length;
    int[] result = new int[n];
    
    // Calculate left products
    int leftProduct = 1;
    for (int i = 0; i < n; i++) {
        result[i] = leftProduct;
        leftProduct *= nums[i];
    }
    
    // Multiply with right products
    int rightProduct = 1;
    for (int i = n - 1; i >= 0; i--) {
        result[i] *= rightProduct;
        rightProduct *= nums[i];
    }
    
    return result;
}
```

### Word Search

**Problem:** Given a 2D board and a word, find if the word exists in the grid.

```java
public boolean exist(char[][] board, String word) {
    for (int i = 0; i < board.length; i++) {
        for (int j = 0; j < board[0].length; j++) {
            if (dfs(board, i, j, word, 0)) {
                return true;
            }
        }
    }
    return false;
}

private boolean dfs(char[][] board, int i, int j, String word, int index) {
    if (index == word.length()) {
        return true;
    }
    
    if (i < 0 || i >= board.length || j < 0 || j >= board[0].length || 
        board[i][j] != word.charAt(index)) {
        return false;
    }
    
    char temp = board[i][j];
    board[i][j] = '#'; // Mark as visited
    
    boolean found = dfs(board, i + 1, j, word, index + 1) ||
                    dfs(board, i - 1, j, word, index + 1) ||
                    dfs(board, i, j + 1, word, index + 1) ||
                    dfs(board, i, j - 1, word, index + 1);
    
    board[i][j] = temp; // Restore the cell
    return found;
}
```

### Palindrome Pairs

**Problem:** Given a list of unique words, return all the pairs of distinct indices `(i, j)` in the given list, so that the concatenation of the two words `words[i] + words[j]` is a palindrome.

```java
public List<List<Integer>> palindromePairs(String[] words) {
    List<List<Integer>> result = new ArrayList<>();
    if (words == null || words.length < 2) {
        return result;
    }
    
    // Create a map of word to its index
    Map<String, Integer> wordMap = new HashMap<>();
    for (int i = 0; i < words.length; i++) {
        wordMap.put(words[i], i);
    }
    
    for (int i = 0; i < words.length; i++) {
        String word = words[i];
        
        // Check for empty string case
        if (word.isEmpty()) {
            for (int j = 0; j < words.length; j++) {
                if (i != j && isPalindrome(words[j], 0, words[j].length() - 1)) {
                    result.add(Arrays.asList(i, j));
                    result.add(Arrays.asList(j, i));
                }
            }
            continue;
        }
        
        // Check if reverse of word exists
        String reversed = new StringBuilder(word).reverse().toString();
        if (wordMap.containsKey(reversed) && wordMap.get(reversed) != i) {
            result.add(Arrays.asList(i, wordMap.get(reversed)));
        }
        
        // Check for partial palindromes
        for (int j = 1; j < word.length(); j++) {
            // Check if word[0:j-1] is palindrome, then look for word[j:end] reversed
            if (isPalindrome(word, 0, j - 1)) {
                String target = new StringBuilder(word.substring(j)).reverse().toString();
                if (wordMap.containsKey(target)) {
                    result.add(Arrays.asList(wordMap.get(target), i));
                }
            }
            
            // Check if word[j:end] is palindrome, then look for word[0:j-1] reversed
            if (isPalindrome(word, j, word.length() - 1)) {
                String target = new StringBuilder(word.substring(0, j)).reverse().toString();
                if (wordMap.containsKey(target)) {
                    result.add(Arrays.asList(i, wordMap.get(target)));
                }
            }
        }
    }
    
    return result;
}

private boolean isPalindrome(String s, int start, int end) {
    while (start < end) {
        if (s.charAt(start++) != s.charAt(end--)) {
            return false;
        }
    }
    return true;
}
```

### Text Justification

**Problem:** Given an array of strings `words` and a width `maxWidth`, format the text such that each line has exactly `maxWidth` characters and is fully justified.

```java
public List<String> fullJustify(String[] words, int maxWidth) {
    List<String> result = new ArrayList<>();
    int index = 0;
    
    while (index < words.length) {
        int lineLength = words[index].length();
        int lastWord = index;
        
        // Find words that fit in this line
        while (lastWord + 1 < words.length && 
               lineLength + words[lastWord + 1].length() + 1 <= maxWidth) {
            lastWord++;
            lineLength += words[lastWord].length() + 1; // +1 for space
        }
        
        StringBuilder line = new StringBuilder();
        int wordsInLine = lastWord - index + 1;
        
        // Last line handling (left justified)
        if (lastWord == words.length - 1 || wordsInLine == 1) {
            line.append(words[index]);
            for (int i = index + 1; i <= lastWord; i++) {
                line.append(" ").append(words[i]);
            }
            
            // Add trailing spaces
            while (line.length() < maxWidth) {
                line.append(" ");
            }
        } else {
            // Middle lines (fully justified)
            int spaces = maxWidth - (lineLength - (wordsInLine - 1));
            int spacesPerGap = spaces / (wordsInLine - 1);
            int extraSpaces = spaces % (wordsInLine - 1);
            
            line.append(words[index]);
            for (int i = index + 1; i <= lastWord; i++) {
                int spacesToAdd = spacesPerGap + (extraSpaces-- > 0 ? 1 : 0);
                for (int j = 0; j < spacesToAdd; j++) {
                    line.append(" ");
                }
                line.append(" ").append(words[i]);
            }
        }
        
        result.add(line.toString());
        index = lastWord + 1;
    }
    
    return result;
}
```