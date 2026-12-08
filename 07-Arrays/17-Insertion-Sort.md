# Insertion Sort in Java

## 1. Introduction

Insertion Sort is a simple comparison-based sorting algorithm used to arrange array elements in ascending or descending order.

It works by building a sorted portion of the array one element at a time.

Each new element is compared with the elements before it and inserted into its correct position.

**Real-life example:**

Imagine arranging playing cards in your hand.

Whenever you receive a new card, you compare it with the cards already arranged and insert it into the correct position.

Insertion Sort works in a similar way.

## 2. How Insertion Sort Works

Consider the following array:

```java
int[] numbers = {5, 3, 8, 4, 2};
```

We want to sort it in ascending order.

Insertion Sort divides the array into two portions:

- **Sorted Portion:** Elements that are already arranged.
- **Unsorted Portion:** Elements that still need to be inserted into the correct position.

Initially, the first element is considered sorted.

The algorithm then takes the next element and inserts it into the correct position in the sorted portion.

## 3. Step-by-Step Dry Run

Original array:

```text
5 3 8 4 2
```

### Initial State

The first element is considered sorted.

```text
[5] 3 8 4 2
```

### Pass 1

Take `3` as the key.

Compare it with `5`.

Since `5 > 3`, shift `5` one position to the right and insert `3`.

```text
3 5 8 4 2
```

### Pass 2

Take `8` as the key.

Compare it with `5`.

Since `5 < 8`, no shifting is required.

```text
3 5 8 4 2
```

### Pass 3

Take `4` as the key.

Compare it with `8`, `5`, and `3`.

- Shift `8` to the right.
- Shift `5` to the right.
- Insert `4` after `3`.

```text
3 4 5 8 2
```

### Pass 4

Take `2` as the key.

Compare it with `8`, `5`, `4`, and `3`.

Shift all these elements one position to the right and insert `2` at the beginning.

```text
2 3 4 5 8
```

Final sorted array:

```text
2 3 4 5 8
```

### Dry Run Table

| Pass | Key | Action | Array |
|---|---:|---|---|
| Initial | - | First element considered sorted | 5 3 8 4 2 |
| 1 | 3 | Shift 5, insert 3 | 3 5 8 4 2 |
| 2 | 8 | No shifting required | 3 5 8 4 2 |
| 3 | 4 | Shift 8 and 5, insert 4 | 3 4 5 8 2 |
| 4 | 2 | Shift 8, 5, 4, 3, insert 2 | 2 3 4 5 8 |

## 4. Important Terms

| Term | Meaning |
|---|---|
| Key | The element currently being inserted |
| Sorted Portion | The part of the array already arranged |
| Unsorted Portion | The remaining elements |
| Shifting | Moving an element one position to the right |
| Insertion | Placing the key in its correct position |

## 5. Insertion Sort Algorithm

1. Start from the second element of the array.
2. Store the current element in a variable called `key`.
3. Compare the key with the elements before it.
4. Shift elements greater than the key one position to the right.
5. Insert the key into its correct position.
6. Repeat until all elements are sorted.

## 6. Pseudocode

```text
START

Take an array

FOR i = 1 to array length - 1

    key = array[i]
    j = i - 1

    WHILE j >= 0 AND array[j] > key

        array[j + 1] = array[j]
        j = j - 1

    END WHILE

    array[j + 1] = key

END FOR

Display sorted array

STOP
```

## 7. Java Program Using Insertion Sort

```java
import java.util.Arrays;

public class InsertionSort {

    public static void main(String[] args) {

        int[] numbers = {5, 3, 8, 4, 2};

        for (int i = 1; i < numbers.length; i++) {

            int key = numbers[i];

            int j = i - 1;

            while (j >= 0 && numbers[j] > key) {

                numbers[j + 1] = numbers[j];

                j--;
            }

            numbers[j + 1] = key;
        }

        System.out.println(Arrays.toString(numbers));
    }
}
```

### Output

```text
[2, 3, 4, 5, 8]
```

## 8. Understanding the Code

### Step 1: Create an array

