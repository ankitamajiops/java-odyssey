# Selection Sort in Java

## 1. Introduction

Selection Sort is a simple comparison-based sorting algorithm used to arrange array elements in ascending or descending order.

It works by repeatedly selecting the smallest element from the unsorted portion of the array and placing it at the beginning of that portion.

For ascending order, Selection Sort selects the smallest element in each pass.

## 2. How Selection Sort Works

Consider the following array:

```java
int[] numbers = {64, 25, 12, 22, 11};
```

We want to sort it in ascending order.

Selection Sort divides the array into two portions:

- **Sorted Portion:** Elements already placed in their correct positions.
- **Unsorted Portion:** Elements that still need to be sorted.

Initially, the entire array is unsorted.

In every pass:

1. Find the smallest element in the unsorted portion.
2. Swap it with the first element of the unsorted portion.
3. Expand the sorted portion by one position.

## 3. Step-by-Step Dry Run

Original array:

```text
64 25 12 22 11
```

### Pass 1

Find the smallest element in the entire array.

Smallest element = `11`

Swap `11` with the first element, `64`.

```text
11 25 12 22 64
```

### Pass 2

Now consider the remaining unsorted portion:

```text
25 12 22 64
```

Smallest element = `12`

Swap `12` with `25`.

```text
11 12 25 22 64
```

### Pass 3

Remaining unsorted portion:

```text
25 22 64
```

Smallest element = `22`

Swap `22` with `25`.

```text
11 12 22 25 64
```

### Pass 4

Remaining unsorted portion:

```text
25 64
```

Smallest element = `25`.

It is already in the correct position, so no swap is needed.

Final sorted array:

```text
11 12 22 25 64
```

### Dry Run Table

| Pass | Smallest Element | Action | Array |
|---|---:|---|---|
| 1 | 11 | Swap with 64 | 11 25 12 22 64 |
| 2 | 12 | Swap with 25 | 11 12 25 22 64 |
| 3 | 22 | Swap with 25 | 11 12 22 25 64 |
| 4 | 25 | Already in position | 11 12 22 25 64 |

## 4. Selection Sort Algorithm

1. Start from the first index.
2. Assume the current index contains the smallest element.
3. Search the remaining unsorted portion for a smaller element.
4. If a smaller element is found, update the index of the minimum element.
5. Swap the minimum element with the element at the current index.
6. Repeat until the array is sorted.

For an array of `n` elements, Selection Sort requires at most `n - 1` passes.

## 5. Pseudocode

```text
START

Take an array

FOR i = 0 to array length - 2

    minIndex = i

    FOR j = i + 1 to array length - 1

        IF array[j] < array[minIndex]

            minIndex = j

        END IF

    END FOR

    SWAP array[i] and array[minIndex]

END FOR

Display sorted array

STOP
```

## 6. Java Program Using Selection Sort

```java
import java.util.Arrays;

public class SelectionSort {

    public static void main(String[] args) {

        int[] numbers = {64, 25, 12, 22, 11};

        for (int i = 0; i < numbers.length - 1; i++) {

            int minIndex = i;

            for (int j = i + 1; j < numbers.length; j++) {

                if (numbers[j] < numbers[minIndex]) {

                    minIndex = j;
                }
            }

            int temp = numbers[i];

            numbers[i] = numbers[minIndex];

            numbers[minIndex] = temp;
        }

        System.out.println(Arrays.toString(numbers));
    }
}
```

### Output

```text
[11, 12, 22, 25, 64]
```

## 7. Understanding the Code

### Step 1: Create an array

```java
int[] numbers = {64, 25, 12, 22, 11};
```

This is the array we want to sort.

### Step 2: Outer loop

```java
for (int i = 0; i < numbers.length - 1; i++)
```

The outer loop controls the passes.

Each pass places one element in its correct position.

### Step 3: Assume the current element is minimum

```java
int minIndex = i;
```

Initially, we assume that the first element of the unsorted portion is the smallest.

