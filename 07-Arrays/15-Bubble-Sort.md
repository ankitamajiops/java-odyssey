# Bubble Sort in Java

## 1. Introduction

Bubble Sort is a simple sorting algorithm used to arrange array elements in ascending or descending order.

It works by repeatedly comparing two adjacent elements and swapping them if they are in the wrong order.

In ascending order, larger elements gradually move toward the end of the array, just like bubbles rising to the surface.

This is why it is called **Bubble Sort**.

## 2. How Bubble Sort Works

Consider the following array:

```java
int[] numbers = {5, 3, 8, 4, 2};
```

We want to sort it in ascending order.

Bubble Sort compares adjacent elements:

- If the left element is greater than the right element, swap them.
- Otherwise, keep them in their current positions.

After completing a pass, the largest unsorted element reaches its correct position at the end.

## 3. Step-by-Step Dry Run

Original array:

```text
5 3 8 4 2
```

### Pass 1

Compare adjacent elements:

| Comparison | Action | Array |
|---|---|---|
| 5 and 3 | Swap | 3 5 8 4 2 |
| 5 and 8 | No swap | 3 5 8 4 2 |
| 8 and 4 | Swap | 3 5 4 8 2 |
| 8 and 2 | Swap | 3 5 4 2 8 |

After Pass 1:

```text
3 5 4 2 8
```

The largest element, `8`, is now in its correct position.

### Pass 2

Compare the remaining unsorted elements:

| Comparison | Action | Array |
|---|---|---|
| 3 and 5 | No swap | 3 5 4 2 8 |
| 5 and 4 | Swap | 3 4 5 2 8 |
| 5 and 2 | Swap | 3 4 2 5 8 |

After Pass 2:

```text
3 4 2 5 8
```

### Pass 3

| Comparison | Action | Array |
|---|---|---|
| 3 and 4 | No swap | 3 4 2 5 8 |
| 4 and 2 | Swap | 3 2 4 5 8 |

After Pass 3:

```text
3 2 4 5 8
```

### Pass 4

| Comparison | Action | Array |
|---|---|---|
| 3 and 2 | Swap | 2 3 4 5 8 |

After Pass 4:

```text
2 3 4 5 8
```

The array is now sorted in ascending order.

## 4. Bubble Sort Algorithm

1. Start from the first element.
2. Compare the current element with the next element.
3. If the current element is greater, swap them.
4. Continue comparing adjacent elements until the end of the unsorted portion.
5. Repeat the process for the remaining unsorted elements.
6. Stop when all elements are sorted.

## 5. Pseudocode

```text
START

Take an array

FOR i = 0 to array length - 2

    FOR j = 0 to array length - i - 2

        IF array[j] > array[j + 1]

            SWAP array[j] and array[j + 1]

        END IF

    END FOR

END FOR

Display sorted array

STOP
```

## 6. Java Program Using Bubble Sort

```java
import java.util.Arrays;

public class BubbleSort {

    public static void main(String[] args) {

        int[] numbers = {5, 3, 8, 4, 2};

        for (int i = 0; i < numbers.length - 1; i++) {

            for (int j = 0; j < numbers.length - i - 1; j++) {

                if (numbers[j] > numbers[j + 1]) {

                    int temp = numbers[j];

                    numbers[j] = numbers[j + 1];

                    numbers[j + 1] = temp;
                }
            }
        }

        System.out.println(Arrays.toString(numbers));
    }
}
```

### Output

```text
[2, 3, 4, 5, 8]
```

## 7. Understanding the Code

### Step 1: Create an array

```java
int[] numbers = {5, 3, 8, 4, 2};
```

This is the array we want to sort.

### Step 2: Outer loop

```java
for (int i = 0; i < numbers.length - 1; i++)
```

The outer loop controls the number of passes.

For an array containing `n` elements, at most `n - 1` passes are needed.

### Step 3: Inner loop

```java
for (int j = 0; j < numbers.length - i - 1; j++)
```

The inner loop compares adjacent elements.

The expression `numbers.length - i - 1` reduces the number of comparisons after every pass because the largest elements are already placed at the end.

