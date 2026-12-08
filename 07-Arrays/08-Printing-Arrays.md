# Printing Arrays in Java

## 1. Introduction

After creating and initializing an array, we often need to display its elements.

In Java, there are different ways to print array elements.

The most common approaches are:

1. Using a `for` loop.
2. Using an enhanced `for` loop.
3. Using `Arrays.toString()`.
4. Using `Arrays.deepToString()` for nested arrays.

Let's understand each method with examples.

## 2. Printing an Array Using a for Loop

We can use a traditional `for` loop to access and print each element individually.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        for (int i = 0; i < numbers.length; i++) {
            System.out.println(numbers[i]);
        }
    }
}
```

**Output:**

```text
10
20
30
40
50
```

### Explanation

- `i = 0` starts from the first index.
- `i < numbers.length` ensures that we do not access an invalid index.
- `numbers[i]` accesses the current element.
- `System.out.println()` prints each element on a new line.

We can also print all elements on the same line using `System.out.print()`.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        for (int i = 0; i < numbers.length; i++) {
            System.out.print(numbers[i] + " ");
        }
    }
}
```

**Output:**

```text
10 20 30 40 50
```

## 3. Printing an Array Using an Enhanced for Loop

The enhanced `for` loop provides a simpler way to print array elements.

It automatically visits every element without requiring an index variable.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        for (int number : numbers) {
            System.out.println(number);
        }
    }
}
```

**Output:**

```text
10
20
30
40
50
```

### Explanation

In the statement:

```java
for (int number : numbers)
```

- `int` is the data type.
- `number` is the loop variable.
- `numbers` is the array.

During each iteration, the current element is assigned to `number`.

## 4. Printing an Array Using Arrays.toString()

Java provides a utility method called `toString()` inside the `Arrays` class.

It converts a one-dimensional array into a readable String representation.

To use this method, we need to import the `Arrays` class.

### Syntax

```java
Arrays.toString(arrayName)
```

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

### Explanation

The statement:

```java
Arrays.toString(numbers)
```

returns a readable String containing the array elements.

Unlike a loop, it displays the elements together inside square brackets.

**Important:** `Arrays.toString()` does not change the original array. It only creates a String representation of its contents.

## 5. What Happens When We Print an Array Directly?

Consider the following code:

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30};

        System.out.println(numbers);
    }
}
```

The output may look similar to:

```text
[I@6d06d69c
```

The exact output can vary.

### Why Does This Happen?

When we pass an array directly to `System.out.println()`, Java does not automatically display all its elements.

Instead, it prints a String representation of the array object.

To display the actual elements, use:

```java
System.out.println(Arrays.toString(numbers));
```

## 6. Printing Arrays of Different Data Types

The `Arrays.toString()` method works with arrays of different data types.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30};

        double[] prices = {10.5, 20.5, 30.5};

        char[] letters = {'A', 'B', 'C'};

        String[] names = {"Ankita", "Riya", "Priya"};

        System.out.println(Arrays.toString(numbers));
        System.out.println(Arrays.toString(prices));
        System.out.println(Arrays.toString(letters));
        System.out.println(Arrays.toString(names));
    }
}
```

**Output:**

```text
[10, 20, 30]
[10.5, 20.5, 30.5]
[A, B, C]
[Ankita, Riya, Priya]
```

## 7. Printing a Two-Dimensional Array Using Arrays.deepToString()

A two-dimensional array contains other arrays as its elements.

Using `Arrays.toString()` on a two-dimensional array does not display its nested elements in a readable way.

For this purpose, Java provides `Arrays.deepToString()`.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[][] matrix = {
            {1, 2, 3},
            {4, 5, 6},
            {7, 8, 9}
        };

        System.out.println(Arrays.deepToString(matrix));
    }
}
```

**Output:**

```text
[[1, 2, 3], [4, 5, 6], [7, 8, 9]]
```

### Explanation

The method:

```java
Arrays.deepToString(matrix)
```

converts the nested array structure into a readable String representation.

We will explore multidimensional arrays in detail in a later topic.

## 8. Difference Between Different Printing Methods

| Method | Purpose |
|---|---|
| `for` loop | Prints elements individually using indexes. |
| Enhanced `for` loop | Prints elements without manually managing indexes. |
| `Arrays.toString()` | Prints a one-dimensional array in a readable format. |
| `Arrays.deepToString()` | Prints nested arrays in a readable format. |
| `System.out.println(array)` | Prints the array's object representation, not its elements. |

## 9. Common Mistakes

### Mistake 1: Printing the array directly

Incorrect:

```java
System.out.println(numbers);
```

This does not display the array elements.

Correct:

```java
System.out.println(Arrays.toString(numbers));
```

### Mistake 2: Forgetting to import Arrays

Incorrect:

```java
System.out.println(Arrays.toString(numbers));
```

If the `Arrays` class is not imported or otherwise accessible, Java cannot resolve it.

Correct:

```java
import java.util.Arrays;
```

### Mistake 3: Using Arrays.toString() for nested array contents

For a two-dimensional array, `Arrays.toString()` displays the nested array references rather than all the individual values.

Use:

```java
Arrays.deepToString(matrix);
```

### Mistake 4: Confusing print() and println()

- `System.out.print()` displays output without automatically moving to a new line.
- `System.out.println()` displays output and then moves to a new line.

## 10. Important Points to Remember

1. A `for` loop can print array elements using indexes.
2. An enhanced `for` loop provides simpler sequential printing.
3. `Arrays.toString()` is useful for one-dimensional arrays.
4. `Arrays.deepToString()` is useful for nested arrays.
5. Import `java.util.Arrays` before using the `Arrays` class.
6. Printing an array directly does not display its individual elements.
7. Printing an array does not modify its contents.

## 11. Summary

Java provides multiple ways to display array elements.

For simple traversal, we can use loops. For a quick readable representation of a one-dimensional array, `Arrays.toString()` is convenient.

For nested arrays, `Arrays.deepToString()` provides a readable representation.

Understanding these approaches makes debugging and working with arrays easier.

---

## Navigation

- Previous: [07 - Taking Array Input Using Scanner](07-Taking-Array-Input-Using-Scanner.md)
- Next: [09 - Sum and Average of Array Elements](09-Sum-and-Average-of-Array-Elements.md)

[Back to Arrays README](README.md)
