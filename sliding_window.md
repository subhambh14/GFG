
---

# 🚪 Sliding Window Technique in Java

The **Sliding Window Technique** is a method for optimizing algorithms that involve **linear data structures** (arrays, strings, etc.) where you are asked to find subarrays/substrings satisfying certain constraints.

---

## 1. Maximum Sum Subarray of Size K

```java
class MaxSumSubarrayOfSizeK {
    public static int findMaxSumSubarray(int[] arr, int k) {
        int maxSum = 0, windowSum = 0, windowStart = 0;
        for (int windowEnd = 0; windowEnd < arr.length; windowEnd++) {
            windowSum += arr[windowEnd];
            if (windowEnd >= k - 1) {
                maxSum = Math.max(maxSum, windowSum);
                windowSum -= arr[windowStart++];
            }
        }
        return maxSum;
    }

    public static void main(String[] args) {
        int[] arr = {2, 1, 5, 1, 3, 2};
        int k = 3;
        System.out.println(findMaxSumSubarray(arr, k)); // Output: 9
    }
}
```

---

## 2. Smallest Subarray with a Given Sum

```java
class SmallestSubarrayWithGivenSum {
    public static int findMinSubarrayLength(int[] arr, int targetSum) {
        int windowSum = 0, minLength = Integer.MAX_VALUE, windowStart = 0;
        for (int windowEnd = 0; windowEnd < arr.length; windowEnd++) {
            windowSum += arr[windowEnd];
            while (windowSum >= targetSum) {
                minLength = Math.min(minLength, windowEnd - windowStart + 1);
                windowSum -= arr[windowStart++];
            }
        }
        return minLength == Integer.MAX_VALUE ? 0 : minLength;
    }

    public static void main(String[] args) {
        int[] arr = {2, 1, 5, 2, 3, 2};
        int targetSum = 7;
        System.out.println(findMinSubarrayLength(arr, targetSum)); // Output: 2
    }
}
```

---

## 3. Longest Substring with K Distinct Characters

```java
class LongestSubstringKDistinct {
    public static int findLength(String str, int k) {
        if (str == null || k == 0) return 0;
        int windowStart = 0, maxLength = 0;
        Map<Character, Integer> map = new HashMap<>();
        for (int windowEnd = 0; windowEnd < str.length(); windowEnd++) {
            char rightChar = str.charAt(windowEnd);
            map.put(rightChar, map.getOrDefault(rightChar, 0) + 1);
            while (map.size() > k) {
                char leftChar = str.charAt(windowStart);
                map.put(leftChar, map.get(leftChar) - 1);
                if (map.get(leftChar) == 0) map.remove(leftChar);
                windowStart++;
            }
            maxLength = Math.max(maxLength, windowEnd - windowStart + 1);
        }
        return maxLength;
    }

    public static void main(String[] args) {
        System.out.println(findLength("araaci", 2)); // Output: 4
    }
}
```

---

## 4. Fruits into Baskets

```java
class FruitsIntoBaskets {
    public static int findMaxFruits(char[] fruits) {
        int windowStart = 0, maxLength = 0;
        Map<Character, Integer> map = new HashMap<>();
        for (int windowEnd = 0; windowEnd < fruits.length; windowEnd++) {
            map.put(fruits[windowEnd], map.getOrDefault(fruits[windowEnd], 0) + 1);
            while (map.size() > 2) {
                char leftFruit = fruits[windowStart];
                map.put(leftFruit, map.get(leftFruit) - 1);
                if (map.get(leftFruit) == 0) map.remove(leftFruit);
                windowStart++;
            }
            maxLength = Math.max(maxLength, windowEnd - windowStart + 1);
        }
        return maxLength;
    }

    public static void main(String[] args) {
        char[] fruits = {'A', 'B', 'C', 'A', 'C'};
        System.out.println(findMaxFruits(fruits)); // Output: 3
    }
}
```

---

## 5. Longest Substring Without Repeating Characters

```java
class LongestSubstringWithoutRepeatingCharacters {
    public static int lengthOfLongestSubstring(String s) {
        int[] charIndex = new int[128];
        Arrays.fill(charIndex, -1);
        int maxLength = 0, windowStart = 0;
        for (int windowEnd = 0; windowEnd < s.length(); windowEnd++) {
            char c = s.charAt(windowEnd);
            if (charIndex[c] >= windowStart)
                windowStart = charIndex[c] + 1;
            charIndex[c] = windowEnd;
            maxLength = Math.max(maxLength, windowEnd - windowStart + 1);
        }
        return maxLength;
    }

    public static void main(String[] args) {
        System.out.println(lengthOfLongestSubstring("abcabcbb")); // Output: 3
    }
}
```

---

## 6. Permutation in String

