# Copying Arrays in Java

## 1. Introduction

Sometimes, we need to create a copy of an existing array.

For example, suppose we have an array containing students' marks. We may want to create another array with the same values so that we can modify the new array without changing the original one.

Java provides several ways to copy arrays.

The commonly used methods are:

1. Manual copying using a `for` loop.
2. Using `System.arraycopy()`.
3. Using `Arrays.copyOf()`.
4. Using the `clone()` method.

Before learning these methods, it is important to understand the difference between copying an array reference and copying the actual array.

## 2. Assigning One Array to Another

Consider the following example:

```java
public class Main {
    public static void main(String[] args) {

        int[] arr1 = {10, 20, 30, 40};

        int[] arr2 = arr1;

        arr2[0] = 100;

        System.out.println("arr1:");
        for (int num : arr1) {
            System.out.print(num + " ");
        }

        System.out.println("\narr2:");
        for (int num : arr2) {
            System.out.print(num + " ");
        }
    }
}
```

### Output

```text
arr1:
100 20 30 40
arr2:
100 20 30 40
```

### Explanation

```java
int[] arr2 = arr1;
```

This statement does not create a new array.

Instead, it copies the reference of `arr1` into `arr2`.

Both variables refer to the same array in memory. Therefore, changing an element through either variable affects the same array.

<aside>

**Important:** Assigning one array variable to another copies the reference, not the actual array.

</aside>

## 3. Method 1: Copying an Array Using a for Loop

The simplest way to create an independent copy is to use a `for` loop.

We create a new array of the same length and copy each element individually.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] original = {10, 20, 30, 40};

        int[] copy = new int[original.length];

        for (int i = 0; i < original.length; i++) {
            copy[i] = original[i];
        }

        copy[0] = 100;

        System.out.println("Original Array:");
        for (int num : original) {
            System.out.print(num + " ");
        }

        System.out.println("\nCopied Array:");
        for (int num : copy) {
            System.out.print(num + " ");
        }
    }
}
```

### Output

```text
Original Array:
10 20 30 40
Copied Array:
100 20 30 40
```

### Explanation

1. `original` stores the original array.
2. `new int[original.length]` creates a new array of the same length.
3. The `for` loop copies each element from the original array.
4. Changing `copy[0]` does not affect the original array.

This method creates two separate arrays.

## 4. Method 2: Using System.arraycopy()

Java provides a built-in method called `System.arraycopy()` to copy elements from one array to another.

### Syntax

```java
System.arraycopy(source, sourcePosition,
                 destination, destinationPosition,
                 length);
```

### Parameters

| Parameter | Description |
|---|---|
| `source` | Original array |
| `sourcePosition` | Starting index in the source array |
| `destination` | Array where elements will be copied |
| `destinationPosition` | Starting index in the destination array |
| `length` | Number of elements to copy |

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] original = {10, 20, 30, 40, 50};

        int[] copy = new int[original.length];

        System.arraycopy(original, 0, copy, 0, original.length);

        System.out.println("Original Array: " +
                           Arrays.toString(original));

        System.out.println("Copied Array: " +
                           Arrays.toString(copy));
    }
}
```

### Output

```text
Original Array: [10, 20, 30, 40, 50]
Copied Array: [10, 20, 30, 40, 50]
```

### Explanation

```java
System.arraycopy(original, 0, copy, 0, original.length);
```

- `original`: Source array.
- `0`: Start copying from index 0.
- `copy`: Destination array.
- `0`: Start placing elements at index 0.
- `original.length`: Copy all elements.

This method is useful when we want to copy a complete array or a selected portion of an array.

## 5. Method 3: Using Arrays.copyOf()

Java provides the `copyOf()` method in the `Arrays` class.

It creates a new array and copies the specified number of elements.

### Syntax

