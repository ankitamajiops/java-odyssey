# Declaration and Creation of Arrays in Java

**Topic 2 of 27 – Arrays**

## 1. Introduction

Before using an array in Java, we need to declare it and create it.

These are two different steps:

1. **Declaration:** Tells Java the variable name and the type of elements the array can store.
2. **Creation:** Allocates memory for the array and determines its length.

Let's understand both steps.

## 2. Array Declaration

Array declaration means creating an array reference variable.

### Syntax

```java
dataType[] arrayName;
```

Here:
- `dataType` specifies the type of elements.
- `arrayName` is the name of the array variable.
- `[]` indicates that the variable refers to an array.

### Examples

```java
int[] numbers;
double[] prices;
char[] letters;
String[] names;
boolean[] results;
```

These statements declare array variables, but they do not yet create the arrays.

## 3. Alternative Declaration Syntax

Java also allows another declaration style:

```java
int numbers[];
double prices[];
char letters[];
```

Both styles are valid.

However, the recommended style is:

```java
int[] numbers;
```

This makes it clearer that `numbers` is an array of integers.

**Important:** When declaring multiple variables in one statement, placing brackets after the variable name can be confusing.

For example:

```java
int[] a, b;   // Both are int arrays
int c[], d;   // c is an int array, d is a normal int
```

Prefer placing brackets with the data type.

## 4. Array Creation Using the new Keyword

After declaration, we can create an array using the `new` keyword.

### Syntax

```java
arrayName = new dataType[size];
```

Here:
- `new` creates the array object.
- `dataType` specifies the element type.
- `size` specifies the number of elements.

### Example

```java
int[] numbers;

numbers = new int[5];
```

This creates an integer array that can store five elements.

The array indexes are:

```text
0, 1, 2, 3, 4
```

The last valid index is always `size - 1`.

## 5. Declaration and Creation Together

We can declare and create an array in a single statement.

### Syntax

```java
dataType[] arrayName = new dataType[size];
```

### Example

```java
public class Main {

    public static void main(String[] args) {

        int[] numbers = new int[5];

        System.out.println(numbers.length);
    }
}
```

**Output:**

```text
5
```

The array has been created with a length of five.

## 6. Understanding Memory Allocation

When we create an array using `new`, Java allocates memory for the array object.

For example:

```java
int[] numbers = new int[5];
```

Conceptually, the array looks like this:

| Index | Value |
|---|---|
| 0 | 0 |
| 1 | 0 |
| 2 | 0 |
| 3 | 0 |
| 4 | 0 |

All elements initially contain `0` because the default value of `int` is `0`.

The array variable stores a reference to the array object.

## 7. Creating Arrays of Different Data Types

We can create arrays for different Java data types.

### Integer Array

```java
int[] numbers = new int[5];
```

### Double Array

```java
double[] prices = new double[3];
```

### Character Array

```java
char[] letters = new char[4];
```

### String Array

```java
String[] names = new String[3];
```

### Boolean Array

```java
boolean[] results = new boolean[2];
```

Each array stores elements of its declared component type.

## 8. Example: Creating and Displaying an Array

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

### Explanation

1. We declare and create an integer array of size five.
2. Java initializes every element with the default value `0`.
3. The `for` loop visits each index.
4. Each element is printed.

## 9. Important: Array Size Must Be Valid

An array's length must be a non-negative integer.

### Valid Examples

```java
int[] a = new int[5];
int[] b = new int[1];
int[] c = new int[0];
```

An array of length zero is valid, but it contains no elements.

### Invalid Example

```java
int[] numbers = new int[-5];
```

This causes a `NegativeArraySizeException` at runtime.

Also, an array's length cannot be changed after creation.

## 10. Declaration vs Creation

| Declaration | Creation |
|---|---|
| Declares an array reference variable. | Creates the array object. |
| Specifies the element type. | Specifies the array length. |
| Does not allocate the array object. | Allocates memory for the array object. |
| Example: `int[] numbers;` | Example: `numbers = new int[5];` |

## 11. Common Mistakes

### Mistake 1: Accessing an Array Before Creating It

```java
int[] numbers;

System.out.println(numbers[0]);
```

This causes a compilation error because the local variable has not been initialized.

### Mistake 2: Using a Negative Size

```java
int[] numbers = new int[-3];
```

This causes a `NegativeArraySizeException` at runtime.

### Mistake 3: Confusing Array Length with Last Index

```java
int[] numbers = new int[5];
```

The length is `5`, but the last valid index is `4`.

### Mistake 4: Expecting the Array to Grow Automatically

```java
int[] numbers = new int[3];
```

This array cannot become larger by assigning a new value at index `3`. A new array or a resizable collection is needed.

## 12. Important Points to Remember

1. Array declaration specifies the array variable and its element type.
2. Array creation allocates the array object.
3. The `new` keyword is used to create arrays explicitly.
4. Array length is fixed after creation.
5. Array indexing starts from `0`.
6. The last valid index is `length - 1`.
7. A zero-length array is valid.
8. A negative array size causes `NegativeArraySizeException`.
9. Newly created arrays receive default element values.

## 13. Summary

Array declaration and creation are the first steps in working with arrays in Java.

Declaration specifies the type of array reference, while creation allocates the array object and determines its length.

We can perform both steps in one statement or separately.

## 14. Previous and Next Topics

**Previous Topic:** [01. Introduction to Arrays](01-Introduction-to-Arrays.md)

**Next Topic:** [03. Array Initialization](03-Array-Initialization.md)
