# Arrays Class in Java

## 1. Introduction

Java provides a built-in utility class called `Arrays` that contains several static methods for working with arrays.

It belongs to the `java.util` package.

Instead of writing separate logic for common array operations, we can use methods from the `Arrays` class.

For example, it provides methods to:

- Print array elements.
- Sort arrays.
- Search for elements.
- Compare arrays.
- Fill arrays with a specific value.
- Copy arrays.

## 2. Importing the Arrays Class

Before using the `Arrays` class, import it:

```java
import java.util.Arrays;
```

You can then call its methods using:

```java
Arrays.methodName();
```

**Important:** The methods are static, so you do not need to create an object of the `Arrays` class.

## 3. Arrays.toString()

The `toString()` method converts a one-dimensional array into a readable string.

It is commonly used to print array elements.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        System.out.println(Arrays.toString(numbers));
    }
}
```

**Output:**

```text
[10, 20, 30, 40, 50]
```

Without `Arrays.toString()`, directly printing an array reference does not display its elements in this format.

## 4. Arrays.deepToString()

The `deepToString()` method is used to print multidimensional or nested arrays in a readable format.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[][] matrix = {
            {1, 2, 3},
            {4, 5, 6}
        };

        System.out.println(Arrays.deepToString(matrix));
    }
}
```

**Output:**

```text
[[1, 2, 3], [4, 5, 6]]
```

**Remember:**
- `Arrays.toString()` is suitable for one-dimensional arrays.
- `Arrays.deepToString()` is suitable for nested arrays.

## 5. Arrays.sort()

The `sort()` method arranges array elements in ascending order.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] numbers = {50, 10, 40, 20, 30};

        Arrays.sort(numbers);

        System.out.println(Arrays.toString(numbers));
    }
}
```

**Output:**

```text
[10, 20, 30, 40, 50]
```

The original array is modified.

### Sorting a String Array

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        String[] names = {"Riya", "Ankita", "Rahul", "Aman"};

        Arrays.sort(names);

        System.out.println(Arrays.toString(names));
    }
}
```

**Output:**

```text
[Aman, Ankita, Rahul, Riya]
```

Strings are sorted according to their natural ordering.

## 6. Arrays.parallelSort()

The `parallelSort()` method sorts an array using parallel processing when appropriate.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] numbers = {50, 20, 40, 10, 30};

        Arrays.parallelSort(numbers);

        System.out.println(Arrays.toString(numbers));
    }
}
```

**Output:**

```text
[10, 20, 30, 40, 50]
```

For everyday beginner programs, `Arrays.sort()` is usually sufficient.

## 7. Arrays.binarySearch()

The `binarySearch()` method searches for an element in a sorted array.

It returns the index of the element if it is found.

**Important:** The array must be sorted according to the same ordering used for searching.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        int index = Arrays.binarySearch(numbers, 30);

        System.out.println("Element found at index: " + index);
    }
}
```

**Output:**

```text
Element found at index: 2
```

### When the Element Is Not Found

If the element is not found, the method returns a negative value based on its insertion point.

The formula is:

```text
-(insertion point) - 1
```

For example:

```java
int[] numbers = {10, 20, 30, 40, 50};

System.out.println(Arrays.binarySearch(numbers, 35));
```

**Output:**

```text
-4
```

The insertion point for `35` is index `3`, so the result is `-4`.

## 8. Arrays.equals()

The `equals()` method compares two one-dimensional arrays element by element.

It returns:
- `true` if both arrays contain the same elements in the same order.
- `false` otherwise.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] arr1 = {10, 20, 30};
        int[] arr2 = {10, 20, 30};
        int[] arr3 = {10, 20, 40};

        System.out.println(Arrays.equals(arr1, arr2));
        System.out.println(Arrays.equals(arr1, arr3));
    }
}
```

**Output:**

```text
true
false
```

### Difference Between == and Arrays.equals()

The `==` operator checks whether two array variables refer to the same array object.

`Arrays.equals()` checks whether their corresponding elements are equal.

```java
int[] a = {1, 2, 3};
int[] b = {1, 2, 3};

