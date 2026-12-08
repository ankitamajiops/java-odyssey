# Binary Search in Java

## 1. Introduction

Binary Search is an efficient searching algorithm used to find a particular element in a **sorted array**.

Instead of checking every element one by one, Binary Search repeatedly divides the search range into two halves.

It compares the target element with the middle element of the current search range.

Based on the comparison, it eliminates the half that cannot contain the target.

## 2. Important Requirement

**Binary Search works correctly only when the array is sorted.**

For example:

```java
int[] numbers = {10, 20, 30, 40, 50, 60, 70};
```

This array is sorted in ascending order, so Binary Search can be applied.

An unsorted array must be sorted first if we want to use the standard Binary Search algorithm.

## 3. How Binary Search Works

Consider this sorted array:

```java
int[] numbers = {10, 20, 30, 40, 50, 60, 70};
```

Suppose we want to search for:

```java
int target = 50;
```

Binary Search uses three important variables:

| Variable | Meaning |
|---|---|
| `low` | Starting index of the search range |
| `high` | Ending index of the search range |
| `mid` | Middle index of the search range |

Initially:

```java
low = 0;
high = numbers.length - 1;
```

The middle index is calculated using:

```java
mid = low + (high - low) / 2;
```

The algorithm compares the middle element with the target.

- If both are equal, the target is found.
- If the target is smaller, search the left half.
- If the target is larger, search the right half.

## 4. Step-by-Step Dry Run

Array:

```java
int[] numbers = {10, 20, 30, 40, 50, 60, 70};
```

Target:

```java
int target = 50;
```

**First iteration**

- `low = 0`
- `high = 6`
- `mid = 3`
- `numbers[3] = 40`

Since `50 > 40`, search the right half.

Update:

```java
low = mid + 1;
```

**Second iteration**

- `low = 4`
- `high = 6`
- `mid = 5`
- `numbers[5] = 60`

Since `50 < 60`, search the left half.

Update:

```java
high = mid - 1;
```

**Third iteration**

- `low = 4`
- `high = 4`
- `mid = 4`
- `numbers[4] = 50`

Target found at index `4`.

### Dry Run Table

| Iteration | Low | High | Mid | Middle Element | Result |
|---|---:|---:|---:|---:|---|
| 1 | 0 | 6 | 3 | 40 | Search right |
| 2 | 4 | 6 | 5 | 60 | Search left |
| 3 | 4 | 4 | 4 | 50 | Target found |

## 5. Binary Search Algorithm

1. Initialize `low` to `0`.
2. Initialize `high` to `array.length - 1`.
3. Repeat while `low <= high`:
   - Calculate the middle index.
   - Compare the middle element with the target.
   - If equal, return the middle index.
   - If the target is smaller, update `high = mid - 1`.
   - If the target is larger, update `low = mid + 1`.
4. If the loop ends, return `-1`.

## 6. Pseudocode

```text
START

Take a sorted array
Take the target element

low = 0
high = array length - 1

WHILE low <= high

    mid = low + (high - low) / 2

    IF array[mid] == target
        RETURN mid

    ELSE IF target < array[mid]
        high = mid - 1

    ELSE
        low = mid + 1

END WHILE

RETURN -1

STOP
```

## 7. Java Program Using Binary Search

```java
public class BinarySearch {

    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50, 60, 70};

        int target = 50;

        int low = 0;
        int high = numbers.length - 1;

        int result = -1;

        while (low <= high) {

            int mid = low + (high - low) / 2;

            if (numbers[mid] == target) {

                result = mid;
                break;

            } else if (target < numbers[mid]) {

                high = mid - 1;

            } else {

                low = mid + 1;
            }
        }

        if (result != -1) {
            System.out.println("Element found at index: " + result);
        } else {
            System.out.println("Element not found");
        }
    }
}
```

### Output

```text
Element found at index: 4
```

## 8. Understanding the Code

### Step 1: Create a sorted array

```java
int[] numbers = {10, 20, 30, 40, 50, 60, 70};
```

The array is arranged in ascending order.

### Step 2: Define the target

```java
int target = 50;
```

This is the element we want to find.

### Step 3: Initialize the search range

```java
int low = 0;
int high = numbers.length - 1;
```