```java
int[] numbers = {5, 3, 8, 4, 2};
```

This is the array we want to sort.

### Step 2: Outer loop

```java
for (int i = 1; i < numbers.length; i++)
```

The loop starts from index `1` because the first element is already considered sorted.

### Step 3: Store the key

```java
int key = numbers[i];
```

The current element is stored in the variable `key`.

We need to insert this element into its correct position.

### Step 4: Initialize j

```java
int j = i - 1;
```

`j` starts from the index immediately before the key.

It is used to compare the key with the elements in the sorted portion.

### Step 5: Shift larger elements

```java
while (j >= 0 && numbers[j] > key)
```

This loop continues while:

- `j` is a valid array index.
- The current element is greater than the key.

The larger element is shifted one position to the right:

```java
numbers[j + 1] = numbers[j];
```

Then `j` moves one position to the left:

```java
j--;
```

### Step 6: Insert the key

```java
numbers[j + 1] = key;
```

Once the correct position is found, insert the key there.

## 9. Insertion Sort in Descending Order

To sort in descending order, change the comparison condition.

Ascending order:

```java
numbers[j] > key
```

Descending order:

```java
numbers[j] < key
```

Complete program:

```java
import java.util.Arrays;

public class InsertionSortDescending {

    public static void main(String[] args) {

        int[] numbers = {5, 3, 8, 4, 2};

        for (int i = 1; i < numbers.length; i++) {

            int key = numbers[i];

            int j = i - 1;

            while (j >= 0 && numbers[j] < key) {

                numbers[j + 1] = numbers[j];

                j--;
            }

            numbers[j + 1] = key;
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

| Case | Time Complexity | Explanation |
|---|---|---|
| Best Case | O(n) | Array is already sorted |
| Average Case | O(n²) | Elements may need several shifts |
| Worst Case | O(n²) | Array is in reverse order |

**Space Complexity:** O(1)

Insertion Sort works in place and uses only a constant amount of additional memory.

## 11. Advantages of Insertion Sort

- Easy to understand and implement.
- Efficient for small datasets.
- Performs well when the array is already or nearly sorted.
- Requires no additional array.
- Stable when implemented using the usual strict comparison condition.

## 12. Limitations of Insertion Sort

- Inefficient for large datasets.
- May require many shifts when elements are in reverse order.
- Its average and worst-case time complexities are O(n²).

## 13. Bubble Sort vs Selection Sort vs Insertion Sort

| Feature | Bubble Sort | Selection Sort | Insertion Sort |
|---|---|---|---|
| Main idea | Compare adjacent elements | Select the smallest element | Insert key into sorted portion |
| Best-case time | O(n²) basic; O(n) optimized | O(n²) | O(n) |
| Average-case time | O(n²) | O(n²) | O(n²) |
| Worst-case time | O(n²) | O(n²) | O(n²) |
| Stable | Yes, usual implementation | No, standard implementation | Yes, usual implementation |
| Extra space | O(1) | O(1) | O(1) |

## 14. Common Mistakes

1. **Starting the outer loop from index 0:** Start from index `1` because the first element is already considered sorted.

2. **Forgetting to store the key:** Save the current element before shifting other elements.

3. **Incorrect while condition:** Include `j >= 0` to avoid accessing an invalid index.

4. **Using the wrong comparison:** Use `>` for ascending order and `<` for descending order.

5. **Forgetting to insert the key:** After shifting elements, place the key at `numbers[j + 1]`.

6. **Confusing shifting with swapping:** Insertion Sort shifts elements to make space for the key rather than repeatedly swapping adjacent elements.

## 15. Summary

- Insertion Sort builds a sorted portion one element at a time.
- It stores the current element in a variable called `key`.
- Larger elements are shifted to the right.
- The key is inserted into its correct position.
- It works well for small and nearly sorted arrays.
- Its best-case time complexity is O(n).
- Its average and worst-case time complexities are O(n²).
- Its space complexity is O(1).

## 16. Next Topic

**Next:** [Copying Arrays in Java](18-Copying-Arrays.md)

**Previous:** [Selection Sort](16-Selection-Sort.md)
