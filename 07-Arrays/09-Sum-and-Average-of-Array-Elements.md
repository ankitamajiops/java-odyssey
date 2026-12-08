# Sum and Average of Array Elements in Java

## 1. Introduction

Arrays allow us to store multiple values in a single variable.

Sometimes, we need to perform calculations using all the elements of an array.

Two common operations are:

1. **Sum:** Adding all the elements of an array.
2. **Average:** Dividing the sum of all elements by the total number of elements.

We can perform both operations using loops.

## 2. Calculating the Sum of Array Elements

The sum of an array is the total obtained by adding all its elements.

### Formula

\[
Sum = a_1 + a_2 + a_3 + \cdots + a_n
\]

### Example

Consider the following array:

```java
int[] numbers = {10, 20, 30, 40, 50};
```

The sum is:

\[
10 + 20 + 30 + 40 + 50 = 150
\]

### Java Program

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

### Explanation

Initially:

```java
int sum = 0;
```

We initialize `sum` with `0` because we will add each array element to it.

During every iteration:

```java
sum = sum + numbers[i];
```

The current array element is added to the existing value of `sum`.

The calculation happens as follows:

| Iteration | Element | Calculation | Sum |
|---|---:|---|---:|
| 1 | 10 | 0 + 10 | 10 |
| 2 | 20 | 10 + 20 | 30 |
| 3 | 30 | 30 + 30 | 60 |
| 4 | 40 | 60 + 40 | 100 |
| 5 | 50 | 100 + 50 | 150 |

Finally, the sum becomes `150`.

## 3. Calculating the Sum Using an Enhanced for Loop

We can also calculate the sum using an enhanced `for` loop.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        int sum = 0;

        for (int number : numbers) {
            sum += number;
        }

        System.out.println("Sum: " + sum);
    }
}
```

**Output:**

```text
Sum: 150
```

### Explanation

The enhanced `for` loop automatically visits every element.

```java
for (int number : numbers)
```

During each iteration, the current element is stored in `number`.

The statement:

```java
sum += number;
```

adds the current element to the sum.

This is equivalent to:

```java
sum = sum + number;
```

## 4. Calculating the Average of Array Elements

The average represents the sum of all elements divided by the total number of elements.

### Formula

\[
Average = \frac{Sum}{Number\ of\ Elements}
\]

For example, consider:

```java
int[] numbers = {10, 20, 30, 40, 50};
```

We already know:

- Sum = 150
- Number of elements = 5

Therefore:

\[
Average = \frac{150}{5} = 30
\]

### Java Program

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 20, 30, 40, 50};

        int sum = 0;

        for (int i = 0; i < numbers.length; i++) {
            sum += numbers[i];
        }

        double average = (double) sum / numbers.length;

        System.out.println("Sum: " + sum);
        System.out.println("Average: " + average);
    }
}
```

**Output:**

```text
Sum: 150
Average: 30.0
```

### Explanation

First, we calculate the sum of all elements.

Then:

```java
double average = (double) sum / numbers.length;
```

Here:

- `(double) sum` converts the sum into a `double`.
- `numbers.length` gives the total number of elements.
- The division calculates the average.

We use `double` because the average may contain decimal values.

## 5. Understanding Integer Division vs Double Division

This is an important concept when calculating averages in Java.

Consider:

```java
int sum = 7;
int count = 2;
```

### Incorrect Approach

```java
double average = sum / count;
```

**Output:**

```text
3.0
```

Why?

Both `sum` and `count` are integers.

Java performs integer division first:

\[
7 / 2 = 3
\]

The decimal part is discarded before the result is stored in `double`.

### Correct Approach

```java
double average = (double) sum / count;
```

**Output:**

```text
3.5
```

Here, converting `sum` to `double` makes the division produce a decimal result.

**Important:** When calculating an average, use floating-point division if decimal precision is required.

## 6. Taking Array Input from the User and Calculating Sum and Average

We can combine the `Scanner` class, arrays, and loops to calculate the sum and average of user-entered values.

