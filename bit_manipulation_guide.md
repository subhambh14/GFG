# Comprehensive Guide to Bit Manipulation

## Table of Contents

- [Introduction to Bit Manipulation](#introduction-to-bit-manipulation)
  - [Basic Bitwise Operators](#basic-bitwise-operators)
  - [Common Bit Manipulation Tricks](#common-bit-manipulation-tricks)
- [Foundational Bit Operations](#foundational-bit-operations)
  - [Check if Bit is Set](#check-if-bit-is-set)
  - [Set a Bit](#set-a-bit)
  - [Clear a Bit](#clear-a-bit)
  - [Toggle a Bit](#toggle-a-bit)
  - [Update a Bit](#update-a-bit)
  - [Extract Last Set Bit](#extract-last-set-bit)
  - [Count Trailing Zeros](#count-trailing-zeros)
- [Basic Bit Manipulation Problems](#basic-bit-manipulation-problems)
  - [Count Set Bits](#count-set-bits)
  - [Check if Number is Power of Two](#check-if-number-is-power-of-two)
  - [Find Position of Rightmost Set Bit](#find-position-of-rightmost-set-bit)
  - [Find Position of the Only Set Bit](#find-position-of-the-only-set-bit)
  - [Toggle Bits in Given Range](#toggle-bits-in-given-range)
  - [Swap Two Numbers](#swap-two-numbers)
  - [Reverse Bits](#reverse-bits)
- [Intermediate Bit Manipulation Problems](#intermediate-bit-manipulation-problems)
  - [Find Missing Number](#find-missing-number)
  - [Find Two Missing Numbers](#find-two-missing-numbers)
  - [Find Single Number Among Duplicates](#find-single-number-among-duplicates)
  - [Find Two Single Numbers](#find-two-single-numbers)
  - [Find Triplet in Array](#find-triplet-in-array)
  - [Sum of Bit Differences](#sum-of-bit-differences)
  - [XOR of a Range](#xor-of-a-range)
  - [Compute XOR from 1 to n](#compute-xor-from-1-to-n)
  - [Generate Gray Code](#generate-gray-code)
- [Advanced Bit Manipulation Problems](#advanced-bit-manipulation-problems)
  - [Subset Generation](#subset-generation)
  - [Find Maximum XOR Subarray](#find-maximum-xor-subarray)
  - [Find Maximum AND Value of Pair](#find-maximum-and-value-of-pair)
  - [Find Number of Valid Words in Puzzle](#find-number-of-valid-words-in-puzzle)
  - [Minimum Flips to Make a OR b Equal to c](#minimum-flips-to-make-a-or-b-equal-to-c)
  - [Total Hamming Distance](#total-hamming-distance)
  - [Maximum XOR of Two Numbers in an Array](#maximum-xor-of-two-numbers-in-an-array)
- [Bit Manipulation in Competitive Programming](#bit-manipulation-in-competitive-programming)
  - [Optimize Space with Bit Masking](#optimize-space-with-bit-masking)
  - [Dynamic Programming with Bit Masking](#dynamic-programming-with-bit-masking)
  - [Fast Data Structures Using Bit Manipulation](#fast-data-structures-using-bit-manipulation)
- [Tips and Best Practices](#tips-and-best-practices)
  - [Common Pitfalls](#common-pitfalls)
  - [Performance Considerations](#performance-considerations)
  - [Language-Specific Considerations](#language-specific-considerations)

## Introduction to Bit Manipulation

Bit manipulation involves manipulating individual bits or groups of bits in a binary number. It's a powerful technique for optimizing algorithms, compressing data, and solving complex problems efficiently.

### Basic Bitwise Operators

In Java, the following bitwise operators are available:

```java
& (AND)     - Sets each bit to 1 if both bits are 1
| (OR)      - Sets each bit to 1 if at least one bit is 1
^ (XOR)     - Sets each bit to 1 if only one bit is 1
~ (NOT)     - Inverts all bits
<< (Left Shift)  - Shifts bits left, filling with zeros on the right
>> (Right Shift) - Shifts bits right, filling with sign bit (for signed numbers)
>>> (Zero-fill Right Shift) - Shifts bits right, filling with zeros
```

### Common Bit Manipulation Tricks

```java
public class BitTricks {
    // Check if the ith bit is set
    static boolean isBitSet(int n, int i) {
        return (n & (1 << i)) != 0;
    }
    
    // Set the ith bit
    static int setBit(int n, int i) {
        return n | (1 << i);
    }
    
    // Toggle the rightmost set bit
    static int turnOffRightmostSetBit(int n) {
        return n & (n - 1);
    }
    
    // Isolate the rightmost set bit
    static int isolateRightmostSetBit(int n) {
        return n & (-n);  // or n & (~n + 1)
    }
    
    // Check if a number is a power of 2
    static boolean isPowerOfTwo(int n) {
        return n > 0 && (n & (n - 1)) == 0;
    }
    
    // Swap two numbers
    static void swap(int[] arr, int i, int j) {
        if (i != j) { // Important check
            arr[i] ^= arr[j];
            arr[j] ^= arr[i];
            arr[i] ^= arr[j];
        }
    }
}
```

## Foundational Bit Operations

### Check if Bit is Set

```java
public static boolean isBitSet(int num, int position) {
    return ((num & (1 << position)) != 0);
}
```

### Set a Bit

```java
public static int setBit(int num, int position) {
    return num | (1 << position);
}
```

### Clear a Bit

```java
public static int clearBit(int num, int position) {
    return num & ~(1 << position);
}
```

### Toggle a Bit

```java
public static int toggleBit(int num, int position) {
    return num ^ (1 << position);
}
```

### Update a Bit

```java
public static int updateBit(int num, int position, boolean value) {
    // First clear the bit at position
    int mask = ~(1 << position);
    int clearedNum = num & mask;
    // Then set the bit if value is true
    return clearedNum | ((value ? 1 : 0) << position);
}
```

### Extract Last Set Bit

```java
public static int getLastSetBit(int num) {
    return num & -num;  // or num & (~num + 1)
}
```

### Count Trailing Zeros

```java
public static int countTrailingZeros(int num) {
    if (num == 0) return 32;  // For 32-bit integers
    
    int count = 0;
    while ((num & 1) == 0) {
        count++;
        num >>= 1;
    }
    return count;
}

// Using Java's built-in function
public static int countTrailingZerosBuiltIn(int num) {
    return Integer.numberOfTrailingZeros(num);
}
```

## Basic Bit Manipulation Problems

### Count Set Bits

```java
public class CountSetBits {
    // Method 1: Brian Kernighan's Algorithm
    public static int countSetBits(int n) {
        int count = 0;
        while (n > 0) {
            n &= (n - 1);  // Clear the rightmost set bit
            count++;
        }
        return count;
    }
    
    // Method 2: Lookup table for 8-bit numbers
    private static final int[] BIT_COUNT_TABLE = {
        0, 1, 1, 2, 1, 2, 2, 3, 1, 2, 2, 3, 2, 3, 3, 4,
        1, 2, 2, 3, 2, 3, 3, 4, 2, 3, 3, 4, 3, 4, 4, 5,
        // ... (continued for all 8-bit numbers)
    };
    
    public static int countSetBitsUsingTable(int n) {
        // For larger numbers, break into bytes
        return BIT_COUNT_TABLE[n & 0xff] +
               BIT_COUNT_TABLE[(n >> 8) & 0xff] +
               BIT_COUNT_TABLE[(n >> 16) & 0xff] +
               BIT_COUNT_TABLE[n >>> 24];
    }
    
    // Method 3: Using Java's built-in function
    public static int countSetBitsBuiltIn(int n) {
        return Integer.bitCount(n);
    }
}
```

### Check if Number is Power of Two

```java
public class PowerOfTwo {
    public static boolean isPowerOfTwo(int n) {
        // A power of 2 has only one bit set
        return n > 0 && (n & (n - 1)) == 0;
    }
    
    public static boolean isPowerOfTwoAlternative(int n) {
        // Alternative method
        return n > 0 && (n & -n) == n;
    }
}
```

### Find Position of Rightmost Set Bit

```java
public class RightmostSetBit {
    public static int findPosition(int n) {
        if (n == 0) return 0;  // No set bit
        
        int position = 1;  // Start from 1 (1-based indexing)
        
        while ((n & 1) == 0) {
            n >>= 1;
            position++;
        }
        
        return position;
    }
    
    // Using built-in function
    public static int findPositionBuiltIn(int n) {
        if (n == 0) return 0;
        return Integer.numberOfTrailingZeros(n) + 1;  // +1 for 1-based indexing
    }
}
```

### Find Position of the Only Set Bit

```java
public class SingleSetBit {
    public static int findPosition(int n) {
        // Check if n is a power of 2 (has only one set bit)
        if ((n & (n - 1)) != 0 || n == 0) {
            return -1;  // Either no bit is set or multiple bits are set
        }
        
        return Integer.numberOfTrailingZeros(n) + 1;  // 1-based indexing
    }
}
```

### Toggle Bits in Given Range

```java
public class ToggleRange {
    public static int toggleBitsInRange(int n, int l, int r) {
        // Create a mask with all bits set from position l to r
        int mask = ((1 << (r - l + 1)) - 1) << (l - 1);
        
        // Toggle the bits using XOR
        return n ^ mask;
    }
}
```

### Swap Two Numbers

```java
public class SwapNumbers {
    public static void swap(int[] arr, int i, int j) {
        if (i != j) {  // Important to check if indices are same
            arr[i] ^= arr[j];
            arr[j] ^= arr[i];
            arr[i] ^= arr[j];
        }
    }
    
    public static void swapVariables(int a, int b) {
        System.out.println("Before swap: a = " + a + ", b = " + b);
        
        a = a ^ b;
        b = a ^ b;
        a = a ^ b;
        
        System.out.println("After swap: a = " + a + ", b = " + b);
    }
}
```

### Reverse Bits

```java
public class ReverseBits {
    public static int reverseBits(int n) {
        int result = 0;
        for (int i = 0; i < 32; i++) {
            result = (result << 1) | (n & 1);
            n >>= 1;
        }
        return result;
    }
    
    // Using lookup table for better performance
    private static final byte[] REVERSE_LOOKUP = new byte[256];
    
    // Initialize lookup table
    static {
        for (int i = 0; i < 256; i++) {
            REVERSE_LOOKUP[i] = (byte) Integer.reverse(i) >>> 24;
        }
    }
    
    public static int reverseBitsOptimized(int n) {
        return (REVERSE_LOOKUP[n & 0xff] << 24) |
               (REVERSE_LOOKUP[(n >>> 8) & 0xff] << 16) |
               (REVERSE_LOOKUP[(n >>> 16) & 0xff] << 8) |
               (REVERSE_LOOKUP[(n >>> 24) & 0xff]);
    }
}
```

## Intermediate Bit Manipulation Problems

### Find Missing Number

```java
public class FindMissingNumber {
    // Find the missing number in an array containing n-1 numbers from range [1, n]
    public static int findMissing(int[] arr, int n) {
        int xor1 = 0;  // XOR of all numbers from 1 to n
        int xor2 = 0;  // XOR of all numbers in array
        
        for (int i = 1; i <= n; i++) {
            xor1 ^= i;
        }
        
        for (int num : arr) {
            xor2 ^= num;
        }
        
        return xor1 ^ xor2;  // Missing number
    }
    
    // More efficient solution - combine the loops
    public static int findMissingEfficient(int[] arr, int n) {
        int result = n;  // Initialize with n
        
        for (int i = 0; i < n - 1; i++) {
            result ^= (i + 1) ^ arr[i];  // XOR with (i+1) and arr[i]
        }
        
        return result;
    }
}
```

### Find Two Missing Numbers

```java
public class FindTwoMissing {
    public static int[] findTwoMissing(int[] arr, int n) {
        int[] result = new int[2];
        
        // XOR of all numbers from 1 to n
        int xorAll = 0;
        for (int i = 1; i <= n; i++) {
            xorAll ^= i;
        }
        
        // XOR with array elements
        for (int num : arr) {
            xorAll ^= num;
        }
        
        // xorAll now contains the XOR of two missing numbers (x ^ y)
        
        // Find a set bit in xorAll (any set bit will work)
        int setBit = xorAll & ~(xorAll - 1);  // Rightmost set bit
        
        // Divide elements into two groups based on the set bit
        int x = 0, y = 0;
        
        // Process numbers 1 to n
        for (int i = 1; i <= n; i++) {
            if ((i & setBit) != 0) {
                x ^= i;  // Group with set bit
            } else {
                y ^= i;  // Group without set bit
            }
        }
        
        // Process array elements
        for (int num : arr) {
            if ((num & setBit) != 0) {
                x ^= num;
            } else {
                y ^= num;
            }
        }
        
        result[0] = x;
        result[1] = y;
        
        return result;
    }
}
```

### Find Single Number Among Duplicates

```java
public class FindSingleNumber {
    // Find number that appears once when others appear twice
    public static int findSingle(int[] arr) {
        int result = 0;
        for (int num : arr) {
            result ^= num;
        }
        return result;
    }
    
    // Find number that appears once when others appear thrice
    public static int findSingleAmongTriplicates(int[] arr) {
        int ones = 0;  // Bits that have appeared once
        int twos = 0;  // Bits that have appeared twice
        
        for (int num : arr) {
            // Update bits that appear twice
            twos |= (ones & num);
            
            // Update bits that appear once
            ones ^= num;
            
            // Remove bits that appear three times
            int thrice = ones & twos;
            ones &= ~thrice;
            twos &= ~thrice;
        }
        
        return ones;  // The single number
    }
}
```

### Find Two Single Numbers

```java
public class FindTwoSingleNumbers {
    public static int[] findTwoSingle(int[] arr) {
        // XOR all numbers
        int xorAll = 0;
        for (int num : arr) {
            xorAll ^= num;
        }
        
        // Find any set bit in the XOR result
        int rightmostSetBit = xorAll & -xorAll;
        
        // Divide into two groups based on this bit
        int x = 0, y = 0;
        for (int num : arr) {
            if ((num & rightmostSetBit) != 0) {
                x ^= num;
            } else {
                y ^= num;
            }
        }
        
        return new int[]{x, y};
    }
}
```

### Find Triplet in Array

```java
public class TripletSum {
    // Find a triplet that sums to a given value
    public static int[] findTriplet(int[] arr, int sum) {
        int n = arr.length;
        
        // Sort the array
        Arrays.sort(arr);
        
        for (int i = 0; i < n - 2; i++) {
            // Use two pointer technique for the remaining array
            int left = i + 1;
            int right = n - 1;
            
            while (left < right) {
                int currentSum = arr[i] + arr[left] + arr[right];
                
                if (currentSum == sum) {
                    return new int[]{arr[i], arr[left], arr[right]};
                } else if (currentSum < sum) {
                    left++;
                } else {
                    right--;
                }
            }
        }
        
        // No triplet found
        return new int[0];
    }
}
```

### Sum of Bit Differences

```java
public class SumBitDifferences {
    // Sum of bit differences among all pairs
    public static int sumBitDifferences(int[] arr) {
        int n = arr.length;
        int sum = 0;
        
        // Traverse through all bits
        for (int i = 0; i < 32; i++) {
            int countSet = 0;  // Count of elements with i'th bit set
            
            for (int j = 0; j < n; j++) {
                if ((arr[j] & (1 << i)) != 0) {
                    countSet++;
                }
            }
            
            // Each pair with different bits contributes 2 to the total
            sum += countSet * (n - countSet) * 2;
        }
        
        return sum;
    }
}
```

### XOR of a Range

```java
public class XORRange {
    // XOR of all numbers from 1 to n
    public static int xorFrom1ToN(int n) {
        // Pattern: 1, n+1, 0, n
        switch (n % 4) {
            case 0: return n;
            case 1: return 1;
            case 2: return n + 1;
            case 3: return 0;
            default: return 0;  // Unreachable
        }
    }
    
    // XOR of numbers from a to b (inclusive)
    public static int xorInRange(int a, int b) {
        return xorFrom1ToN(b) ^ xorFrom1ToN(a - 1);
    }
}
```

### Compute XOR from 1 to n

```java
public class XORComputation {
    // Pattern-based approach
    public static int computeXOR(int n) {
        if (n % 4 == 0) return n;
        if (n % 4 == 1) return 1;
        if (n % 4 == 2) return n + 1;
        return 0;  // n % 4 == 3
    }
}
```

### Generate Gray Code

```java
public class GrayCode {
    public static List<Integer> generateGrayCode(int n) {
        List<Integer> result = new ArrayList<>();
        
        // Total number of gray codes for n bits = 2^n
        int totalCodes = 1 << n;
        
        for (int i = 0; i < totalCodes; i++) {
            // Gray code formula: i ^ (i >> 1)
            int grayCode = i ^ (i >> 1);
            result.add(grayCode);
        }
        
        return result;
    }
}
```

## Advanced Bit Manipulation Problems

### Subset Generation

```java
public class SubsetGenerator {
    public static List<List<Integer>> generateSubsets(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        int n = nums.length;
        
        // Total subsets = 2^n
        int totalSubsets = 1 << n;
        
        for (int i = 0; i < totalSubsets; i++) {
            List<Integer> subset = new ArrayList<>();
            
            for (int j = 0; j < n; j++) {
                // Check if j-th bit is set in i
                if ((i & (1 << j)) != 0) {
                    subset.add(nums[j]);
                }
            }
            
            result.add(subset);
        }
        
        return result;
    }
}
```

### Find Maximum XOR Subarray

```java
public class MaxXORSubarray {
    public static int[] findMaxXORSubarray(int[] arr) {
        int n = arr.length;
        int maxXOR = 0;
        int start = 0, end = 0;
        
        for (int i = 0; i < n; i++) {
            int currentXOR = 0;
            
            for (int j = i; j < n; j++) {
                currentXOR ^= arr[j];
                
                if (currentXOR > maxXOR) {
                    maxXOR = currentXOR;
                    start = i;
                    end = j;
                }
            }
        }
        
        // Return the subarray with max XOR
        int[] result = new int[end - start + 1];
        for (int i = 0; i < result.length; i++) {
            result[i] = arr[start + i];
        }
        
        return result;
    }
    
    // Optimized approach using Trie
    static class TrieNode {
        TrieNode[] children = new TrieNode[2];
    }
    
    public static int maxSubarrayXOR(int[] arr) {
        int n = arr.length;
        int maxXOR = 0;
        
        // Compute prefix XOR array
        int[] prefixXOR = new int[n];
        prefixXOR[0] = arr[0];
        for (int i = 1; i < n; i++) {
            prefixXOR[i] = prefixXOR[i-1] ^ arr[i];
        }
        
        // Build Trie with prefix XORs
        TrieNode root = new TrieNode();
        
        // Insert 0 into the Trie (for considering entire prefix)
        insert(root, 0);
        
        // Find max subarray XOR
        for (int i = 0; i < n; i++) {
            insert(root, prefixXOR[i]);
            maxXOR = Math.max(maxXOR, findMaxXOR(root, prefixXOR[i]));
        }
        
        return maxXOR;
    }
    
    private static void insert(TrieNode root, int num) {
        TrieNode curr = root;
        
        // Insert bits from MSB to LSB (31 to 0)
        for (int i = 31; i >= 0; i--) {
            int bit = (num >> i) & 1;
            
            if (curr.children[bit] == null) {
                curr.children[bit] = new TrieNode();
            }
            
            curr = curr.children[bit];
        }
    }
    
    private static int findMaxXOR(TrieNode root, int num) {
        TrieNode curr = root;
        int maxXOR = 0;
        
        // Traverse from MSB to LSB
        for (int i = 31; i >= 0; i--) {
            int bit = (num >> i) & 1;
            
            // Try to go in opposite direction for maximizing XOR
            int oppositeBit = bit ^ 1;
            
            if (curr.children[oppositeBit] != null) {
                maxXOR |= (1 << i);
                curr = curr.children[oppositeBit];
            } else {
                curr = curr.children[bit];
            }
        }
        
        return maxXOR;
    }
}
```

### Find Maximum AND Value of Pair

```java
public class MaxANDPair {
    public static int findMaxAND(int[] arr) {
        int n = arr.length;
        
        // Initialize result
        int res = 0;
        
        // Traverse through all bits from MSB to LSB
        for (int bit = 31; bit >= 0; bit--) {
            // Count numbers having bit 'bit' set
            int count = 0;
            int pattern = res | (1 << bit);
            
            for (int i = 0; i < n; i++) {
                if ((arr[i] & pattern) == pattern) {
                    count++;
                }
            }
            
            // If there are at least 2 numbers with bit 'bit' set,
            // include this bit in result
            if (count >= 2) {
                res |= (1 << bit);
            }
        }
        
        return res;
    }
}
```

### Find Number of Valid Words in Puzzle

```java
import java.util.*;

public class WordsInPuzzle {
    public static List<Integer> findNumOfValidWords(String[] words, String[] puzzles) {
        // Map each word to its bitmask
        Map<Integer, Integer> wordMasks = new HashMap<>();
        
        for (String word : words) {
            int mask = 0;
            for (char c : word.toCharArray()) {
                mask |= (1 << (c - 'a'));
            }
            wordMasks.put(mask, wordMasks.getOrDefault(mask, 0) + 1);
        }
        
        List<Integer> result = new ArrayList<>();
        
        // Process each puzzle
        for (String puzzle : puzzles) {
            char firstChar = puzzle.charAt(0);
            int firstBit = 1 << (firstChar - 'a');
            
            // Create bitmask for puzzle
            int puzzleMask = 0;
            for (char c : puzzle.toCharArray()) {
                puzzleMask |= (1 << (c - 'a'));
            }
            
            // Count valid words
            int count = 0;
            
            // Generate all subsets of the puzzle mask
            int subset = puzzleMask;
            
            while (subset > 0) {
                // Ensure first letter is included
                if ((subset & firstBit) != 0) {
                    count += wordMasks.getOrDefault(subset, 0);
                }
                
                // Generate next subset (Gosper's hack)
                subset = (subset - 1) & puzzleMask;
            }
            
            // Add the case where only the first letter is used
            count += wordMasks.getOrDefault(firstBit, 0);
            
            result.add(count);
        }
        
        return result;
    }
}
```

### Minimum Flips to Make a OR b Equal to c

```java
public class MinimumFlips {
    public static int minFlips(int a, int b, int c) {
        int flips = 0;
        
        for (int i = 0; i < 32; i++) {
            // Extract i-th bit from each number
            int bitA = (a >> i) & 1;
            int bitB = (b >> i) & 1;
            int bitC = (c >> i) & 1;
            
            if (bitC == 0) {
                // Both bitA and bitB should be 0
                flips += (bitA + bitB);
            } else {
                // At least one of bitA or bitB should be 1
                if (bitA == 0 && bitB == 0) {
                    flips += 1;
                }
            }
        }
        
        return flips;
    }
}
```

### Total Hamming Distance

```java
public class HammingDistance {
    // Find sum of Hamming distances between all pairs
    public static int totalHammingDistance(int[] nums) {
        int n = nums.length;
        int total = 0;
        
        // Check each bit position
        for (int i = 0; i < 32; i++) {
            int setBits = 0;
            
            // Count numbers with i-th bit set
            for (int num : nums) {
                if ((num & (1 << i)) != 0) {
                    setBits++;
                }
            }
            
            // For each bit position, contribution to total is:
            // (count of numbers with bit set) * (count with bit unset)
            total += setBits * (n - setBits);
        }
        
        return total;
    }
}
```