`minIndex` stores its index.

### Step 4: Search for the smallest element

```java
for (int j = i + 1; j < numbers.length; j++)
```

The inner loop checks the remaining unsorted elements.

### Step 5: Compare elements

```java
if (numbers[j] < numbers[minIndex]) {
    minIndex = j;
}
```

If a smaller element is found, update `minIndex`.

### Step 6: Swap elements

```java
int temp = numbers[i];

numbers[i] = numbers[minIndex];

numbers[minIndex] = temp;
```

After finding the smallest element, swap it with the element at the current outer-loop index.

## 8. Selection Sort in Descending Order

To sort in descending order, select the largest element instead of the smallest.

Change the comparison condition:

Ascending order:

```java
if (numbers[j] < numbers[maxIndex]) {
    maxIndex = j;
}
```

Descending order:

```java
if (numbers[j] > numbers[maxIndex]) {
    maxIndex = j;
}
```

Complete program:

```java
import java.util.Arrays;

public class SelectionSortDescending {

    public static void main(String[] args) {

        int[] numbers = {64, 25, 12, 22, 11};

        for (int i = 0; i < numbers.length - 1; i++) {

            int maxIndex = i;

            for (int j = i + 1; j < numbers.length; j++) {

                if (numbers[j] > numbers[maxIndex]) {
                    maxIndex = j;
                }
            }

            int temp = numbers[i];

            numbers[i] = numbers[maxIndex];

            numbers[maxIndex] = temp;
        }

        System.out.println(Arrays.toString(numbers));
    }
}
```

### Output

```text
[64, 25, 22, 12, 11]
```

## 9. Time and Space Complexity

Let `n` represent the number of elements in the array.

| Case | Time Complexity | Explanation |
|---|---|---|
| Best Case | O(n²) | It still searches the unsorted portion in every pass |
| Average Case | O(n²) | Multiple comparisons are required |
| Worst Case | O(n²) | The same nested-loop comparisons are performed |

**Space Complexity:** O(1)

Selection Sort works in place and uses only a constant amount of additional memory.

## 10. Advantages of Selection Sort

- Simple to understand and implement.
- Uses very little additional memory.
- Performs at most `n - 1` swaps in the standard implementation.
- Useful for learning basic sorting concepts.

## 11. Limitations of Selection Sort

- Inefficient for large datasets.
- Performs O(n²) comparisons even if the array is already sorted.
- Standard Selection Sort is not stable.

## 12. Bubble Sort vs Selection Sort

| Feature | Bubble Sort | Selection Sort |
|---|---|---|
| Main idea | Compare adjacent elements | Select the smallest element |
| Swapping | Can perform many swaps | At most n - 1 swaps |
| Best-case time | O(n²) basic version; O(n) optimized version | O(n²) |
| Worst-case time | O(n²) | O(n²) |
| Stable | Yes, with the usual adjacent-swap implementation | No, in the standard implementation |

## 13. Common Mistakes

1. **Incorrect initialization:** Set `minIndex = i` at the beginning of every pass.

2. **Incorrect inner loop:** Start searching from `i + 1`, not from `i`.

3. **Incorrect comparison:** Use `<` for ascending order and `>` for descending order.

4. **Swapping too early:** Complete the search for the minimum element before performing the swap.

5. **Confusing index and value:** `minIndex` stores an index, while `numbers[minIndex]` stores the corresponding value.

## 14. Summary

- Selection Sort is a comparison-based sorting algorithm.
- It repeatedly selects the smallest element from the unsorted portion.
- It places that element at the beginning of the unsorted portion.
- It can sort arrays in ascending and descending order.
- Its best, average, and worst-case time complexities are O(n²).
- Its space complexity is O(1).
- It performs at most `n - 1` swaps in the standard implementation.

## 15. Next Topic

**Next:** [Insertion Sort in Java](17-Insertion-Sort.md)

**Previous:** [Bubble Sort](15-Bubble-Sort.md)
