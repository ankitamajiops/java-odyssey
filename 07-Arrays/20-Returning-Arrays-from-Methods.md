# Returning Arrays from Methods in Java

## 1. Introduction

In Java, a method can return an array just like it can return an integer, double, String, or other data type.

Sometimes, we perform operations inside a method and want to send the resulting array back to the calling method.

For example, we can create methods that:

- Return an array containing numbers.
- Return an array after multiplying its elements.
- Return only even numbers from an array.
- Return a reversed array.
- Return a copy of an existing array.

## 2. Syntax

The general syntax for returning an array from a method is:

```java
dataType[] methodName() {

    // Create or process an array

    return arrayName;
}
```

Here:

- `dataType[]` represents the return type of the method.
- `methodName()` is the method name.
- `return arrayName` sends the array back to the calling method.

**Important:** The return type must match the type of array being returned.

## 3. Returning an Integer Array

Let's create a method that returns an integer array.

### Example

```java
import java.util.Arrays;

public class Main {

    static int[] getNumbers() {

        int[] numbers = {10, 20, 30, 40, 50};

        return numbers;
    }

    public static void main(String[] args) {

        int[] result = getNumbers();

        System.out.println(Arrays.toString(result));
    }
}
```

### Output

```text
[10, 20, 30, 40, 50]
```

### Explanation

1. We define a method named `getNumbers()`.
2. Its return type is `int[]` because it returns an integer array.
3. Inside the method, we create an array named `numbers`.
4. The `return` statement sends the array back.
5. In `main()`, the returned array is stored in `result`.

```java
int[] result = getNumbers();
```

This statement calls the method and stores the returned array reference.

## 4. Returning an Array Created Inside a Method

We can also create a new array inside a method and return it directly.

### Example

```java
import java.util.Arrays;

public class Main {

    static int[] createArray() {

        return new int[]{5, 10, 15, 20};
    }

    public static void main(String[] args) {

        int[] arr = createArray();

        System.out.println(Arrays.toString(arr));
    }
}
```

### Output

```text
[5, 10, 15, 20]
```

### Explanation

```java
return new int[]{5, 10, 15, 20};
```

This statement creates a new integer array and returns it.

We do not need to declare a separate array variable inside the method.

## 5. Returning an Array After Modifying Its Elements

A method can receive an array, modify its elements, and return that array.

### Example

```java
import java.util.Arrays;

public class Main {

    static int[] multiplyElements(int[] arr) {

        for (int i = 0; i < arr.length; i++) {

            arr[i] = arr[i] * 2;
        }

        return arr;
    }

    public static void main(String[] args) {

        int[] numbers = {2, 4, 6, 8};

        int[] result = multiplyElements(numbers);

        System.out.println(Arrays.toString(result));
    }
}
```

### Output

```text
[4, 8, 12, 16]
```

### Explanation

1. We pass the `numbers` array to `multiplyElements()`.
2. The method multiplies every element by 2.
3. The modified array is returned.
4. The returned reference is stored in `result`.

**Important:** In this example, the original array is also modified because the method changes the elements of the same array object.

## 6. Returning a New Array Without Modifying the Original

If we want to keep the original array unchanged, we can create a separate array inside the method.

### Example

```java
import java.util.Arrays;

public class Main {

    static int[] multiplyElements(int[] arr) {

        int[] result = new int[arr.length];

        for (int i = 0; i < arr.length; i++) {

            result[i] = arr[i] * 2;
        }

        return result;
    }

    public static void main(String[] args) {

        int[] numbers = {2, 4, 6, 8};

        int[] doubled = multiplyElements(numbers);

        System.out.println("Original: " +
                           Arrays.toString(numbers));

        System.out.println("New Array: " +
                           Arrays.toString(doubled));
    }
}
```

### Output

```text
Original: [2, 4, 6, 8]
New Array: [4, 8, 12, 16]
```

### Explanation

- The original array is passed to the method.
- A new array named `result` is created.
- Each original element is multiplied by 2 and stored in the new array.
- The new array is returned.
- The original array remains unchanged.

This approach is useful when we need to preserve the original data.

## 7. Returning Only Even Numbers from an Array

We can create a method that returns a new array containing only even numbers.

### Example

