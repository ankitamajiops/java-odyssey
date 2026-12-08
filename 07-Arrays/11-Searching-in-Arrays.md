# Searching in Arrays in Java

## 1. Introduction

Searching in an array means finding whether a particular element exists in the array and, if it does, determining its position (index).

For example, consider the following array:

```java
int[] numbers = {10, 20, 30, 40, 50};
```

Suppose we want to find the number `30`.

The searching process checks the array to determine whether `30` exists. If found, its index is `2`.

## 2. Important Searching Terms

| Term | Meaning |
|---|---|
| Array | Collection of elements to search |
| Target / Key | Element we want to find |
| Index | Position of an element in the array |
| Found | Indicates whether the target exists |
| Not Found | Indicates that the target does not exist |

## 3. Why Is Searching Required?

Searching is useful when we need to:

- Find a particular number in a list.
- Check whether a student roll number exists.
- Find a product in an inventory.
- Check whether a particular name is stored in an array.
- Locate a specific value in a collection of data.

## 4. Basic Working of Searching

Consider this array:

```java
int[] numbers = {5, 12, 18, 25, 30};
```

Target element:

```java
int target = 18;
```

The searching process needs to determine whether `18` is present.

Since `18` is at index `2`, the search result is `2`.

Remember that Java array indexing starts from `0`.

## 5. Types of Searching

There are two commonly studied searching techniques.

### A. Linear Search

Linear Search checks array elements one by one until the target is found or the array ends.

Example:

```java
int[] numbers = {10, 20, 30, 40, 50};
int target = 30;
```

The algorithm checks elements sequentially:

1. Check `10`.
2. Check `20`.
3. Check `30`.
4. Target found at index `2`.

**Important:** Linear Search works with both sorted and unsorted arrays.

Time Complexity: `O(n)` in the worst case.

We will study this algorithm in detail in the next topic.

### B. Binary Search

Binary Search repeatedly divides the search range into two halves.

Instead of checking every element, it compares the target with the middle element and eliminates half of the remaining search range.

**Important:** Binary Search requires the array to be sorted.

Time Complexity: `O(log n)` in the usual worst-case analysis.

We will study this algorithm in detail in Topic 13.

## 6. Linear Search vs Binary Search

| Feature | Linear Search | Binary Search |
|---|---|---|
| Working | Checks elements one by one | Divides the search range into halves |
| Sorting required | No | Yes |
| Worst-case time complexity | O(n) | O(log n) |
| Suitable for | Small or unsorted arrays | Sorted arrays |

## 7. What Happens When an Element Is Not Found?

Suppose we have:

```java
int[] numbers = {10, 20, 30, 40, 50};
int target = 100;
```

The target `100` does not exist in the array.

A common convention in Java searching programs is to return `-1` when the element is not found.

Why `-1`?

Because valid array indices start from `0`, so `-1` cannot be a valid index.

## 8. Handling Duplicate Elements

Consider this array:

```java
int[] numbers = {10, 20, 30, 20, 40};
```

The element `20` appears more than once.

A searching algorithm may be designed to:

- Find the first occurrence.
- Find the last occurrence.
- Find all occurrences.

The required result depends on the problem.

## 9. Basic Searching Logic

The general logic of searching can be represented using pseudocode:

```text
START

Take an array
Take the target element

Search for the target in the array

IF target is found
    Display its position
ELSE
    Display "Element not found"

STOP
```

The exact searching process depends on the algorithm being used.

## 10. Common Mistakes

1. **Confusing index with element:** An element's value and its index are different.

2. **Ignoring zero-based indexing:** The first element is at index `0`, not `1`.

3. **Using Binary Search on an unsorted array:** Binary Search requires sorted data.

4. **Forgetting the not-found case:** Always consider what should happen if the target does not exist.

5. **Ignoring duplicate values:** Decide whether the problem requires the first occurrence, last occurrence, or all occurrences.

## 11. Summary

- Searching means finding a particular element in an array.
- The target or key is the value we want to find.
- Linear Search checks elements one by one.
- Binary Search repeatedly divides the search range into halves.
- Linear Search works on sorted and unsorted arrays.
- Binary Search requires a sorted array.
- `-1` is commonly used to indicate that an element was not found.
- Searching can return the first occurrence, last occurrence, or all occurrences.

## 12. Next Topic

**Next:** [Linear Search in Java](12-Linear-Search.md)

**Previous:** [Finding Maximum and Minimum Elements](10-Finding-Maximum-and-Minimum-Elements.md)
