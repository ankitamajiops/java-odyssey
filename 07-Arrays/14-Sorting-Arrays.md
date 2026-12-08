# Sorting Arrays in Java

## 1. Introduction

Sorting is the process of arranging elements in a particular order.

In Java, sorting an array means arranging its elements in either:

- **Ascending Order:** Smallest to largest.
- **Descending Order:** Largest to smallest.

For example:

Original array:

```java
int[] numbers = {40, 10, 50, 20, 30};
```

After sorting in ascending order:

```text
10 20 30 40 50
```

After sorting in descending order:

```text
50 40 30 20 10
```

## 2. Why Is Sorting Required?

Sorting makes data easier to organize, understand, and process.

Some common applications include:

- Arranging student marks from highest to lowest.
- Sorting prices from lowest to highest.
- Organizing names alphabetically.
- Arranging products based on ratings.
- Preparing data for searching algorithms.

For example, Binary Search requires sorted data to work correctly.

## 3. Types of Sorting Orders

### A. Ascending Order

In ascending order, elements are arranged from the smallest value to the largest value.

Example:

```java
int[] numbers = {50, 20, 40, 10, 30};
```

Sorted array:

```text
10 20 30 40 50
```

### B. Descending Order

In descending order, elements are arranged from the largest value to the smallest value.

Example:

```java
int[] numbers = {50, 20, 40, 10, 30};
```

Sorted array:

```text
50 40 30 20 10
```

## 4. Common Sorting Algorithms

There are several algorithms used to sort arrays.

In this section, we will introduce some basic sorting techniques.

### A. Bubble Sort

Bubble Sort repeatedly compares adjacent elements and swaps them if they are in the wrong order.

After each pass, a larger element moves toward its correct position at the end of the array when sorting in ascending order.

### B. Selection Sort

Selection Sort repeatedly finds the smallest element from the unsorted portion of the array and places it at the beginning of that portion.

### C. Insertion Sort

Insertion Sort builds a sorted portion of the array one element at a time.

Each new element is inserted into its correct position among the previously sorted elements.

We will study these three algorithms separately in the upcoming topics.

## 5. Comparison of Basic Sorting Algorithms

| Algorithm | Main Idea | Average Time Complexity |
|---|---|---|
| Bubble Sort | Compare adjacent elements and swap | O(n²) |
| Selection Sort | Select the smallest element | O(n²) |
| Insertion Sort | Insert elements into their correct position | O(n²) |

These are introductory sorting algorithms. More advanced algorithms are also used for larger datasets.

## 6. Sorting an Array Using Java's Arrays.sort()

Java provides a built-in sorting method through the `Arrays` class.

To use it, import:

```java
import java.util.Arrays;
```

### Example: Sorting in Ascending Order

```java
import java.util.Arrays;

public class ArraySorting {
    public static void main(String[] args) {

        int[] numbers = {40, 10, 50, 20, 30};

        Arrays.sort(numbers);

        System.out.println(Arrays.toString(numbers));
    }
}
```

### Output

```text
[10, 20, 30, 40, 50]
```

### Understanding the Code

- `import java.util.Arrays;` imports the Arrays utility class.
- `Arrays.sort(numbers);` sorts the array in ascending order.
- `Arrays.toString(numbers);` displays the array elements in a readable format.

**Important:** `Arrays.sort()` modifies the original array.

## 7. Sorting in Descending Order

For an array of wrapper objects such as `Integer[]`, we can use `Collections.reverseOrder()`.

Example:

```java
import java.util.Arrays;
import java.util.Collections;

public class DescendingSort {
    public static void main(String[] args) {

        Integer[] numbers = {40, 10, 50, 20, 30};

        Arrays.sort(numbers, Collections.reverseOrder());

        System.out.println(Arrays.toString(numbers));
    }
}
```

### Output

```text
[50, 40, 30, 20, 10]
```

**Important:** `Collections.reverseOrder()` cannot be used directly with primitive arrays such as `int[]`. This example uses `Integer[]`, which stores wrapper objects.

## 8. Sorting Primitive Arrays and Object Arrays

Java supports sorting both primitive arrays and object arrays.

| Array Type | Example |
|---|---|
| Primitive array | `int[] numbers` |
| Object array | `Integer[] numbers` |

Examples:

```java
int[] a = {30, 10, 20};
Arrays.sort(a);
```

```java
Integer[] b = {30, 10, 20};
Arrays.sort(b, Collections.reverseOrder());
```

## 9. Sorting and Searching

Sorting is closely related to searching.

For example, consider this unsorted array:

```java
int[] numbers = {50, 10, 40, 20, 30};
```

Binary Search cannot be correctly applied to this array in its current order.

After sorting:

```text
10 20 30 40 50
```

Binary Search can now be used.

This is why sorting is often performed before applying Binary Search.

## 10. Common Mistakes

1. **Confusing ascending and descending order:** Understand the required order before sorting.

2. **Forgetting to import Arrays:** Use `import java.util.Arrays;` when using the Arrays utility class.

3. **Expecting the original array to remain unchanged:** `Arrays.sort()` sorts the given array itself.

4. **Using reverseOrder() with primitive arrays:** Use wrapper types such as `Integer[]` with `Collections.reverseOrder()`.

5. **Using Binary Search on unsorted data:** Sort the array first when using standard Binary Search.

## 11. Summary

- Sorting means arranging elements in a particular order.
- Ascending order arranges elements from smallest to largest.
- Descending order arranges elements from largest to smallest.
- Bubble Sort, Selection Sort, and Insertion Sort are common basic sorting algorithms.
- Java provides `Arrays.sort()` for sorting arrays.
- `Collections.reverseOrder()` can be used with object arrays such as `Integer[]`.
- Sorting makes searching and data organization easier.

## 12. Next Topic

**Next:** [Bubble Sort in Java](15-Bubble-Sort.md)

**Previous:** [Binary Search](13-Binary-Search.md)
