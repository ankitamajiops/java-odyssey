# Accessing and Updating Array Elements in Java

## 1. Introduction

After creating and initializing an array, we often need to access its elements or change their values.

Java allows us to access and update individual array elements using their **index**.

Each element in an array has a unique index, which represents its position.

For example:

```java
int[] numbers = {10, 20, 30, 40, 50};
```

Here, we can access `10`, `20`, `30`, `40`, and `50` using their respective indexes.

## 2. Understanding Array Indexing

Java arrays use **zero-based indexing**, which means the index of the first element is `0`, not `1`.

Consider this array:

```java
int[] numbers = {10, 20, 30, 40, 50};
```

Its index positions are:

| Index | Element |
|---|---:|
| 0 | 10 |
| 1 | 20 |
| 2 | 30 |
| 3 | 40 |
| 4 | 50 |

The first element is at index `0`, and the last element is at index `4`.

**Important rule:**

The last valid index of an array is always:

```java
array.length - 1
```

For an array containing 5 elements:

```java
numbers.length = 5
```

Therefore, its valid indexes are `0` to `4`.

## 3. Accessing Array Elements

To access an individual element, use the array name followed by the index inside square brackets.

### Syntax

```java
arrayName[index]
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        System.out.println(numbers[0]);
        System.out.println(numbers[2]);
        System.out.println(numbers[4]);
    }
}
```

**Output:**

```text
10
30
50
```

### Explanation

- `numbers[0]` accesses the first element.
- `numbers[2]` accesses the third element.
- `numbers[4]` accesses the fifth element.

We can also store an accessed element in another variable.

```java
int[] numbers = {10, 20, 30, 40, 50};

int value = numbers[2];

System.out.println(value);
```

**Output:**

```text
30
```

Here, the value at index `2` is stored in the variable `value`.

## 4. Updating Array Elements

We can change the value of an existing array element by assigning a new value to its index.

### Syntax

```java
arrayName[index] = newValue;
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        numbers[2] = 100;

        System.out.println(numbers[2]);
    }
}
```

**Output:**

```text
100
```

### Explanation

Initially, the element at index `2` is `30`.

```java
numbers[2] = 100;
```

This statement replaces `30` with `100`.

The updated array becomes:

```text
{10, 20, 100, 40, 50}
```

## 5. Accessing and Updating Multiple Elements

We can access and update different elements of an array using their indexes.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] marks = {75, 80, 65, 90, 85};

        // Accessing elements
        System.out.println("First mark: " + marks[0]);
        System.out.println("Third mark: " + marks[2]);

        // Updating elements
        marks[1] = 95;
        marks[3] = 88;

        // Displaying updated elements
        System.out.println("Updated second mark: " + marks[1]);
        System.out.println("Updated fourth mark: " + marks[3]);
    }
}
```

**Output:**

```text
First mark: 75
Third mark: 65
Updated second mark: 95
Updated fourth mark: 88
```

## 6. Using Variables as Array Indexes

We do not always need to write an index directly. We can also use an integer variable as an index.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        int index = 2;

        System.out.println(numbers[index]);

        numbers[index] = 100;

        System.out.println(numbers[index]);
    }
}
```

**Output:**

```text
30
100
```

Here, the variable `index` contains `2`, so `numbers[index]` accesses the element at index `2`.

## 7. Using Expressions as Array Indexes

Java also allows expressions that produce a valid integer index.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        int index = 1;

        System.out.println(numbers[index + 2]);
    }
}
```

**Output:**

```text
40
```

### Explanation

The expression `index + 2` evaluates to `3`.

Therefore:

```java
numbers[3]
```

accesses the element `40`.

## 8. ArrayIndexOutOfBoundsException

An array has a fixed number of elements. We cannot access an index that is outside its valid range.

If we try to access an invalid index, Java throws an exception called:

`ArrayIndexOutOfBoundsException`

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30};

        System.out.println(numbers[5]);
    }
}
```

**Output (exception message varies):**

```text
Exception in thread "main" java.lang.ArrayIndexOutOfBoundsException
```

### Why does this happen?

The array contains only 3 elements.

Its valid indexes are:

```text
0, 1, 2
```

But we are trying to access index `5`, which does not exist.

### How to Avoid This Exception

Always make sure that the index is within the valid range.

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30};

        int index = 2;

        if (index >= 0 && index < numbers.length) {
            System.out.println(numbers[index]);
        } else {
            System.out.println("Invalid index");
        }
    }
}
```

**Output:**

```text
30
```

The condition checks whether the index is greater than or equal to `0` and smaller than the array length.

## 9. Difference Between Accessing and Updating

| Accessing | Updating |
|---|---|
| Reads an existing element. | Changes an existing element. |
| Does not modify the array. | Modifies the array. |
| `int x = arr[1];` | `arr[1] = 50;` |

Example:

```java
int[] arr = {10, 20, 30};

// Accessing
int value = arr[1];

// Updating
arr[1] = 50;
```

After updating, the array becomes:

```text
{10, 50, 30}
```

## 10. Common Mistakes

### Mistake 1: Starting the index from 1

Incorrect:

```java
System.out.println(numbers[1]);
```

This accesses the second element, not the first.

Correct:

```java
System.out.println(numbers[0]);
```

### Mistake 2: Accessing an invalid index

Incorrect:

```java
int[] numbers = {10, 20, 30};

System.out.println(numbers[3]);
```

The last valid index is `2`.

### Mistake 3: Using parentheses instead of square brackets

Incorrect:

```java
numbers(2);
```

Correct:

```java
numbers[2];
```

### Mistake 4: Confusing array length with the last index

For an array of length `5`, the last valid index is `4`, not `5`.

```java
int lastIndex = numbers.length - 1;
```

## 11. Important Points to Remember

1. Java arrays use zero-based indexing.
2. The first element is stored at index `0`.
3. The last valid index is `array.length - 1`.
4. Use square brackets `[]` to access array elements.
5. We can update an element using assignment.
6. Array indexes can be integer variables or valid integer expressions.
7. Accessing an invalid index causes `ArrayIndexOutOfBoundsException`.
8. Updating an element does not change the array's length.

## 12. Summary

Accessing and updating array elements are two fundamental operations in Java.

- **Accessing:** Reading a value using its index.
- **Updating:** Replacing an existing value using its index.
- **Indexing:** Identifying an element's position in an array.

Understanding these concepts is essential before learning array traversal, searching, and sorting.

---

## Navigation

- Previous: [03 - Array Initialization](03-Array-Initialization.md)
- Next: [05 - Array Length](05-Array-Length.md)

[Back to Arrays README](README.md)
