# Traversing Arrays in Java

## 1. Introduction

**Array Traversal** means visiting each element of an array one by one to perform an operation.

For example, suppose we have an array:

```java
int[] numbers = {10, 20, 30, 40, 50};
```

If we want to print every element, calculate their sum, or search for a particular value, we need to access the elements one by one.

This process is called array traversal.

In Java, we commonly use:

1. `for` loop
2. `while` loop
3. Enhanced `for` loop (for-each loop)

## 2. Traversing an Array Using a for Loop

The traditional `for` loop is one of the most commonly used ways to traverse an array.

### Syntax

```java
for (int i = 0; i < array.length; i++) {
    // Access array[i]
}
```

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

- `int i = 0` initializes the index at `0`.
- `i < numbers.length` checks whether the index is within the array.
- `i++` increases the index by one after each iteration.
- `numbers[i]` accesses the current element.

The loop visits indexes `0`, `1`, `2`, `3`, and `4`.

## 3. Understanding the Execution of a for Loop

Consider the following array:

```java
int[] numbers = {10, 20, 30};
```

Loop:

```java
for (int i = 0; i < numbers.length; i++) {
    System.out.println(numbers[i]);
}
```

The execution takes place as follows:

| Iteration | Index (`i`) | Element (`numbers[i]`) |
|---|---:|---:|
| 1 | 0 | 10 |
| 2 | 1 | 20 |
| 3 | 2 | 30 |

After the third iteration, `i` becomes `3`.

The condition `3 < 3` is false, so the loop terminates.

## 4. Traversing an Array Using a while Loop

We can also use a `while` loop to visit every element.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        int i = 0;

        while (i < numbers.length) {
            System.out.println(numbers[i]);
            i++;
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

1. Initialize `i` with `0`.
2. Check whether `i` is smaller than the array length.
3. Print the element at the current index.
4. Increase `i` by one.
5. Repeat until the condition becomes false.

**Important:** Always update the index inside the loop. Otherwise, the loop may continue indefinitely.

## 5. Traversing an Array Using an Enhanced for Loop

Java provides a simpler way to traverse arrays called the **enhanced for loop**, also known as the **for-each loop**.

It allows us to access each element without manually managing an index.

### Syntax

```java
for (dataType variable : arrayName) {
    // Use variable
}
```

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

In this statement:

```java
for (int number : numbers)
```

- `int` is the data type.
- `number` is the loop variable.
- `numbers` is the array being traversed.

During each iteration, the current array element is assigned to `number`.

The loop automatically moves to the next element until all elements have been visited.

## 6. Traversing an Array in Reverse Order

Sometimes we need to visit elements from the last index to the first index.

We can do this using a `for` loop.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        for (int i = numbers.length - 1; i >= 0; i--) {
            System.out.println(numbers[i]);
        }
    }
}
```

**Output:**

```text
50
40
30
20
10
```

### Explanation

- `numbers.length - 1` gives the last valid index.
- `i >= 0` ensures that the loop reaches the first element.
- `i--` decreases the index by one.

The loop visits the array from right to left.

## 7. Performing Operations During Array Traversal

Traversal is not limited to printing elements. We can perform different operations while visiting each element.

### Example 1: Calculating the Sum of Elements

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        int sum = 0;

        for (int i = 0; i < numbers.length; i++) {
            sum = sum + numbers[i];
        }

        System.out.println("Sum: " + sum);
    }
}
```

**Output:**

```text
Sum: 150
```

### Example 2: Counting Even Numbers

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 15, 20, 25, 30};

        int count = 0;

        for (int i = 0; i < numbers.length; i++) {

            if (numbers[i] % 2 == 0) {
                count++;
            }
        }

        System.out.println("Even numbers: " + count);
    }
}
```

**Output:**

```text
Even numbers: 3
```

### Example 3: Printing Only Positive Numbers

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {-10, 20, -5, 30, 0, 40};

        for (int i = 0; i < numbers.length; i++) {

            if (numbers[i] > 0) {
                System.out.println(numbers[i]);
            }
        }
    }
}
```

**Output:**

```text
20
30
40
```

## 8. Difference Between for Loop and Enhanced for Loop

| for Loop | Enhanced for Loop |
|---|---|
| Uses an index. | Does not require an index. |
| Can access elements using their positions. | Visits elements in sequence. |
| Useful for forward and reverse traversal. | Convenient for simple sequential traversal. |
| Can directly update elements using indexes. | Assigning to the loop variable does not directly update primitive array elements. |

### Example: Updating Elements

Using a traditional `for` loop:

```java
int[] numbers = {10, 20, 30};

for (int i = 0; i < numbers.length; i++) {
    numbers[i] = numbers[i] * 2;
}
```

The updated array becomes:

```text
{20, 40, 60}
```

However, assigning to the enhanced for loop variable does not update the original primitive array element:

```java
int[] numbers = {10, 20, 30};

for (int number : numbers) {
    number = number * 2;
}
```

The original array remains:

```text
{10, 20, 30}
```

This happens because `number` receives a copy of each primitive value.

## 9. Common Mistakes

### Mistake 1: Using `i <= array.length`

Incorrect:

```java
for (int i = 0; i <= numbers.length; i++) {
    System.out.println(numbers[i]);
}
```

This attempts to access an invalid index when `i` equals the array length.

Correct:

```java
for (int i = 0; i < numbers.length; i++) {
    System.out.println(numbers[i]);
}
```

### Mistake 2: Forgetting to Increment the Index

Incorrect:

```java
int i = 0;

while (i < numbers.length) {
    System.out.println(numbers[i]);
}
```

The value of `i` never changes, so the loop does not terminate normally.

Correct:

```java
int i = 0;

while (i < numbers.length) {
    System.out.println(numbers[i]);
    i++;
}
```

### Mistake 3: Starting Reverse Traversal from the Array Length

Incorrect:

```java
for (int i = numbers.length; i >= 0; i--) {
    System.out.println(numbers[i]);
}
```

The first index accessed is invalid.

Correct:

```java
for (int i = numbers.length - 1; i >= 0; i--) {
    System.out.println(numbers[i]);
}
```

### Mistake 4: Expecting the Enhanced for Loop Variable to Update Primitive Array Elements

Assigning a new value to the loop variable does not modify the original primitive array.

Use a traditional `for` loop with an index when you need to update array elements.

## 10. Important Points to Remember

1. Array traversal means visiting every element of an array.
2. A traditional `for` loop uses indexes to access elements.
3. A `while` loop can also traverse an array.
4. An enhanced `for` loop simplifies sequential traversal.
5. Reverse traversal starts from `array.length - 1`.
6. Use `i < array.length` to avoid invalid index access.
7. Use an indexed loop when you need to modify array elements.
8. Traversal can be used for printing, counting, searching, and calculating values.

## 11. Summary

Array traversal is one of the most important concepts in Java because many array operations require visiting elements one by one.

The three commonly used approaches are:

- **for loop:** Provides control over indexes.
- **while loop:** Uses a condition to control traversal.
- **Enhanced for loop:** Provides a simple way to visit every element.

Understanding array traversal will help us solve problems involving sums, averages, searching, sorting, and more.

---

## Navigation

- Previous: [05 - Array Length](05-Array-Length.md)
- Next: [07 - Taking Array Input Using Scanner](07-Taking-Array-Input-Using-Scanner.md)

[Back to Arrays README](README.md)
