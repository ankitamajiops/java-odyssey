# Common Array Problems in Java

## 1. Introduction

Arrays are commonly used to solve programming problems involving collections of elements.

In this guide, we will learn how to solve some important array problems using loops, conditions, and basic array operations.

These problems will help strengthen your problem-solving skills and prepare you for DSA.

## 2. Find the Sum of Array Elements

Calculate the total sum of all elements in an array.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        int sum = 0;

        for (int i = 0; i < arr.length; i++) {
            sum += arr[i];
        }

        System.out.println("Sum = " + sum);
    }
}
```

**Output:**

```text
Sum = 150
```

**Explanation:**

- Initialize `sum` with `0`.
- Traverse the array using a loop.
- Add each element to `sum`.
- Print the final result.

## 3. Find the Average of Array Elements

The average is calculated by dividing the sum of elements by the number of elements.

Formula:

```text
Average = Sum / Number of Elements
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        int sum = 0;

        for (int i = 0; i < arr.length; i++) {
            sum += arr[i];
        }

        double average = (double) sum / arr.length;

        System.out.println("Average = " + average);
    }
}
```

**Output:**

```text
Average = 30.0
```

**Important:** Type casting ensures that division produces a decimal result when necessary.

Also, check that the array is not empty before dividing by its length.

## 4. Find the Largest Element

Find the maximum element present in an array.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] arr = {15, 8, 42, 23, 10};

        int max = arr[0];

        for (int i = 1; i < arr.length; i++) {

            if (arr[i] > max) {
                max = arr[i];
            }
        }

        System.out.println("Largest element = " + max);
    }
}
```

**Output:**

```text
Largest element = 42
```

**Explanation:**

- Assume the first element is the largest.
- Compare it with the remaining elements.
- Update `max` whenever a larger element is found.

## 5. Find the Smallest Element

Find the minimum element present in an array.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] arr = {15, 8, 42, 23, 10};

        int min = arr[0];

        for (int i = 1; i < arr.length; i++) {

            if (arr[i] < min) {
                min = arr[i];
            }
        }

        System.out.println("Smallest element = " + min);
    }
}
```

**Output:**

```text
Smallest element = 8
```

## 6. Count Even and Odd Numbers

Count how many elements in an array are even and how many are odd.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] arr = {1, 2, 3, 4, 5, 6};

        int even = 0;
        int odd = 0;

        for (int i = 0; i < arr.length; i++) {

            if (arr[i] % 2 == 0) {
                even++;
            } else {
                odd++;
            }
        }

        System.out.println("Even numbers = " + even);
        System.out.println("Odd numbers = " + odd);
    }
}
```

**Output:**

```text
Even numbers = 3
Odd numbers = 3
```

**Explanation:**

- If a number is divisible by `2`, it is even.
- Otherwise, it is odd.
- Increment the corresponding counter.

## 7. Search for an Element

Check whether a particular element exists in an array.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        int target = 30;
        boolean found = false;

        for (int i = 0; i < arr.length; i++) {

            if (arr[i] == target) {
                found = true;
                break;
            }
        }

        if (found) {
            System.out.println("Element found");
        } else {
            System.out.println("Element not found");
        }
    }
}
```

**Output:**

```text
Element found
```

This approach uses linear search.

## 8. Find the Index of an Element

Find the index at which a particular element is present.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        int target = 40;
        int index = -1;

        for (int i = 0; i < arr.length; i++) {

            if (arr[i] == target) {
                index = i;
                break;
            }
        }

        System.out.println("Index = " + index);
    }
}
```

**Output:**

```text
Index = 3
```

If the element is not found, `index` remains `-1`.

## 9. Count Occurrences of an Element

Count how many times a particular element appears in an array.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 10, 30, 10, 40};

        int target = 10;
        int count = 0;

        for (int i = 0; i < arr.length; i++) {

            if (arr[i] == target) {
                count++;
            }
        }

        System.out.println("Occurrences = " + count);
    }
}
```

**Output:**

```text
Occurrences = 3
```

## 10. Reverse an Array

Reverse the order of elements in an array.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        int left = 0;
        int right = arr.length - 1;

        while (left < right) {

            int temp = arr[left];
            arr[left] = arr[right];
            arr[right] = temp;

            left++;
            right--;
        }

        System.out.println(Arrays.toString(arr));
    }
}
```

**Output:**

```text
[50, 40, 30, 20, 10]
```

**Explanation:**

- Start with two pointers.
- `left` points to the first element.
- `right` points to the last element.
- Swap the elements.
- Move both pointers towards the center.
- Stop when the pointers meet or cross.

## 11. Copy One Array Into Another

Create a copy of an existing array using a loop.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] original = {10, 20, 30, 40};

        int[] copy = new int[original.length];

        for (int i = 0; i < original.length; i++) {
            copy[i] = original[i];
        }

        System.out.println(Arrays.toString(copy));
    }
}
```

**Output:**

```text
[10, 20, 30, 40]
```

## 12. Find the Second Largest Distinct Element

Find the second largest distinct value in an array.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 50, 30, 50, 40};

        int largest = Integer.MIN_VALUE;
        int secondLargest = Integer.MIN_VALUE;

        for (int i = 0; i < arr.length; i++) {

            if (arr[i] > largest) {

                secondLargest = largest;
                largest = arr[i];

            } else if (arr[i] > secondLargest && arr[i] != largest) {

                secondLargest = arr[i];
            }
        }

        if (secondLargest == Integer.MIN_VALUE) {
            System.out.println("Second largest distinct element does not exist");
        } else {
            System.out.println("Second largest = " + secondLargest);
        }
    }
}
```