### Java Program

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter array size: ");
        int size = sc.nextInt();

        if (size <= 0) {
            System.out.println("Please enter a positive array size.");
        } else {

            int[] numbers = new int[size];

            int sum = 0;

            System.out.println("Enter " + size + " elements:");

            // Taking array input
            for (int i = 0; i < numbers.length; i++) {
                numbers[i] = sc.nextInt();
            }

            // Calculating sum
            for (int i = 0; i < numbers.length; i++) {
                sum += numbers[i];
            }

            // Calculating average
            double average = (double) sum / numbers.length;

            System.out.println("Sum: " + sum);
            System.out.println("Average: " + average);
        }

        sc.close();
    }
}
```

**Sample Input:**

```text
Enter array size: 5
Enter 5 elements:
10 20 30 40 50
```

**Output:**

```text
Sum: 150
Average: 30.0
```

### Explanation

The program performs the following operations:

1. Takes the array size from the user.
2. Creates an integer array.
3. Takes input for all array elements.
4. Calculates the sum using a `for` loop.
5. Calculates the average using the sum and array length.
6. Displays the results.

The condition `size <= 0` prevents division by zero and avoids calculating an average for an empty array.

## 7. Calculating Sum and Average of a Double Array

If an array contains decimal values, we can use a `double` array.

### Example

```java
public class Main {
    public static void main(String[] args) {

        double[] prices = {10.5, 20.5, 30.5, 40.5};

        double sum = 0;

        for (double price : prices) {
            sum += price;
        }

        double average = sum / prices.length;

        System.out.println("Total: " + sum);
        System.out.println("Average: " + average);
    }
}
```

**Output:**

```text
Total: 102.0
Average: 25.5
```

Here, both the sum and average are stored as `double` values.

## 8. Common Mistakes

### Mistake 1: Forgetting to Initialize the Sum

Incorrect:

```java
int sum;

for (int number : numbers) {
    sum += number;
}
```

A local variable must be initialized before it can be used.

Correct:

```java
int sum = 0;
```

### Mistake 2: Using Integer Division

Incorrect:

```java
double average = sum / numbers.length;
```

If both operands are integers, Java performs integer division.

Correct:

```java
double average = (double) sum / numbers.length;
```

### Mistake 3: Dividing by Zero

Incorrect:

```java
int[] numbers = new int[0];

double average = (double) sum / numbers.length;
```

An empty array has length `0`, so calculating its average using this formula is invalid.

Correct approach:

```java
if (numbers.length > 0) {
    double average = (double) sum / numbers.length;
    System.out.println(average);
} else {
    System.out.println("Average cannot be calculated.");
}
```

### Mistake 4: Using the Wrong Variable in the Loop

Incorrect:

```java
sum += numbers[1];
```

This repeatedly adds only the element at index `1`.

Correct:

```java
sum += numbers[i];
```

This adds the element at the current index.

## 9. Time and Space Complexity

Suppose an array contains `n` elements.

| Operation | Time Complexity |
|---|---|
| Calculating sum | O(n) |
| Calculating average after sum | O(1) |
| Calculating sum and average together | O(n) |

**Space Complexity:** O(1) auxiliary space, because we only use a few additional variables regardless of the array size.

## 10. Important Points to Remember

1. Sum means adding all array elements.
2. Average means dividing the sum by the total number of elements.
3. Initialize the sum variable with `0`.
4. Use a loop to visit every element.
5. Use `double` when decimal precision is required.
6. Convert an integer operand to `double` before division to avoid integer division.
7. Check that the array is not empty before calculating its average.
8. Both sum and average can be calculated in a single traversal.

## 11. Summary

Calculating the sum and average of array elements is a common programming problem.

The basic approach is:

1. Initialize a sum variable.
2. Traverse the array.
3. Add every element to the sum.
4. Divide the sum by the array length to calculate the average.
5. Display the results.

These operations help build a strong foundation for solving more advanced array problems.

---

## Navigation

- Previous: [08 - Printing Arrays](08-Printing-Arrays.md)
- Next: [10 - Finding Maximum and Minimum Elements](10-Finding-Maximum-and-Minimum-Elements.md)

[Back to Arrays README](README.md)
