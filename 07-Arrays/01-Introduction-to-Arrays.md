# Introduction to Arrays in Java

**Topic 1 of 27 – Arrays**

## 1. What Is an Array?

An array is a data structure in Java that stores multiple values of the same data type in a single variable.

Instead of creating separate variables for every value, we can store all the values together in an array.

### Example: Without Using an Array

Suppose we want to store the marks of five students.

```java
int mark1 = 85;
int mark2 = 90;
int mark3 = 78;
int mark4 = 95;
int mark5 = 88;
```

Here, we need five different variables to store five values.

This becomes difficult when we have to store hundreds or thousands of values.

### Example: Using an Array

```java
int[] marks = {85, 90, 78, 95, 88};
```

Now, all five marks are stored in a single array named `marks`.

## 2. Understanding Array Structure

An array stores elements in indexed positions.

Consider the following array:

```java
int[] numbers = {10, 20, 30, 40, 50};
```

Its structure looks like this:

| Index | Value |
|---|---|
| 0 | 10 |
| 1 | 20 |
| 2 | 30 |
| 3 | 40 |
| 4 | 50 |

**Important:** Array indexing in Java always starts from `0`.

Therefore:

- First element → Index `0`
- Second element → Index `1`
- Third element → Index `2`
- Fourth element → Index `3`
- Fifth element → Index `4`

For an array containing `n` elements, the last valid index is `n - 1`.

## 3. Why Do We Use Arrays?

Arrays are useful because they:

1. Store multiple values using a single variable.
2. Reduce the need for creating many separate variables.
3. Make data processing easier.
4. Allow us to access elements using their indexes.
5. Work efficiently with loops.
6. Help implement searching and sorting algorithms.

## 4. How to Access Array Elements

We can access individual elements using their index.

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

## 5. Changing Array Elements

We can update an array element by assigning a new value to its index.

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

The original value at index `2` was `30`. We changed it to `100`.

## 6. Important Characteristics of Arrays

### A. Fixed Size

Once an array is created, its length cannot be changed.

For example:

```java
int[] numbers = new int[5];
```

This array can store five integer elements.

If we need a dynamically resizable collection, Java provides alternatives such as `ArrayList`.

### B. Same Data Type

An array stores elements of one declared component type.

For example:

```java
int[] numbers = {10, 20, 30};

String[] names = {"Ankita", "Riya", "Priya"};
```

An `int[]` stores integer values, while a `String[]` stores string references.

### C. Index-Based Access

Each array element can be accessed using its index.

```java
int[] numbers = {10, 20, 30};

System.out.println(numbers[1]);
```

**Output:**

```text
20
```

### D. Arrays Are Objects in Java

Arrays are objects in Java, even when they store primitive values.

They are created using the `new` keyword or array initializer syntax.

## 7. Default Values in Arrays

When an array is created using `new`, its elements receive default values.

| Data Type | Default Value |
|---|---|
| `byte` | `0` |
| `short` | `0` |
| `int` | `0` |
| `long` | `0L` |
| `float` | `0.0f` |
| `double` | `0.0d` |
| `char` | `'\u0000'` |
| `boolean` | `false` |
| Reference types | `null` |

### Example

```java
public class Main {

    public static void main(String[] args) {

        int[] numbers = new int[5];

        for (int i = 0; i < numbers.length; i++) {
            System.out.println(numbers[i]);
        }
    }
}
```

**Output:**

```text
0
0
0
0
0
```

All elements contain the default value `0` because the array is created using `new int[5]`.

## 8. Array Index Out of Bounds

An array allows access only to valid indexes.

Consider:

```java
int[] numbers = {10, 20, 30};
```

Valid indexes are:

```text
0, 1, 2
```

Trying to access an invalid index causes an `ArrayIndexOutOfBoundsException`.

### Example

```java
public class Main {

    public static void main(String[] args) {

        int[] numbers = {10, 20, 30};

        System.out.println(numbers[5]);
    }
}
```

This program throws an `ArrayIndexOutOfBoundsException` because index `5` does not exist in the array.

## 9. Complete Example

Let's create a program that stores and displays the marks of five students.

```java
public class Main {

    public static void main(String[] args) {

        int[] marks = {85, 90, 78, 95, 88};

        System.out.println("Student Marks:");

        for (int i = 0; i < marks.length; i++) {

            System.out.println(marks[i]);
        }
    }
}
```

**Output:**

```text
Student Marks:
85
90
78
95
88
```

### Explanation

1. We create an integer array named `marks`.
2. We store five marks in the array.
3. We use a `for` loop to access each element.
4. We use `marks.length` to determine the number of elements.
5. Each mark is printed on a separate line.

## 10. Advantages of Arrays

- Store multiple values under one variable name.
- Easy to access elements using indexes.
- Work well with loops.
- Useful for searching and sorting.
- Reduce repetitive variable declarations.

## 11. Limitations of Arrays

- Their size is fixed after creation.
- They store elements of one declared component type.
- Inserting or deleting elements in the middle generally requires shifting elements.
- Accessing an invalid index causes an exception.

## 12. Important Points to Remember

1. An array stores multiple values of the same declared component type.
2. Array indexing starts from `0`.
3. The last valid index is `length - 1`.
4. Arrays have a fixed length.
5. Arrays are objects in Java.
6. Use `arrayName[index]` to access an element.
7. Use `arrayName.length` to find the number of elements.
8. Newly created arrays receive default values.
9. Invalid indexes cause `ArrayIndexOutOfBoundsException`.

## 13. Summary

An array is a fundamental data structure in Java that allows us to store multiple values of the same declared component type in a single variable.

Each element is identified by an index, starting from `0`.

Arrays make it easier to manage collections of values and perform operations such as traversal, searching, and sorting.

## 14. Previous and Next Topics

**Previous Section:** [Methods](../06-Methods/README.md)

**Next Topic:** [02. Declaration and Creation of Arrays](02-Declaration-and-Creation-of-Arrays.md)