The search initially covers the entire array.

### Step 4: Calculate the middle index

```java
int mid = low + (high - low) / 2;
```

This finds the middle index of the current search range.

This formula is preferred over `(low + high) / 2` because it avoids possible integer overflow when working with very large index values.

### Step 5: Compare the middle element

```java
if (numbers[mid] == target)
```

If the middle element equals the target, the search is successful.

### Step 6: Search the left half

```java
else if (target < numbers[mid]) {
    high = mid - 1;
}
```

If the target is smaller than the middle element, the right half is eliminated.

### Step 7: Search the right half

```java
else {
    low = mid + 1;
}
```

If the target is greater than the middle element, the left half is eliminated.

### Step 8: Handle unsuccessful searching

If `low` becomes greater than `high`, the search range is empty.

This means the target does not exist in the array.

## 9. Binary Search Using a Method

We can create a separate method to make Binary Search reusable.

```java
public class BinarySearch {

    static int search(int[] arr, int target) {

        int low = 0;
        int high = arr.length - 1;

        while (low <= high) {

            int mid = low + (high - low) / 2;

            if (arr[mid] == target) {
                return mid;
            } else if (target < arr[mid]) {
                high = mid - 1;
            } else {
                low = mid + 1;
            }
        }

        return -1;
    }

    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50, 60, 70};

        int result = search(numbers, 50);

        if (result != -1) {
            System.out.println("Element found at index: " + result);
        } else {
            System.out.println("Element not found");
        }
    }
}
```

### Output

```text
Element found at index: 4
```

## 10. What Happens When the Element Is Not Found?

Consider:

```java
int[] numbers = {10, 20, 30, 40, 50};
int target = 100;
```

The algorithm keeps reducing the search range.

Eventually, `low` becomes greater than `high`, so the loop stops.

The method returns `-1`.

Output:

```text
Element not found
```

## 11. Binary Search vs Linear Search

| Feature | Linear Search | Binary Search |
|---|---|---|
| Working | Checks elements one by one | Divides the search range into halves |
| Sorting required | No | Yes |
| Best-case time | O(1) | O(1) |
| Worst-case time | O(n) | O(log n) |
| Suitable for | Small or unsorted arrays | Sorted arrays |

## 12. Time and Space Complexity

Let `n` represent the number of elements in the array.

| Case | Time Complexity | Explanation |
|---|---|---|
| Best Case | O(1) | Target is the middle element in the first comparison |
| Average Case | O(log n) | Search range repeatedly becomes smaller |
| Worst Case | O(log n) | Several divisions are required before finding the target or concluding it is absent |

**Space Complexity:** O(1) for the iterative implementation.

The iterative approach uses only a few additional variables.

## 13. Advantages of Binary Search

- Efficient for large, sorted arrays.
- Requires fewer comparisons than Linear Search in many cases.
- Has O(log n) worst-case time complexity.
- Uses constant additional space in its iterative form.

## 14. Limitations of Binary Search

- Requires sorted data.
- Maintaining sorted data can require additional work.
- It is not directly suitable for unsorted arrays.
- It is most useful when the data structure supports efficient access to middle elements, as arrays do.

## 15. Common Mistakes

1. **Using an unsorted array:** Standard Binary Search requires sorted data.

2. **Incorrect loop condition:** Use `low <= high` so that a search range containing one element is also checked.

3. **Incorrect middle calculation:** Use `low + (high - low) / 2`.

4. **Incorrect boundary updates:** Use `mid - 1` for the left half and `mid + 1` for the right half.

5. **Forgetting the not-found case:** Return `-1` when the search finishes without finding the target.

6. **Confusing index and value:** `mid` is an index, while `arr[mid]` is the element at that index.

## 16. Summary

- Binary Search is an efficient searching algorithm.
- It works on sorted arrays.
- It repeatedly divides the search range into two halves.
- It uses `low`, `high`, and `mid` variables.
- It returns the target's index when found.
- It returns `-1` when the target is absent.
- Its worst-case time complexity is O(log n).
- Its iterative space complexity is O(1).

## 17. Next Topic

**Next:** [Searching in Arrays](14-Sorting-Arrays.md)

**Previous:** [Linear Search](12-Linear-Search.md)
