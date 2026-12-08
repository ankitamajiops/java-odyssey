# Linear Search in Java

## 1. Introduction

Linear Search is a simple searching algorithm used to find a particular element in an array.

It works by checking each element one by one, starting from the first element, until:

- The target element is found.
- The entire array has been checked.

Linear Search is also known as **Sequential Search**.

## 2. How Linear Search Works

Consider the following array:

```java
int[] numbers = {10, 25, 30, 45, 50};
```

Suppose we want to search for `30`.

The algorithm checks each element sequentially:

| Index | Element | Comparison |
|---|---:|---|
| 0 | 10 | Not equal to 30 |
| 1 | 25 | Not equal to 30 |
| 2 | 30 | Target found |

The target `30` is found at index `2`.

## 3. Algorithm of Linear Search

1. Start from the first element of the array.
2. Compare the current element with the target.
3. If both are equal, return the current index.
4. Otherwise, move to the next element.
5. Repeat until the target is found or the array ends.
6. If the target is not found, return `-1`.

## 4. Pseudocode

```text
START

Take an array
Take the target element

FOR i = 0 to array length - 1
    IF array[i] == target
        RETURN i
    END IF
END FOR

RETURN -1

STOP
```

## 5. Java Program Using Linear Search

```java
public class LinearSearch {
    public static void main(String[] args) {

        int[] numbers = {10, 25, 30, 45, 50};
        int target = 30;

        int result = -1;

        for (int i = 0; i < numbers.length; i++) {

            if (numbers[i] == target) {
                result = i;
                break;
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
Element found at index: 2
```

## 6. Understanding the Code

### Step 1: Create an array

```java
int[] numbers = {10, 25, 30, 45, 50};
```

This creates an integer array containing five elements.

### Step 2: Define the target

```java
int target = 30;
```

The value `30` is the element we want to find.

### Step 3: Initialize the result

```java
int result = -1;
```

We initially assume that the target is not present.

If the target is found, we update `result` with its index.

### Step 4: Traverse the array

```java
for (int i = 0; i < numbers.length; i++)
```

The loop checks every array element, starting from index `0`.

### Step 5: Compare elements

```java
if (numbers[i] == target)
```

This checks whether the current array element is equal to the target.

### Step 6: Store the index and stop

```java
result = i;
break;
```

If the target is found:

- Store its index in `result`.
- Use `break` to stop the loop because we only need the first occurrence.

### Step 7: Display the result

```java
if (result != -1)
```

If the result is not `-1`, the element was found. Otherwise, it was not present.

## 7. Dry Run of Linear Search

Array:

```java
int[] numbers = {10, 25, 30, 45, 50};
```

Target:

```java
int target = 30;
```

<text weight="medium">Iteration-by-iteration execution</text>

| Iteration | i | numbers[i] | Condition | Result |
|---|---:|---:|---|---|
| 1 | 0 | 10 | 10 == 30 | False |
| 2 | 1 | 25 | 25 == 30 | False |
| 3 | 2 | 30 | 30 == 30 | True |

The loop stops at index `2`.

Final result: `2`

## 8. Linear Search When Element Is Not Found

Consider:

```java
int[] numbers = {10, 25, 30, 45, 50};
int target = 100;
```

The algorithm checks every element but does not find `100`.

Therefore, `result` remains `-1`.

Output:

```text
Element not found
```

## 9. Linear Search Using a Method

We can also write Linear Search inside a separate method to make the code reusable.

```java
public class LinearSearch {

    static int search(int[] arr, int target) {

        for (int i = 0; i < arr.length; i++) {

            if (arr[i] == target) {
                return i;
            }
        }

        return -1;
    }

    public static void main(String[] args) {

        int[] numbers = {10, 25, 30, 45, 50};

        int result = search(numbers, 30);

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
Element found at index: 2
```

Here:

- `search()` receives the array and target as parameters.
- It returns the index when the target is found.
- It returns `-1` when the target does not exist.

## 10. Handling Duplicate Elements

Consider:

```java
int[] numbers = {10, 20, 30, 20, 40};
```

If the target is `20`, the previous program returns index `1`, which is the first occurrence.

This happens because the loop stops using `break` after finding the first match.

To find all occurrences, we would continue searching instead of stopping at the first match.

## 11. Time and Space Complexity

Let `n` represent the number of elements in the array.

| Case | Time Complexity | Explanation |
|---|---|---|
| Best Case | O(1) | Target is at the first index |
| Average Case | O(n) | Several elements are checked |
| Worst Case | O(n) | Target is at the last index or absent |

**Space Complexity:** O(1)

Linear Search uses a constant amount of additional space because it does not require another array or data structure.

## 12. Advantages of Linear Search

- Easy to understand and implement.
- Works with sorted and unsorted arrays.
- Does not require additional memory.
- Useful for small datasets.

## 13. Limitations of Linear Search

- Can be slow for large arrays.
- May need to check every element.
- Less efficient than Binary Search for large, sorted arrays.

## 14. Common Mistakes

1. **Incorrect loop condition:** Use `i < arr.length`, not `i <= arr.length`.

2. **Incorrect initialization:** Start searching from index `0`.

3. **Forgetting the not-found case:** Return or retain `-1` when no match exists.

4. **Confusing index and value:** `i` represents the index, while `arr[i]` represents the element.

5. **Forgetting `break`:** If only the first occurrence is needed, stop after finding it.

## 15. Summary

- Linear Search checks elements one by one.
- It is also called Sequential Search.
- It works with both sorted and unsorted arrays.
- It can return the index of the target element.
- `-1` is commonly used when the target is not found.
- Its worst-case time complexity is O(n).
- Its space complexity is O(1).

## 16. Next Topic

**Next:** [Binary Search in Java](13-Binary-Search.md)

**Previous:** [Searching in Arrays](11-Searching-in-Arrays.md)