```java
Arrays.copyOf(originalArray, newLength);
```

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] original = {10, 20, 30, 40};

        int[] copy = Arrays.copyOf(original, original.length);

        System.out.println("Original Array: " +
                           Arrays.toString(original));

        System.out.println("Copied Array: " +
                           Arrays.toString(copy));
    }
}
```

### Output

```text
Original Array: [10, 20, 30, 40]
Copied Array: [10, 20, 30, 40]
```

### Explanation

```java
Arrays.copyOf(original, original.length);
```

- `original` is the array being copied.
- `original.length` specifies the length of the new array.

The method returns a new array containing the copied elements.

### Copying an Array with a Different Length

We can also specify a different length.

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

### Output

```text
[10, 20, 30, 0, 0]
```

### Explanation

The original array contains three elements, but the new array has a length of five.

The additional positions contain the default value of the element type.

For an `int` array, the default value is `0`.

If the requested length is smaller than the original array's length, the extra elements are not included.

## 6. Method 4: Using the clone() Method

Java arrays provide a built-in `clone()` method.

It creates a new array containing the same elements as the original array.

### Syntax

```java
dataType[] newArray = originalArray.clone();
```

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[] original = {10, 20, 30, 40};

        int[] copy = original.clone();

        copy[0] = 100;

        System.out.println("Original Array: " +
                           Arrays.toString(original));

        System.out.println("Copied Array: " +
                           Arrays.toString(copy));
    }
}
```

### Output

```text
Original Array: [10, 20, 30, 40]
Copied Array: [100, 20, 30, 40]
```

### Explanation

```java
int[] copy = original.clone();
```

The `clone()` method creates a separate array containing the same primitive values.

Therefore, changing an element in the copied array does not change the corresponding element in the original array.

## 7. Comparison of Array Copying Methods

| Method | Description |
|---|---|
| Assignment (`=`) | Copies only the reference |
| `for` loop | Copies elements individually |
| `System.arraycopy()` | Copies a selected number of elements |
| `Arrays.copyOf()` | Creates a new array with a specified length |
| `clone()` | Creates a new array with the same length and elements |

For beginner-level programs, a `for` loop is useful for understanding how copying works. For everyday Java programming, `Arrays.copyOf()` and `System.arraycopy()` are convenient options.

## 8. Important Concept: Shallow Copy

When copying arrays that contain object references, there is one important difference.

Methods such as:

- `clone()`
- `Arrays.copyOf()`
- `System.arraycopy()`

create a **shallow copy**.

This means that the new array is separate, but the object references inside it are copied. The objects themselves are not duplicated.

For example, if an array stores references to `Student` objects, both arrays can refer to the same `Student` objects after copying.

This is different from an array of primitive values such as `int`, where each copied element contains its own value.

## 9. Common Mistakes

### Mistake 1: Thinking Assignment Creates a New Array

```java
int[] a = {1, 2, 3};

int[] b = a;
```

This does not create an independent copy. Both variables refer to the same array.

### Mistake 2: Using an Uninitialized Destination Array

```java
int[] original = {1, 2, 3};

int[] copy;

System.arraycopy(original, 0, copy, 0, 3);
```

This is incorrect because `copy` has not been initialized with an array.

Correct approach:

```java
int[] copy = new int[original.length];

System.arraycopy(original, 0, copy, 0, original.length);
```

### Mistake 3: Using an Invalid Copy Length

The source and destination arrays must have enough space for the requested copy operation.

Otherwise, `System.arraycopy()` can throw an exception at runtime.

## 10. Summary

- Assigning one array variable to another copies its reference, not the array.
- A `for` loop can copy array elements individually.
- `System.arraycopy()` copies elements from one array to another.
- `Arrays.copyOf()` creates a new array with a specified length.
- `clone()` creates a new array containing the same elements.
- Copying primitive arrays creates independent element values.
- Copying arrays of objects using these methods is a shallow copy.

## 11. Previous and Next Topics

**Previous:** [Insertion Sort](17-Insertion-Sort.md)

**Next:** [Passing Arrays to Methods](19-Passing-Arrays-to-Methods.md)
