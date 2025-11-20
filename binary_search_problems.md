# Binary Search Problems and Techniques in Java

## Introduction

Binary search is a fundamental algorithm that efficiently finds the position of a target value within a sorted array. With a time complexity of O(log n), it's significantly faster than linear search for large datasets.

## Core Binary Search Implementation

### Basic Algorithm
```java
public class BinarySearch {
    public static int binarySearch(int[] arr, int target) {
        int left = 0;
        int right = arr.length - 1;
        
        while (left <= right) {
            int mid = left + (right - left) / 2;
            
            if (arr[mid] == target) {
                return mid;
            } else if (arr[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }
        
        return -1;  // Target not found
    }
}
```

### Recursive Implementation
```java
public class RecursiveBinarySearch {
    public static int binarySearchRecursive(int[] arr, int target, int left, int right) {
        if (left > right) {
            return -1;
        }
        
        int mid = left + (right - left) / 2;
        
        if (arr[mid] == target) {
            return mid;
        } else if (arr[mid] < target) {
            return binarySearchRecursive(arr, target, mid + 1, right);
        } else {
            return binarySearchRecursive(arr, target, left, mid - 1);
        }
    }
    
    public static int search(int[] arr, int target) {
        return binarySearchRecursive(arr, target, 0, arr.length - 1);
    }
}
```

## Major Binary Search Problem Types

### 1. Finding First/Last Occurrence

**First Occurrence**
```java
public static int findFirstOccurrence(int[] arr, int target) {
    int left = 0;
    int right = arr.length - 1;
    int result = -1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (arr[mid] == target) {
            result = mid;
            right = mid - 1;  // Continue searching on the left
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return result;
}
```

**Last Occurrence**
```java
public static int findLastOccurrence(int[] arr, int target) {
    int left = 0;
    int right = arr.length - 1;
    int result = -1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (arr[mid] == target) {
            result = mid;
            left = mid + 1;  // Continue searching on the right
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return result;
}
```

### 2. Finding Insertion Position

Finds the position where a target should be inserted to maintain sorted order:

```java
public static int searchInsertPosition(int[] arr, int target) {
    int left = 0;
    int right = arr.length - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (arr[mid] == target) {
            return mid;
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return left;  // Position where target should be inserted
}
```

### 3. Search in Rotated Sorted Array

Finding an element in a rotated sorted array:

```java
public static int searchRotatedArray(int[] arr, int target) {
    int left = 0;
    int right = arr.length - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        
        if (arr[mid] == target) {
            return mid;
        }
        
        // Check if left half is sorted
        if (arr[left] <= arr[mid]) {
            if (target >= arr[left] && target < arr[mid]) {
                // Target is in the left sorted half
                right = mid - 1;
            } else {
                // Target is in the right half
                left = mid + 1;
            }
        } 
        // Right half is sorted
        else {
            if (target > arr[mid] && target <= arr[right]) {
                // Target is in the right sorted half
                left = mid + 1;
            } else {
                // Target is in the left half
                right = mid - 1;
            }
        }
    }
    
    return -1;  // Target not found
}
```

### 4. Find Minimum in Rotated Sorted Array

```java
public static int findMinInRotatedArray(int[] arr) {
    int left = 0;
    int right = arr.length - 1;
    
    // If array is not rotated
    if (arr[left] < arr[right]) {
        return arr[left];
    }
    
    while (left < right) {
        int mid = left + (right - left) / 2;
        
        // If mid element is greater than right element
        if (arr[mid] > arr[right]) {
            left = mid + 1;  // Minimum is in the right half
        } else {
            right = mid;  // Minimum is in the left half or at mid
        }
    }
    
    return arr[left];  // left == right at this point
}
```

### 5. Peak Element in Array

Finding a peak element (greater than both neighbors):

```java
public static int findPeakElement(int[] arr) {
    int left = 0;
    int right = arr.length - 1;
    
    while (left < right) {
        int mid = left + (right - left) / 2;
        
        if (arr[mid] > arr[mid + 1]) {
            // Peak is in the left half or at mid
            right = mid;
        } else {
            // Peak is in the right half
            left = mid + 1;
        }
    }
    
    return left;  // left == right at this point
}
```

### 6. Search in 2D Matrix

Search in a 2D matrix where each row is sorted and the first element of each row is greater than the last element of the previous row:

```java
public static boolean searchMatrix(int[][] matrix, int target) {
    if (matrix == null || matrix.length == 0 || matrix[0].length == 0) {
        return false;
    }
    
    int rows = matrix.length;
    int cols = matrix[0].length;
    
    int left = 0;
    int right = rows * cols - 1;
    
    while (left <= right) {
        int mid = left + (right - left) / 2;
        int midValue = matrix[mid / cols][mid % cols];
        
        if (midValue == target) {
            return true;
        } else if (midValue < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return false;
}
```

### 7. Median of Two Sorted Arrays

Finding the median of two sorted arrays:

