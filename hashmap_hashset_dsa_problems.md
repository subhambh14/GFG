# Classic DSA Problems Using HashSet and HashMap in Java

## Table of Contents
1. [Two Sum](#two-sum)
2. [Group Anagrams](#group-anagrams)
3. [Valid Anagram](#valid-anagram)
4. [Contains Duplicate](#contains-duplicate)
5. [Longest Substring Without Repeating Characters](#longest-substring-without-repeating-characters)
6. [LRU Cache](#lru-cache)
7. [Subarray Sum Equals K](#subarray-sum-equals-k)
8. [First Unique Character in a String](#first-unique-character-in-a-string)
9. [Intersection of Two Arrays](#intersection-of-two-arrays)
10. [Valid Sudoku](#valid-sudoku)
11. [Isomorphic Strings](#isomorphic-strings)
12. [Word Pattern](#word-pattern)
13. [Find All Anagrams in a String](#find-all-anagrams-in-a-string)
14. [Top K Frequent Elements](#top-k-frequent-elements)
15. [Longest Consecutive Sequence](#longest-consecutive-sequence)

## Two Sum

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

## Group Anagrams

**Problem:** Given an array of strings `strs`, group the anagrams together. You can return the answer in any order.

```java
public List<List<String>> groupAnagrams(String[] strs) {
    HashMap<String, List<String>> map = new HashMap<>();
    
    for (String s : strs) {
        char[] charArray = s.toCharArray();
        Arrays.sort(charArray);
        String key = new String(charArray);
        
        if (!map.containsKey(key)) {
            map.put(key, new ArrayList<>());
        }
        map.get(key).add(s);
    }
    
    return new ArrayList<>(map.values());
}
```

## Valid Anagram

**Problem:** Given two strings `s` and `t`, return `true` if `t` is an anagram of `s`, and `false` otherwise.

```java
public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) {
        return false;
    }
    
    HashMap<Character, Integer> map = new HashMap<>();
    
    for (char c : s.toCharArray()) {
        map.put(c, map.getOrDefault(c, 0) + 1);
    }
    
    for (char c : t.toCharArray()) {
        if (!map.containsKey(c) || map.get(c) == 0) {
            return false;
        }
        map.put(c, map.get(c) - 1);
    }
    
    return true;
}
```

## Contains Duplicate

**Problem:** Given an integer array `nums`, return `true` if any value appears at least twice in the array, and return `false` if every element is distinct.

```java
public boolean containsDuplicate(int[] nums) {
    HashSet<Integer> set = new HashSet<>();
    
    for (int num : nums) {
        if (set.contains(num)) {
            return true;
        }
        set.add(num);
    }
    
    return false;
}
```

## Longest Substring Without Repeating Characters

**Problem:** Given a string `s`, find the length of the longest substring without repeating characters.

```java
public int lengthOfLongestSubstring(String s) {
    HashMap<Character, Integer> map = new HashMap<>();
    int maxLength = 0;
    int start = 0;
    
    for (int end = 0; end < s.length(); end++) {
        char currentChar = s.charAt(end);
        
        if (map.containsKey(currentChar)) {
            start = Math.max(start, map.get(currentChar) + 1);
        }
        
        map.put(currentChar, end);
        maxLength = Math.max(maxLength, end - start + 1);
    }
    
    return maxLength;
}
```

## LRU Cache

**Problem:** Design a data structure that follows the constraints of a Least Recently Used (LRU) cache.

```java
class LRUCache {
    private class Node {
        int key;
        int value;
        Node prev;
        Node next;
        
        public Node(int key, int value) {
            this.key = key;
            this.value = value;
        }
    }
    
    private int capacity;
    private HashMap<Integer, Node> cache;
    private Node head;  // Most recently used
    private Node tail;  // Least recently used
    
    public LRUCache(int capacity) {
        this.capacity = capacity;
        this.cache = new HashMap<>();
        this.head = new Node(-1, -1);
        this.tail = new Node(-1, -1);
        head.next = tail;
        tail.prev = head;
    }
    
    public int get(int key) {
        if (!cache.containsKey(key)) {
            return -1;
        }
        
        Node node = cache.get(key);
        removeNode(node);
        addToFront(node);
        return node.value;
    }
    
    public void put(int key, int value) {
        if (cache.containsKey(key)) {
            Node node = cache.get(key);
            node.value = value;
            removeNode(node);
            addToFront(node);
        } else {
            if (cache.size() == capacity) {
                cache.remove(tail.prev.key);
                removeNode(tail.prev);
            }
            
            Node newNode = new Node(key, value);
            cache.put(key, newNode);
            addToFront(newNode);
        }
    }
    
    private void removeNode(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }
    
    private void addToFront(Node node) {
        node.next = head.next;
        node.prev = head;
        head.next.prev = node;
        head.next = node;
    }
}
```

## Subarray Sum Equals K

**Problem:** Given an array of integers `nums` and an integer `k`, return the total number of continuous subarrays whose sum equals to `k`.

```java
public int subarraySum(int[] nums, int k) {
    HashMap<Integer, Integer> map = new HashMap<>();
    map.put(0, 1);
    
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

## First Unique Character in a String

**Problem:** Given a string `s`, find the first non-repeating character in it and return its index. If it does not exist, return -1.

```java
public int firstUniqChar(String s) {
    HashMap<Character, Integer> map = new HashMap<>();
    
    for (char c : s.toCharArray()) {
        map.put(c, map.getOrDefault(c, 0) + 1);
    }
    
    for (int i = 0; i < s.length(); i++) {
        if (map.get(s.charAt(i)) == 1) {
            return i;
        }
    }
    
    return -1;
}
```

## Intersection of Two Arrays

**Problem:** Given two integer arrays `nums1` and `nums2`, return an array of their intersection. Each element in the result must be unique and you may return the result in any order.

```java
public int[] intersection(int[] nums1, int[] nums2) {
    HashSet<Integer> set1 = new HashSet<>();
    HashSet<Integer> resultSet = new HashSet<>();
    
    for (int num : nums1) {
        set1.add(num);
    }
    
    for (int num : nums2) {
        if (set1.contains(num)) {
            resultSet.add(num);
        }
    }
    
    int[] result = new int[resultSet.size()];
    int i = 0;
    for (int num : resultSet) {
        result[i++] = num;
    }
    
    return result;
}
```

## Valid Sudoku

**Problem:** Determine if a 9 x 9 Sudoku board is valid.

```java
public boolean isValidSudoku(char[][] board) {
    HashSet<String> seen = new HashSet<>();
    
    for (int i = 0; i < 9; i++) {
        for (int j = 0; j < 9; j++) {
            char currentVal = board[i][j];
            if (currentVal != '.') {
                if (!seen.add(currentVal + " found in row " + i) ||
                    !seen.add(currentVal + " found in column " + j) ||
                    !seen.add(currentVal + " found in box " + (i/3) + "-" + (j/3))) {
                    return false;
                }
            }
        }
    }
    
    return true;
}
```

## Isomorphic Strings

**Problem:** Given two strings `s` and `t`, determine if they are isomorphic. Two strings are isomorphic if the characters in `s` can be replaced to get `t`.

```java
public boolean isIsomorphic(String s, String t) {
    if (s.length() != t.length()) {
        return false;
    }
    
    HashMap<Character, Character> mapStoT = new HashMap<>();
    HashMap<Character, Character> mapTtoS = new HashMap<>();
    
    for (int i = 0; i < s.length(); i++) {
        char charS = s.charAt(i);
        char charT = t.charAt(i);
        
        if (mapStoT.containsKey(charS)) {
            if (mapStoT.get(charS) != charT) {
                return false;
            }
        } else {
            mapStoT.put(charS, charT);
        }
        
        if (mapTtoS.containsKey(charT)) {
            if (mapTtoS.get(charT) != charS) {
                return false;
            }
        } else {
            mapTtoS.put(charT, charS);
        }
    }
    
    return true;
}
```

## Word Pattern

**Problem:** Given a `pattern` and a string `s`, find if `s` follows the same pattern.

```java
public boolean wordPattern(String pattern, String s) {
    String[] words = s.split(" ");
    
    if (pattern.length() != words.length) {
        return false;
    }
    
    HashMap<Character, String> charToWord = new HashMap<>();
    HashMap<String, Character> wordToChar = new HashMap<>();
    
    for (int i = 0; i < pattern.length(); i++) {
        char c = pattern.charAt(i);
        String word = words[i];
        
        if (charToWord.containsKey(c)) {
            if (!charToWord.get(c).equals(word)) {
                return false;
            }
        } else {
            charToWord.put(c, word);
        }
        
        if (wordToChar.containsKey(word)) {
            if (wordToChar.get(word) != c) {
                return false;
            }
        } else {
            wordToChar.put(word, c);
        }
    }
    
    return true;
}
```

## Find All Anagrams in a String

**Problem:** Given two strings `s` and `p`, return an array of all the start indices of `p`'s anagrams in `s`.

```java
public List<Integer> findAnagrams(String s, String p) {
    List<Integer> result = new ArrayList<>();
    if (s.length() < p.length()) {
        return result;
    }
    
    HashMap<Character, Integer> pCount = new HashMap<>();
    HashMap<Character, Integer> sCount = new HashMap<>();
    
    // Count characters in pattern p
    for (char c : p.toCharArray()) {
        pCount.put(c, pCount.getOrDefault(c, 0) + 1);
    }
    
    // Initial window
    for (int i = 0; i < p.length(); i++) {
        char c = s.charAt(i);
        sCount.put(c, sCount.getOrDefault(c, 0) + 1);
    }
    
    // Check if initial window is an anagram
    if (pCount.equals(sCount)) {
        result.add(0);
    }
    
    // Slide the window
    for (int i = 0; i < s.length() - p.length(); i++) {
        char leftChar = s.charAt(i);
        char rightChar = s.charAt(i + p.length());
        
        // Remove the leftmost character from the window
        sCount.put(leftChar, sCount.get(leftChar) - 1);
        if (sCount.get(leftChar) == 0) {
            sCount.remove(leftChar);
        }
        
        // Add the rightmost character to the window
        sCount.put(rightChar, sCount.getOrDefault(rightChar, 0) + 1);
        
        // Check if current window is an anagram
        if (pCount.equals(sCount)) {
            result.add(i + 1);
        }
    }
    
    return result;
}
```

## Top K Frequent Elements

**Problem:** Given an integer array `nums` and an integer `k`, return the `k` most frequent elements.

```java
public int[] topKFrequent(int[] nums, int k) {
    HashMap<Integer, Integer> frequencyMap = new HashMap<>();
    
    // Count frequency
    for (int num : nums) {
        frequencyMap.put(num, frequencyMap.getOrDefault(num, 0) + 1);
    }
    
    // Create a bucket array where index represents frequency
    List<Integer>[] bucket = new ArrayList[nums.length + 1];
    for (int i = 0; i < bucket.length; i++) {
        bucket[i] = new ArrayList<>();
    }
    
    // Put numbers in appropriate buckets
    for (int key : frequencyMap.keySet()) {
        int frequency = frequencyMap.get(key);
        bucket[frequency].add(key);
    }
    
    // Extract top k elements
    int[] result = new int[k];
    int index = 0;
    
    for (int i = bucket.length - 1; i >= 0 && index < k; i--) {
        for (int num : bucket[i]) {
            if (index < k) {
                result[index++] = num;
            } else {
                break;
            }
        }
    }
    
    return result;
}
```

## Longest Consecutive Sequence

**Problem:** Given an unsorted array of integers `nums`, return the length of the longest consecutive elements sequence.

```java
public int longestConsecutive(int[] nums) {
    HashSet<Integer> numSet = new HashSet<>();
    for (int num : nums) {
        numSet.add(num);
    }
    
    int longestStreak = 0;
    
    for (int num : numSet) {
        // Only start counting sequences from the beginning of a sequence
        if (!numSet.contains(num - 1)) {
            int currentNum = num;
            int currentStreak = 1;
            
            while (numSet.contains(currentNum + 1)) {
                currentNum++;
                currentStreak++;
            }
            
            longestStreak = Math.max(longestStreak, currentStreak);
        }
    }
    
    return longestStreak;
}
```