```java
import java.util.Arrays;

public class Main {

    static int[] getEvenNumbers(int[] arr) {

        int count = 0;

        // Count even numbers
        for (int num : arr) {

            if (num % 2 == 0) {
                count++;
            }
        }

        // Create an array of the required size
        int[] even = new int[count];

        int index = 0;

        // Store even numbers
        for (int num : arr) {

            if (num % 2 == 0) {
                even[index] = num;
                index++;
            }
        }

        return even;
    }

    public static void main(String[] args) {

        int[] numbers = {1, 2, 3, 4, 5, 6, 7, 8};

        int[] result = getEvenNumbers(numbers);

        System.out.println("Even Numbers: " +
                           Arrays.toString(result));
    }
}
```

### Output

```text
Even Numbers: [2, 4, 6, 8]
```

### Explanation

This method works in two stages:

**First loop:**

- Checks every element.
- Counts how many even numbers exist.

**Second loop:**

- Creates and fills an array with exactly that many positions.
- Stores each even number in the new array.

Finally, the method returns the new array.

## 8. Returning a Reversed Array

We can also create a method that returns an array containing the elements in reverse order.

### Example

```java
import java.util.Arrays;

public class Main {

    static int[] reverseArray(int[] arr) {

        int[] reversed = new int[arr.length];

        for (int i = 0; i < arr.length; i++) {

            reversed[i] = arr[arr.length - 1 - i];
        }

        return reversed;
    }

    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        int[] result = reverseArray(numbers);

        System.out.println("Original: " +
                           Arrays.toString(numbers));

        System.out.println("Reversed: " +
                           Arrays.toString(result));
    }
}
```

### Output

```text
Original: [10, 20, 30, 40, 50]
Reversed: [50, 40, 30, 20, 10]
```

### Explanation

The expression:

```java
arr[arr.length - 1 - i]
```

accesses elements from the end of the original array.

The reversed elements are stored in a separate array, so the original array remains unchanged.

## 9. Returning Different Types of Arrays

A method can return arrays of different data types.

### Returning a String Array

```java
static String[] getNames() {

    return new String[]{"Ankita", "Riya", "Priya"};
}
```

### Returning a Double Array

```java
static double[] getPrices() {

    return new double[]{10.5, 20.5, 30.5};
}
```

### Returning a Character Array

```java
static char[] getLetters() {

    return new char[]{'A', 'B', 'C'};
}
```

The return type must match the array's data type.

## 10. Important Rules

1. The return type must include square brackets, such as `int[]` or `String[]`.
2. The returned array must be compatible with the declared return type.
3. A non-void method must return a value on every possible path through the method.
4. The returned array can be stored in another array variable.
5. A method can return an existing array or a newly created array.
6. Returning an array does not automatically create a copy of it.
7. If the method returns an existing array, the caller receives a reference to that same array.

## 11. Common Mistakes

### Mistake 1: Incorrect Return Type

Incorrect:

```java
static int getArray() {

    int[] arr = {10, 20, 30};

    return arr;
}
```

The method declares `int` as its return type but attempts to return an `int[]`.

Correct:

```java
static int[] getArray() {

    int[] arr = {10, 20, 30};

    return arr;
}
```

### Mistake 2: Forgetting the Return Statement

Incorrect:

```java
static int[] getArray() {

    int[] arr = {1, 2, 3};
}
```

The method promises to return an integer array but does not return anything.

Correct:

```java
static int[] getArray() {

    int[] arr = {1, 2, 3};

    return arr;
}
```

### Mistake 3: Assuming Returning an Array Creates a Copy

```java
static int[] getArray() {

    int[] arr = {10, 20, 30};

    return arr;
}
```

The returned value is a reference to the same array object created inside the method. It is not an automatic second copy.

## 12. Summary

- Java methods can return arrays.
- The return type must include square brackets.
- The `return` statement sends the array reference to the caller.
- A method can return an existing array or create a new one.
- We can process array elements and return the resulting array.
- Returning an existing array does not create a separate copy.
- A new array can be created when the original data must remain unchanged.

## 13. Previous and Next Topics

**Previous:** [Passing Arrays to Methods](19-Passing-Arrays-to-Methods.md)

**Next:** [Anonymous Arrays](21-Anonymous-Arrays.md)