```java
public static double findMedianSortedArrays(int[] nums1, int[] nums2) {
    // Ensure nums1 is the smaller array for simplicity
    if (nums1.length > nums2.length) {
        int[] temp = nums1;
        nums1 = nums2;
        nums2 = temp;
    }
    
    int x = nums1.length;
    int y = nums2.length;
    
    int low = 0;
    int high = x;
    
    while (low <= high) {
        int partitionX = (low + high) / 2;
        int partitionY = (x + y + 1) / 2 - partitionX;
        
        int maxX = (partitionX == 0) ? Integer.MIN_VALUE : nums1[partitionX - 1];
        int maxY = (partitionY == 0) ? Integer.MIN_VALUE : nums2[partitionY - 1];
        
        int minX = (partitionX == x) ? Integer.MAX_VALUE : nums1[partitionX];
        int minY = (partitionY == y) ? Integer.MAX_VALUE : nums2[partitionY];
        
        if (maxX <= minY && maxY <= minX) {
            // Found the correct partition
            if ((x + y) % 2 == 0) {
                return (Math.max(maxX, maxY) + Math.min(minX, minY)) / 2.0;
            } else {
                return Math.max(maxX, maxY);
            }
        } else if (maxX > minY) {
            high = partitionX - 1;
        } else {
            low = partitionX + 1;
        }
    }
    
    throw new IllegalArgumentException("Input arrays are not sorted");
}
```

### 8. Sqrt(x) - Computing Square Root

```java
public static int mySqrt(int x) {
    if (x == 0) {
        return 0;
    }
    
    long left = 1;
    long right = x;
    
    while (left <= right) {
        long mid = left + (right - left) / 2;
        long square = mid * mid;
        
        if (square == x) {
            return (int) mid;
        } else if (square < x) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    
    return (int) right;  // Return the floor value
}
```

### 9. Kth Smallest Element in a Sorted Matrix

```java
public static int kthSmallest(int[][] matrix, int k) {
    int n = matrix.length;
    int left = matrix[0][0];
    int right = matrix[n-1][n-1];
    
    while (left < right) {
        int mid = left + (right - left) / 2;
        int count = countLessEqual(matrix, mid);
        
        if (count < k) {
            left = mid + 1;
        } else {
            right = mid;
        }
    }
    
    return left;
}

private static int countLessEqual(int[][] matrix, int target) {
    int count = 0;
    int n = matrix.length;
    int row = 0;
    int col = n - 1;
    
    while (row < n && col >= 0) {
        if (matrix[row][col] <= target) {
            count += col + 1;  // Count all elements in this row up to col
            row++;
        } else {
            col--;
        }
    }
    
    return count;
}
```

### 10. Search for a Range (First and Last Position)

```java
public static int[] searchRange(int[] nums, int target) {
    int[] result = {-1, -1};
    
    // Find first occurrence
    result[0] = findFirstOccurrence(nums, target);
    
    // If target not found, return result
    if (result[0] == -1) {
        return result;
    }
    
    // Find last occurrence
    result[1] = findLastOccurrence(nums, target);
    
    return result;
}
```

## Techniques for Solving Binary Search Problems

### 1. Identify the Search Space
- Determine what you're searching for and the range in which it exists
- Often involves defining a clear left and right boundary

### 2. Handling Duplicates
- Use specialized algorithms for finding first or last occurrences
- Consider how duplicates affect your termination conditions

### 3. Avoiding Integer Overflow
- Use `mid = left + (right - left) / 2` instead of `mid = (left + right) / 2`

### 4. Defining the Search Predicate
- Create a clear predicate function that returns true/false based on your search criteria
- This helps clarify the search condition and simplifies complex searches

### 5. Binary Search on Answer
- For optimization problems, binary search can find the optimal value
- Define a function to check if a given value satisfies the requirements

### 6. Dealing with Rotated or Modified Arrays
- Identify sorted portions of the array
- Determine which portion contains the target

### 7. Binary Search in Infinite Arrays
- Use exponential search (doubling the search range) until you find a range containing the target
- Then perform regular binary search within that range

### 8. Template Approaches

**Template 1: Basic Binary Search**
```java
public int binarySearch(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

**Template 2: Search Space Reduction (Left < Right)**
```java
public int binarySearch(int[] nums, int target) {
    int left = 0, right = nums.length;
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (condition(mid, target)) {
            right = mid;
        } else {
            left = mid + 1;
        }
    }
    return left;
}
```

**Template 3: Search with Post-processing**
```java
public int binarySearch(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left + 1 < right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) {
            // Optional: return mid here if exact match is required
            right = mid;  // Or left = mid based on requirement
        } else if (nums[mid] < target) {
            left = mid;
        } else {
            right = mid;
        }
    }
    
    // Post-processing
    if (nums[left] == target) return left;
    if (nums[right] == target) return right;
    return -1;
}
```

## Common Binary Search Pitfalls

1. Off-by-one errors in the termination condition
2. Incorrect handling of boundary cases
3. Forgetting to update the search indices
4. Infinite loops due to improper mid calculations
5. Incorrect handling of duplicates
6. Integer overflow in mid-point calculation
7. Using binary search on unsorted data