### Step 4: Compare adjacent elements

```java
if (numbers[j] > numbers[j + 1])
```

This checks whether the left element is greater than the right element.

If true, they need to be swapped for ascending order.

### Step 5: Swap elements

```java
int temp = numbers[j];

numbers[j] = numbers[j + 1];

numbers[j + 1] = temp;
```

A temporary variable stores one value so that the two elements can exchange positions without losing either value.

## 8. Optimized Bubble Sort

The basic Bubble Sort performs all required passes even if the array becomes sorted earlier.

We can optimize it by using a boolean variable called `swapped`.

If no swapping occurs during a pass, the array is already sorted, so we can stop early.

```java
import java.util.Arrays;

public class OptimizedBubbleSort {

    public static void main(String[] args) {

        int[] numbers = {5, 3, 8, 4, 2};

        for (int i = 0; i < numbers.length - 1; i++) {

            boolean swapped = false;

            for (int j = 0; j < numbers.length - i - 1; j++) {

                if (numbers[j] > numbers[j + 1]) {

                    int temp = numbers[j];

                    numbers[j] = numbers[j + 1];

                    numbers[j + 1] = temp;

                    swapped = true;
                }
            }

            if (!swapped) {
                break;
            }
        }

        System.out.println(Arrays.toString(numbers));
    }
}
```

### Output

```text
[2, 3, 4, 5, 8]
```

## 9. Bubble Sort in Descending Order

To sort in descending order, change the comparison condition.

Ascending order:

```java
if (numbers[j] > numbers[j + 1])
```

Descending order:

```java
if (numbers[j] < numbers[j + 1])
```

Complete program:

```java
import java.util.Arrays;

public class BubbleSortDescending {

    public static void main(String[] args) {

        int[] numbers = {5, 3, 8, 4, 2};

        for (int i = 0; i < numbers.length - 1; i++) {

            for (int j = 0; j < numbers.length - i - 1; j++) {

                if (numbers[j] < numbers[j + 1]) {

                    int temp = numbers[j];

                    numbers[j] = numbers[j + 1];

                    numbers[j + 1] = temp;
                }
            }
        }

        System.out.println(Arrays.toString(numbers));
    }
}
```

### Output

```text
[8, 5, 4, 3, 2]
```

## 10. Time and Space Complexity

Let `n` represent the number of elements in the array.

| Case | Basic Bubble Sort | Optimized Bubble Sort |
|---|---|---|
| Best Case | O(n²) | O(n) |
| Average Case | O(n²) | O(n²) |
| Worst Case | O(n²) | O(n²) |

**Space Complexity:** O(1)

Bubble Sort sorts the array in place and uses only a constant amount of additional memory.

## 11. Advantages of Bubble Sort

- Easy to understand and implement.
- Useful for learning sorting concepts.
- Does not require additional arrays.
- Stable sorting algorithm when implemented using the usual adjacent-swap condition.

## 12. Limitations of Bubble Sort

- Inefficient for large datasets.
- Performs many comparisons and swaps.
- Other sorting algorithms are generally more efficient for larger arrays.

## 13. Common Mistakes

1. **Incorrect inner loop condition:** Use `j < numbers.length - i - 1` to avoid accessing an invalid next index.

2. **Incorrect comparison:** Use `>` for ascending order and `<` for descending order.

3. **Incorrect swapping:** Use a temporary variable to preserve both values.

4. **Forgetting the outer loop:** One pass is not enough to sort every possible array.

5. **Not reducing comparisons:** The last `i` elements are already in their correct positions after `i` passes.

## 14. Summary

- Bubble Sort compares adjacent elements.
- It swaps elements when they are in the wrong order.
- Each pass places another element in its correct position.
- It can sort arrays in ascending and descending order.
- Optimized Bubble Sort uses a `swapped` flag to stop early.
- Its basic worst-case time complexity is O(n²).
- Its space complexity is O(1).

## 15. Next Topic

**Next:** [Selection Sort in Java](16-Selection-Sort.md)

**Previous:** [Sorting Arrays](14-Sorting-Arrays.md)