**Output:**

```text
Second largest = 40
```

**Explanation:**

- `largest` stores the largest value.
- `secondLargest` stores the second largest distinct value.
- When a new largest value is found, the previous largest becomes the second largest.
- Duplicate occurrences of the largest value are ignored.

The example assumes the array contains ordinary integer values and uses `Integer.MIN_VALUE` as an initial marker.

## 13. Check Whether an Array Is Sorted

Check whether the elements are arranged in ascending order.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 40, 50};

        boolean sorted = true;

        for (int i = 0; i < arr.length - 1; i++) {

            if (arr[i] > arr[i + 1]) {
                sorted = false;
                break;
            }
        }

        if (sorted) {
            System.out.println("Array is sorted");
        } else {
            System.out.println("Array is not sorted");
        }
    }
}
```

**Output:**

```text
Array is sorted
```

The comparison checks whether each element is greater than the next one. Equal adjacent values are allowed.

## 14. Move All Zeros to the End

Move all zero elements to the end while maintaining the relative order of non-zero elements.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr = {0, 1, 0, 3, 12};

        int index = 0;

        for (int i = 0; i < arr.length; i++) {

            if (arr[i] != 0) {
                arr[index] = arr[i];
                index++;
            }
        }

        while (index < arr.length) {
            arr[index] = 0;
            index++;
        }

        System.out.println(Arrays.toString(arr));
    }
}
```

**Output:**

```text
[1, 3, 12, 0, 0]
```

**Explanation:**

- Copy each non-zero element to the next available position.
- Fill the remaining positions with zeros.
- The relative order of non-zero elements stays unchanged.

## 15. Merge Two Arrays

Combine two arrays into one larger array.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr1 = {10, 20, 30};
        int[] arr2 = {40, 50, 60};

        int[] merged = new int[arr1.length + arr2.length];

        for (int i = 0; i < arr1.length; i++) {
            merged[i] = arr1[i];
        }

        for (int i = 0; i < arr2.length; i++) {
            merged[arr1.length + i] = arr2[i];
        }

        System.out.println(Arrays.toString(merged));
    }
}
```

**Output:**

```text
[10, 20, 30, 40, 50, 60]
```

## 16. Find Duplicate Elements

Print elements that occur more than once.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 30, 20, 40, 10};

        System.out.println("Duplicate elements:");

        for (int i = 0; i < arr.length; i++) {

            boolean alreadyChecked = false;

            for (int k = 0; k < i; k++) {
                if (arr[i] == arr[k]) {
                    alreadyChecked = true;
                    break;
                }
            }

            if (alreadyChecked) {
                continue;
            }

            for (int j = i + 1; j < arr.length; j++) {

                if (arr[i] == arr[j]) {
                    System.out.println(arr[i]);
                    break;
                }
            }
        }
    }
}
```

**Output:**

```text
Duplicate elements:
10
20
```

This approach uses nested loops and avoids printing the same duplicate value more than once.

## 17. Find the Frequency of Each Element

Count how many times each distinct element appears.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] arr = {10, 20, 10, 30, 20, 10};

        for (int i = 0; i < arr.length; i++) {

            boolean alreadyCounted = false;

            for (int k = 0; k < i; k++) {
                if (arr[i] == arr[k]) {
                    alreadyCounted = true;
                    break;
                }
            }

            if (alreadyCounted) {
                continue;
            }

            int count = 0;

            for (int j = 0; j < arr.length; j++) {

                if (arr[i] == arr[j]) {
                    count++;
                }
            }

            System.out.println(arr[i] + " appears " + count + " times");
        }
    }
}
```

**Output:**

```text
10 appears 3 times
20 appears 2 times
30 appears 1 times
```

## 18. Important Concepts Used

| Concept | Where it is used |
|---|---|
| `for` loop | Traversing arrays |
| `while` loop | Reversing arrays |
| `if-else` | Checking conditions |
| `%` operator | Checking even and odd numbers |
| Temporary variable | Swapping elements |
| Boolean variable | Tracking search results |
| Nested loops | Finding duplicates and frequencies |
| Two pointers | Reversing arrays |
| `Arrays.toString()` | Printing arrays |

## 19. Time Complexity Overview

Let `n` represent the number of elements in an array.

| Problem | Time Complexity |
|---|---|
| Sum of elements | O(n) |
| Average | O(n) |
| Largest element | O(n) |
| Smallest element | O(n) |
| Count even and odd | O(n) |
| Linear search | O(n) |
| Count occurrences | O(n) |
| Reverse array | O(n) |
| Copy array using loop | O(n) |
| Check sorted array | O(n) |
| Move zeros | O(n) |
| Merge two arrays | O(n + m) |
| Find duplicates using nested loops | O(n²) |
| Frequency using nested loops | O(n²) |

## 20. Important Points to Remember

- Always check array length before accessing elements.
- Use `arr.length` to get the number of elements.
- Initialize maximum and minimum using an existing element when the array is non-empty.
- Use two pointers for efficient in-place reversal.
- Use nested loops carefully because they can increase time complexity.
- Handle empty arrays and arrays with repeated values.
- Understand the logic before trying to memorize code.

## 21. Previous and Next Topics

**Previous:** [Arrays Class](25-Arrays-Class.md)

**Next:** [Arrays Best Practices](27-Arrays-Best-Practices.md)
