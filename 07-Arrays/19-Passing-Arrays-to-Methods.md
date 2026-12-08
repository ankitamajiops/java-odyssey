# Passing Arrays to Methods in Java

## 1. Introduction

In Java, we can pass an array as an argument to a method.

This allows a method to access and process multiple values stored in an array.

Instead of writing the same array-processing code repeatedly, we can create a method and pass different arrays to it.

For example, we can create methods to:

- Print array elements.
- Calculate the sum of array elements.
- Find the maximum element.
- Search for a particular value.
- Calculate the average of array elements.

## 2. Syntax

The general syntax for passing an array to a method is:

```java
returnType methodName(dataType[] arrayName) {
    // Method body
}
```

When calling the method:

```java
methodName(arrayName);
```

Here:
- `dataType[]` specifies the type of array.
- `arrayName` represents the array parameter.
- The method receives the array as an argument.

## 3. Passing an Array to a Method

Let's create a method that prints all elements of an array.

### Example

```java
public class Main {

    static void printArray(int[] arr) {

        for (int i = 0; i < arr.length; i++) {
            System.out.print(arr[i] + " ");
        }
    }

    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        printArray(numbers);
    }
}
```

### Output

```text
10 20 30 40 50
```

### Explanation

1. We create an integer array named `numbers`.
2. We define a method named `printArray()`.
3. The method accepts an integer array as its parameter.
4. We pass `numbers` when calling `printArray(numbers)`.
5. The method accesses and prints each element using a loop.

Notice that we do not need to pass every element separately.

## 4. Passing an Array to Calculate the Sum

We can pass an array to a method that calculates the sum of all its elements.

### Example

```java
public class Main {

    static int calculateSum(int[] arr) {

        int sum = 0;

        for (int i = 0; i < arr.length; i++) {
            sum += arr[i];
        }

        return sum;
    }

    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        int result = calculateSum(numbers);

        System.out.println("Sum = " + result);
    }
}
```

### Output

```text
Sum = 150
```

### Explanation

- `calculateSum()` accepts an integer array.
- The loop visits every element.
- Each element is added to `sum`.
- The `return` statement sends the final sum back to the calling method.
- The result is stored in the `result` variable.

## 5. Passing an Array to Find the Maximum Element

We can also create a method to find the largest element in an array.

### Example

```java
public class Main {

    static int findMaximum(int[] arr) {

        int max = arr[0];

        for (int i = 1; i < arr.length; i++) {

            if (arr[i] > max) {
                max = arr[i];
            }
        }

        return max;
    }

    public static void main(String[] args) {

        int[] numbers = {25, 10, 45, 15, 60};

        int maximum = findMaximum(numbers);

        System.out.println("Maximum = " + maximum);
    }
}
```

### Output

```text
Maximum = 60
```

### Explanation

1. The method receives the array.
2. We initially assume the first element is the maximum.
3. The loop compares the remaining elements with `max`.
4. If a larger element is found, `max` is updated.
5. Finally, the method returns the maximum value.

**Note:** This example assumes that the array contains at least one element. An empty array needs separate handling before accessing `arr[0]`.

## 6. Modifying an Array Inside a Method

A method can also modify the elements of an array.

### Example

```java
import java.util.Arrays;

public class Main {

    static void updateArray(int[] arr) {

        arr[0] = 100;
        arr[1] = 200;
    }

    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40};

        System.out.println("Before: " +
                           Arrays.toString(numbers));

        updateArray(numbers);

        System.out.println("After: " +
                           Arrays.toString(numbers));
    }
}
```

### Output

```text
Before: [10, 20, 30, 40]
After: [100, 200, 30, 40]
```

### Explanation

When we pass an array to a method, Java passes the value of the array reference.

The parameter `arr` refers to the same array object as `numbers`.

Therefore, when we modify an element using `arr`, the change is visible through `numbers` as well.

## 7. Does Java Pass Arrays by Reference?

This is an important concept.

Java is always **pass-by-value**.

When an array is passed to a method, the value of its reference is copied into the parameter.

This means:

- The original array and the parameter can refer to the same array object.
- Changes to array elements inside the method are visible outside the method.
- Reassigning the parameter to another array does not change the caller's array variable.

### Example: Reassigning the Array Parameter

```java
import java.util.Arrays;

public class Main {

    static void changeArray(int[] arr) {

        arr = new int[]{100, 200, 300};

        System.out.println("Inside method: " +
                           Arrays.toString(arr));
    }

    public static void main(String[] args) {

        int[] numbers = {10, 20, 30};

        changeArray(numbers);

        System.out.println("Outside method: " +
                           Arrays.toString(numbers));
    }
}
```

### Output

```text
Inside method: [100, 200, 300]
Outside method: [10, 20, 30]
```

### Explanation

1. `numbers` refers to the original array.
2. When passed to `changeArray()`, its reference value is copied into `arr`.
3. The statement `arr = new int[]{100, 200, 300};` makes the local parameter refer to a new array.
4. The original variable `numbers` still refers to the original array.

This demonstrates that Java passes the reference value by value, not the array variable itself.

## 8. Passing Different Types of Arrays

We can pass arrays of different data types to methods.

### Integer Array

```java
static void printNumbers(int[] arr) {

    for (int num : arr) {
        System.out.print(num + " ");
    }
}
```

### Double Array

```java
static void printPrices(double[] arr) {

    for (double price : arr) {
        System.out.print(price + " ");
    }
}
```

### String Array

```java
static void printNames(String[] arr) {

    for (String name : arr) {
        System.out.println(name);
    }
}
```

The parameter type must match the array type being passed.

## 9. Passing an Array to a Static Method

A static method can accept an array as a parameter.

We have already used this approach in the previous examples.

```java
public class Main {

    static void display(int[] arr) {

        for (int num : arr) {
            System.out.print(num + " ");
        }
    }

    public static void main(String[] args) {

        int[] numbers = {5, 10, 15};

        display(numbers);
    }
}
```

### Output

```text
5 10 15
```

Because `display()` is static, we can call it directly from the static `main()` method.

## 10. Common Mistakes

### Mistake 1: Passing an Array Instead of Its Elements Incorrectly

If a method expects an array:

```java
static void display(int[] arr) {
    // Code
}
```

Call it using an array:

```java
int[] numbers = {10, 20, 30};

display(numbers);
```

### Mistake 2: Accessing an Empty Array

```java
static void displayFirst(int[] arr) {

    System.out.println(arr[0]);
}
```

If the array is empty, accessing index `0` causes an `ArrayIndexOutOfBoundsException`.

Check the array length before accessing its elements.

### Mistake 3: Assuming Reassignment Changes the Original Array

Reassigning the parameter to a new array does not replace the caller's array.

However, modifying an element through the parameter changes the shared array object.

## 11. Summary

- Arrays can be passed to methods as arguments.
- The method parameter uses the array's data type followed by `[]`.
- Methods can read and modify array elements.
- Java always uses pass-by-value.
- When an array is passed, the reference value is copied.
- Changes to elements are visible through the original array.
- Reassigning the local parameter does not change the caller's array variable.
- Arrays of different data types can be passed to suitable methods.

## 12. Previous and Next Topics

**Previous:** [Copying Arrays](18-Copying-Arrays.md)

**Next:** [Returning Arrays from Methods](20-Returning-Arrays-from-Methods.md)
