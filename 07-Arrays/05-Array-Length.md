# Array Length in Java

## 1. Introduction

In Java, every array has a fixed length that is decided when the array is created.

The **length** of an array represents the total number of elements it can store.

Java provides a built-in property called `length` to find the size of an array.

### Syntax

```java
arrayName.length
```

**Important:** `length` is a property, not a method. Therefore, we use `arrayName.length`, not `arrayName.length()`.

## 2. Finding the Length of an Array

We can use the `length` property to find how many elements an array contains.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        System.out.println("Array length: " + numbers.length);
    }
}
```

**Output:**

```text
Array length: 5
```

### Explanation

The array contains five elements:

```text
{10, 20, 30, 40, 50}
```

Therefore:

```java
numbers.length
```

returns `5`.

## 3. Array Length and Last Index

Array length and the last valid index are different.

- Array length represents the total number of elements.
- Last index represents the position of the final element.

The formula is:

```java
lastIndex = array.length - 1;
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        System.out.println("Array length: " + numbers.length);
        System.out.println("Last index: " + (numbers.length - 1));
    }
}
```

**Output:**

```text
Array length: 5
Last index: 4
```

### Understanding the Difference

| Property | Value |
|---|---:|
| Total elements | 5 |
| First index | 0 |
| Last index | 4 |
| Array length | 5 |

Remember that if an array has `n` elements, its valid indexes range from `0` to `n - 1`.

## 4. Using Array Length in a for Loop

The `length` property is commonly used in loops to access every element of an array.

Instead of manually writing the final index, we can use `array.length`.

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

The loop starts with `i = 0` and continues while:

```java
i < numbers.length
```

Since the array length is `5`, the loop runs with indexes `0`, `1`, `2`, `3`, and `4`.

When `i` becomes `5`, the condition becomes false, and the loop stops.

## 5. Using Array Length with Different Data Types

The `length` property works with arrays of all data types.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] marks = {80, 90, 75, 85};

        double[] prices = {10.5, 20.5, 30.5};

        char[] letters = {'A', 'B', 'C'};

        String[] names = {"Ankita", "Riya", "Priya"};

        System.out.println("Marks length: " + marks.length);
        System.out.println("Prices length: " + prices.length);
        System.out.println("Letters length: " + letters.length);
        System.out.println("Names length: " + names.length);
    }
}
```

**Output:**

```text
Marks length: 4
Prices length: 3
Letters length: 3
Names length: 3
```

The `length` property works regardless of whether the array stores primitive values or reference-type values.

## 6. Length of an Empty Array

Java also allows us to create an array with zero elements.

Such an array has a length of `0`.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = new int[0];

        System.out.println("Array length: " + numbers.length);
    }
}
```

**Output:**

```text
Array length: 0
```

An empty array is different from an array reference that contains `null`.

- `new int[0]` creates a valid array with zero elements.
- `int[] numbers = null` means the reference does not point to an array.

Trying to access `numbers.length` when `numbers` is `null` causes a `NullPointerException`.

## 7. Array Length Is Fixed

Once an array is created, its length cannot be changed.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = new int[3];

        System.out.println("Original length: " + numbers.length);

        numbers[0] = 10;
        numbers[1] = 20;
        numbers[2] = 30;

        System.out.println("Updated length: " + numbers.length);
    }
}
```

**Output:**

```text
Original length: 3
Updated length: 3
```

Even after assigning values to its elements, the array length remains `3`.

If we need a different capacity, we must create another array. Java also provides collection classes such as `ArrayList` for dynamically sized collections, which we can study later.

## 8. Common Mistakes

### Mistake 1: Using parentheses with length

Incorrect:

```java
numbers.length()
```

Correct:

```java
numbers.length
```

`length` is a property, not a method.

### Mistake 2: Confusing length with the last index

Incorrect:

```java
System.out.println(numbers[numbers.length]);
```

This tries to access an index outside the valid range.

Correct:

```java
System.out.println(numbers[numbers.length - 1]);
```

This accesses the last element, provided the array is not empty.

### Mistake 3: Using `length` on a null reference

Incorrect:

```java
int[] numbers = null;

System.out.println(numbers.length);
```

This causes a `NullPointerException`.

Correct:

```java
int[] numbers = {10, 20, 30};

System.out.println(numbers.length);
```

### Mistake 4: Assuming the length changes after updating elements

Incorrect assumption:

Changing an element also changes the array length.

Correct understanding:

Updating an element changes only its value. The array length remains fixed.

## 9. Important Points to Remember

1. `length` gives the total number of elements in an array.
2. It is a property, not a method.
3. Use `arrayName.length` to find the array length.
4. The last valid index is `array.length - 1`.
5. The length of an empty array is `0`.
6. Array length is fixed after creation.
7. The `length` property works with all array data types.
8. Accessing `length` through a `null` array reference causes `NullPointerException`.

## 10. Summary

The `length` property is useful for finding the total number of elements in an array.

It is especially important when writing loops, accessing the last element, and checking valid index ranges.

```java
int[] numbers = {10, 20, 30, 40, 50};

System.out.println(numbers.length);     // 5
System.out.println(numbers.length - 1); // 4
```

---

## Navigation

- Previous: [04 - Accessing and Updating Array Elements](04-Accessing-and-Updating-Array-Elements.md)
- Next: [06 - Traversing Arrays](06-Traversing-Arrays.md)

[Back to Arrays README](README.md)