System.out.println(a == b);
System.out.println(Arrays.equals(a, b));
```

**Output:**

```text
false
true
```

## 9. Arrays.deepEquals()

The `deepEquals()` method compares nested arrays by checking their contents recursively.

It is useful for multidimensional arrays.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[][] a = {
            {1, 2},
            {3, 4}
        };

        int[][] b = {
            {1, 2},
            {3, 4}
        };

        System.out.println(Arrays.deepEquals(a, b));
    }
}
```

**Output:**

```text
true
```

Use `Arrays.deepEquals()` when comparing nested arrays instead of relying on `Arrays.equals()`.

## 10. Arrays.fill()

The `fill()` method assigns the same value to every element of an array.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] numbers = new int[5];

        Arrays.fill(numbers, 10);

        System.out.println(Arrays.toString(numbers));
    }
}
```

**Output:**

```text
[10, 10, 10, 10, 10]
```

### Filling a Specific Range

You can also fill only a particular range.

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] numbers = {1, 2, 3, 4, 5};

        Arrays.fill(numbers, 1, 4, 99);

        System.out.println(Arrays.toString(numbers));
    }
}
```

**Output:**

```text
[1, 99, 99, 99, 5]
```

The starting index is inclusive, while the ending index is exclusive.

## 11. Arrays.copyOf()

The `copyOf()` method creates a new array containing elements copied from an existing array.

You specify the length of the new array.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] original = {10, 20, 30};

        int[] copy = Arrays.copyOf(original, 5);

        System.out.println(Arrays.toString(copy));
    }
}
```

**Output:**

```text
[10, 20, 30, 0, 0]
```

The new array has a length of `5`.

Since the original array contains only three elements, the remaining positions receive the default value `0`.

### Copying Into a Smaller Array

```java
int[] original = {10, 20, 30, 40, 50};

int[] copy = Arrays.copyOf(original, 3);

System.out.println(Arrays.toString(copy));
```

**Output:**

```text
[10, 20, 30]
```

## 12. Arrays.copyOfRange()

The `copyOfRange()` method copies a specific portion of an array into a new array.

Syntax:

```java
Arrays.copyOfRange(array, from, to);
```

- `from` is the starting index and is inclusive.
- `to` is the ending index and is exclusive.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        int[] copy = Arrays.copyOfRange(numbers, 1, 4);

        System.out.println(Arrays.toString(copy));
    }
}
```

**Output:**

```text
[20, 30, 40]
```

The elements at indices `1`, `2`, and `3` are copied.

## 13. Quick Reference Table

| Method | Purpose |
|---|---|
| `Arrays.toString()` | Prints a one-dimensional array |
| `Arrays.deepToString()` | Prints nested arrays |
| `Arrays.sort()` | Sorts an array |
| `Arrays.parallelSort()` | Sorts using parallel processing |
| `Arrays.binarySearch()` | Searches a sorted array |
| `Arrays.equals()` | Compares one-dimensional arrays |
| `Arrays.deepEquals()` | Compares nested arrays |
| `Arrays.fill()` | Fills an array with a value |
| `Arrays.copyOf()` | Copies an array to a specified length |
| `Arrays.copyOfRange()` | Copies a selected range |

## 14. Common Mistakes

1. Forgetting to import `java.util.Arrays`.
2. Using `Arrays.binarySearch()` on an unsorted array.
3. Using `Arrays.toString()` when printing a nested array.
4. Confusing `==` with `Arrays.equals()`.
5. Forgetting that `Arrays.sort()` modifies the original array.
6. Assuming `copyOf()` changes the original array. It creates a new array.
7. Confusing the inclusive starting index and exclusive ending index in `copyOfRange()` and range-based `fill()`.

## 15. Important Points to Remember

- `Arrays` belongs to the `java.util` package.
- Its methods are static.
- `Arrays.toString()` prints one-dimensional arrays.
- `Arrays.deepToString()` prints nested arrays.
- `Arrays.sort()` sorts in ascending natural order.
- `Arrays.binarySearch()` requires a sorted array.
- `Arrays.equals()` compares array contents.
- `Arrays.deepEquals()` compares nested array contents.
- `Arrays.fill()` assigns values to array elements.
- `Arrays.copyOf()` and `Arrays.copyOfRange()` create new arrays.

## 16. Previous and Next Topics

**Previous:** [Jagged Arrays](24-Jagged-Arrays.md)

**Next:** [Common Array Problems](26-Common-Array-Problems.md)
