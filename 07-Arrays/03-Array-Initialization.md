# Array Initialization in Java

**Topic 3 of 27 – Arrays**

## 1. Introduction

Array initialization means assigning values to the elements of an array.

After creating an array, we can store values in its individual indexes.

For example:

```java
int[] numbers = new int[5];

numbers[0] = 10;
numbers[1] = 20;
numbers[2] = 30;
numbers[3] = 40;
numbers[4] = 50;
```

Now the array contains five integer values.

## 2. Different Ways to Initialize an Array

Java provides different ways to initialize arrays.

1. Initialization using indexes.
2. Initialization using an array initializer.
3. Declaration, creation, and initialization in separate steps.
4. Initialization using a loop.

Let's understand each method.

## 3. Initialization Using Indexes

We can assign values to array elements individually using their indexes.

### Syntax

```java
arrayName[index] = value;
```

### Example

```java
public class Main {

    public static void main(String[] args) {

        int[] numbers = new int[5];

        numbers[0] = 10;
        numbers[1] = 20;
        numbers[2] = 30;
        numbers[3] = 40;
        numbers[4] = 50;

        System.out.println(numbers[0]);
        System.out.println(numbers[1]);
        System.out.println(numbers[2]);
        System.out.println(numbers[3]);
        System.out.println(numbers[4]);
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

- `numbers[0] = 10` stores `10` at index `0`.
- `numbers[1] = 20` stores `20` at index `1`.
- `numbers[2] = 30` stores `30` at index `2`.
- `numbers[3] = 40` stores `40` at index `3`.
- `numbers[4] = 50` stores `50` at index `4`.

## 4. Initialization Using Array Initializer

We can declare and initialize an array in a single statement using curly braces `{}`.

### Syntax

```java
dataType[] arrayName = {value1, value2, value3};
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

Java automatically determines the array length from the number of values.

Here:

- Array name: `numbers`
- Data type: `int`
- Number of elements: `5`
- First index: `0`
- Last index: `4`

We do not need to specify the array size separately.

## 5. Declaration, Creation, and Initialization Separately

We can perform all three operations in separate steps.

### Example

```java
public class Main {

    public static void main(String[] args) {

        // Declaration
        int[] numbers;

        // Creation
        numbers = new int[3];

        // Initialization
        numbers[0] = 100;
        numbers[1] = 200;
        numbers[2] = 300;

        for (int i = 0; i < numbers.length; i++) {

            System.out.println(numbers[i]);
        }
    }
}
```

**Output:**

```text
100
200
300
```

### Understanding the Three Steps

| Step | Code | Meaning |
|---|---|---|
| Declaration | `int[] numbers;` | Declares the array reference. |
| Creation | `numbers = new int[3];` | Creates an array of length 3. |
| Initialization | `numbers[0] = 100;` | Assigns a value to an element. |

## 6. Initialization Using a Loop

We can also initialize an array using a loop instead of assigning values individually.

### Example: Store Numbers from 1 to 5

```java
public class Main {

    public static void main(String[] args) {

        int[] numbers = new int[5];

        for (int i = 0; i < numbers.length; i++) {

            numbers[i] = i + 1;
        }

        for (int i = 0; i < numbers.length; i++) {

            System.out.println(numbers[i]);
        }
    }
}
```

**Output:**

```text
1
2
3
4
5
```

### Explanation

The first loop initializes the array.

| Iteration | Index (`i`) | Value (`i + 1`) |
|---|---:|---:|
| 1 | 0 | 1 |
| 2 | 1 | 2 |
| 3 | 2 | 3 |
| 4 | 3 | 4 |
| 5 | 4 | 5 |

The second loop displays the initialized values.

## 7. Initializing Arrays of Different Data Types

We can initialize arrays using different data types.

### A. Integer Array

```java
int[] numbers = {10, 20, 30, 40};
```

### B. Double Array

```java
double[] prices = {10.5, 20.75, 30.25};
```

### C. Character Array

```java
char[] letters = {'A', 'B', 'C', 'D'};
```

### D. String Array

```java
String[] names = {"Ankita", "Riya", "Priya"};
```

### E. Boolean Array

```java
boolean[] results = {true, false, true};
```

Each array stores values compatible with its declared component type.

## 8. Default Values vs Initialized Values

When we create an array using `new`, Java automatically assigns default values to its elements.

If we do not explicitly initialize the elements, they retain their default values.

### Example

```java
public class Main {

    public static void main(String[] args) {

        int[] numbers = new int[5];

        numbers[0] = 10;
        numbers[1] = 20;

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
0
0
0
```

### Explanation

- Index `0` contains `10`.
- Index `1` contains `20`.
- The remaining elements contain the default value `0`.

## 9. Important: Array Initializer Syntax

When using an array initializer with curly braces, we can directly declare and initialize an array:

```java
int[] numbers = {10, 20, 30};
```

However, we cannot use this initializer directly as a separate assignment after declaration:

```java
int[] numbers;

numbers = {10, 20, 30}; // Compilation error
```

Instead, use the `new` keyword with an array initializer:

```java
int[] numbers;

numbers = new int[]{10, 20, 30};
```

This syntax is valid.

## 10. Common Mistakes

### Mistake 1: Assigning a Value to an Invalid Index

```java
int[] numbers = new int[3];

numbers[3] = 100;
```

This causes an `ArrayIndexOutOfBoundsException` because the valid indexes are `0`, `1`, and `2`.

### Mistake 2: Using an Incorrect Data Type

```java
int[] numbers = {10, 20, "Hello"};
```

This causes a compilation error because `"Hello"` is a string, not an integer.

### Mistake 3: Forgetting to Create an Array

```java
int[] numbers;

numbers[0] = 10;
```

This causes a compilation error because the local variable has not been initialized.

### Mistake 4: Confusing Array Size with Index

```java
int[] numbers = new int[5];
```

The array contains five elements, but its indexes range from `0` to `4`.

## 11. Comparison of Array Initialization Methods

| Method | Example |
|---|---|
| Using indexes | `numbers[0] = 10;` |
| Using initializer | `int[] a = {10, 20, 30};` |
| Using `new` and initializer | `int[] a = new int[]{10, 20, 30};` |
| Using a loop | `numbers[i] = i + 1;` |

## 12. Important Points to Remember

1. Initialization means assigning values to array elements.
2. Array indexes start from `0`.
3. The last valid index is `length - 1`.
4. Curly braces `{}` can initialize an array directly during declaration.
5. We can initialize elements individually using indexes.
6. Loops are useful for initializing large arrays.
7. Unassigned elements retain their default values.
8. Array initializer syntax cannot be used as a standalone assignment without `new`.

## 13. Summary

Array initialization is the process of assigning values to array elements.

Java allows us to initialize arrays using individual indexes, array initializers, and loops.

Understanding these techniques helps us store and manage multiple values efficiently.

## 14. Previous and Next Topics

**Previous Topic:** [02. Declaration and Creation of Arrays](02-Declaration-and-Creation-of-Arrays.md)

**Next Topic:** [04. Accessing and Updating Array Elements](04-Accessing-and-Updating-Array-Elements.md)
