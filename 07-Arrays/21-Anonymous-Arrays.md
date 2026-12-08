# Anonymous Arrays in Java

## 1. Introduction

In Java, an anonymous array is an array that is created without assigning it a separate variable name.

We can create an array directly when passing it to a method.

Anonymous arrays are useful when:

- We need an array only once.
- We want to pass values directly to a method.
- We do not need to store the array in a separate variable.
- We want to write shorter and cleaner code.

## 2. Creating an Anonymous Array

Normally, we create an array using a variable:

```java
int[] numbers = {10, 20, 30, 40};
```

But we can also create an array without declaring a separate variable:

```java
new int[]{10, 20, 30, 40};
```

This creates an array directly.

However, an expression like this is useful when the array is passed somewhere or assigned to another variable.

## 3. Passing an Anonymous Array to a Method

We can pass an anonymous array directly as an argument to a method.

### Example

```java
public class Main {

    static void display(int[] arr) {

        for (int num : arr) {
            System.out.print(num + " ");
        }
    }

    public static void main(String[] args) {

        display(new int[]{10, 20, 30, 40, 50});
    }
}
```

### Output

```text
10 20 30 40 50
```

### Explanation

1. We define a method named `display()`.
2. It accepts an integer array as a parameter.
3. Instead of creating a separate array variable, we pass `new int[]{10, 20, 30, 40, 50}` directly.
4. The method receives the array and prints its elements.

The array is created at the time of the method call.

## 4. Anonymous Array with a Sum Method

We can pass an anonymous array to a method that calculates the sum of its elements.

### Example

```java
public class Main {

    static int calculateSum(int[] arr) {

        int sum = 0;

        for (int num : arr) {
            sum += num;
        }

        return sum;
    }

    public static void main(String[] args) {

        int result = calculateSum(new int[]{10, 20, 30, 40});

        System.out.println("Sum = " + result);
    }
}
```

### Output

```text
Sum = 100
```

### Explanation

- An integer array is created directly inside the method call.
- The array is passed to `calculateSum()`.
- The method adds all elements.
- The calculated sum is returned and stored in `result`.

We do not need a separate array variable because we use the array only for this method call.

## 5. Anonymous Array with Different Data Types

Anonymous arrays can be created for different data types.

### Integer Array

```java
display(new int[]{10, 20, 30});
```

### Double Array

```java
displayPrices(new double[]{10.5, 20.5, 30.5});
```

### String Array

```java
displayNames(new String[]{"Ankita", "Riya", "Priya"});
```

### Character Array

```java
displayCharacters(new char[]{'A', 'B', 'C'});
```

The data type of the anonymous array must match the method parameter type.

## 6. Anonymous Array vs Normal Array

| Normal Array | Anonymous Array |
|---|---|
| Created with a variable name | Created without a separate variable name |
| Can be reused easily | Usually used directly |
| Useful when multiple operations are needed | Useful for one-time operations |
| Example: `int[] a = {1, 2, 3};` | Example: `new int[]{1, 2, 3}` |

### Normal Array Example

```java
int[] numbers = {10, 20, 30};

display(numbers);
```

### Anonymous Array Example

```java
display(new int[]{10, 20, 30});
```

Both examples pass an integer array to the `display()` method.

The main difference is that the anonymous array does not have a separately declared variable.

## 7. Important Rules

1. Anonymous arrays are created using the `new` keyword.
2. The array type must be specified.
3. Use the syntax `new dataType[]{values}`.
4. Anonymous arrays can be passed directly to methods.
5. They can also be used wherever an array expression is accepted.
6. An anonymous array can still be stored in a variable if needed.
7. The array has a fixed length after creation.

## 8. Common Mistakes

### Mistake 1: Forgetting the new Keyword

Incorrect:

```java
display(int[]{10, 20, 30});
```

Correct:

```java
display(new int[]{10, 20, 30});
```

### Mistake 2: Using an Array Initializer Alone as a Method Argument

Incorrect:

```java
display({10, 20, 30});
```

Correct:

```java
display(new int[]{10, 20, 30});
```

The `new` keyword and array type are required when creating an anonymous array expression.

### Mistake 3: Using the Wrong Array Type

If a method expects an integer array:

```java
static void display(int[] arr) {
    // Code
}
```

Pass an integer array:

```java
display(new int[]{10, 20, 30});
```

Do not pass an incompatible array type.

## 9. Summary

- An anonymous array is created without a separate variable name.
- It is created using `new dataType[]{values}`.
- It can be passed directly to a method.
- It is useful when an array is needed for a one-time operation.
- Anonymous arrays can be created for primitive and reference data types.
- Like normal arrays, anonymous arrays have a fixed length.

## 10. Previous and Next Topics

**Previous:** [Returning Arrays from Methods](20-Returning-Arrays-from-Methods.md)

**Next:** [Multidimensional Arrays](22-Multidimensional-Arrays.md)