```java
class PermutationInString {
    public static boolean checkInclusion(String s1, String s2) {
        if (s1.length() > s2.length()) return false;
        int[] s1map = new int[26], s2map = new int[26];
        for (char c : s1.toCharArray()) s1map[c - 'a']++;
        for (int i = 0; i < s2.length(); i++) {
            s2map[s2.charAt(i) - 'a']++;
            if (i >= s1.length())
                s2map[s2.charAt(i - s1.length()) - 'a']--;
            if (Arrays.equals(s1map, s2map)) return true;
        }
        return false;
    }

    public static void main(String[] args) {
        System.out.println(checkInclusion("ab", "eidbaooo")); // Output: true
    }
}
```

---

## 7. Find All Anagrams in a String

```java
class FindAllAnagrams {
    public static List<Integer> findAnagrams(String s, String p) {
        List<Integer> result = new ArrayList<>();
        if (s.length() < p.length()) return result;
        int[] pCount = new int[26], sCount = new int[26];
        for (char c : p.toCharArray()) pCount[c - 'a']++;
        for (int i = 0; i < s.length(); i++) {
            sCount[s.charAt(i) - 'a']++;
            if (i >= p.length())
                sCount[s.charAt(i - p.length()) - 'a']--;
            if (Arrays.equals(pCount, sCount))
                result.add(i - p.length() + 1);
        }
        return result;
    }

    public static void main(String[] args) {
        System.out.println(findAnagrams("cbaebabacd", "abc")); // Output: [0, 6]
    }
}
```

---

## 8. Minimum Window Substring

```java
class MinimumWindowSubstring {
    public static String minWindow(String s, String t) {
        if (s.isEmpty() || t.isEmpty()) return "";
        Map<Character, Integer> targetMap = new HashMap<>();
        for (char c : t.toCharArray())
            targetMap.put(c, targetMap.getOrDefault(c, 0) + 1);
        Map<Character, Integer> windowMap = new HashMap<>();
        int left = 0, count = 0, minLen = Integer.MAX_VALUE, minStart = 0;
        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            windowMap.put(c, windowMap.getOrDefault(c, 0) + 1);
            if (targetMap.containsKey(c) &&
                windowMap.get(c) <= targetMap.get(c))
                count++;
            while (count == t.length()) {
                if (right - left + 1 < minLen) {
                    minLen = right - left + 1;
                    minStart = left;
                }
                char lc = s.charAt(left++);
                windowMap.put(lc, windowMap.get(lc) - 1);
                if (targetMap.containsKey(lc) &&
                    windowMap.get(lc) < targetMap.get(lc))
                    count--;
            }
        }
        return minLen == Integer.MAX_VALUE ? "" : s.substring(minStart, minStart + minLen);
    }

    public static void main(String[] args) {
        System.out.println(minWindow("ADOBECODEBANC", "ABC")); // Output: "BANC"
    }
}
```

---

## 9. Maximum Consecutive Ones III

```java
class MaxConsecutiveOnesIII {
    public static int longestOnes(int[] nums, int k) {
        int windowStart = 0, maxLength = 0, maxOnesCount = 0;
        for (int windowEnd = 0; windowEnd < nums.length; windowEnd++) {
            if (nums[windowEnd] == 1) maxOnesCount++;
            if (windowEnd - windowStart + 1 - maxOnesCount > k) {
                if (nums[windowStart] == 1) maxOnesCount--;
                windowStart++;
            }
            maxLength = Math.max(maxLength, windowEnd - windowStart + 1);
        }
        return maxLength;
    }

    public static void main(String[] args) {
        int[] nums = {1, 1, 1, 0, 0, 0, 1, 1, 1, 1, 0};
        int k = 2;
        System.out.println(longestOnes(nums, k)); // Output: 6
    }
}
```

---

## 10. Sliding Window Maximum

```java
class SlidingWindowMaximum {
    public static int[] maxSlidingWindow(int[] nums, int k) {
        if (nums == null || k <= 0) return new int[0];
        int n = nums.length;
        int[] result = new int[n - k + 1];
        Deque<Integer> deque = new ArrayDeque<>();
        for (int i = 0; i < n; i++) {
            while (!deque.isEmpty() && deque.peek() < i - k + 1)
                deque.poll();
            while (!deque.isEmpty() && nums[deque.peekLast()] < nums[i])
                deque.pollLast();
            deque.offer(i);
            if (i >= k - 1) result[i - k + 1] = nums[deque.peek()];
        }
        return result;
    }

    public static void main(String[] args) {
        int[] nums = {1, 3, -1, -3, 5, 3, 6, 7};
        int k = 3;
        System.out.println(Arrays.toString(maxSlidingWindow(nums, k))); // Output: [3, 3, 5, 5, 6, 7]
    }
}
```

---

Would you like this saved as a downloadable `.md` file?