# Finding Maximum and Minimum Elements in Java

## 1. Introduction

When working with arrays, we often need to find the largest and smallest elements.

- **Maximum element:** The largest value present in an array.
- **Minimum element:** The smallest value present in an array.

For example:

```java
int[] numbers = {10, 45, 5, 80, 25};
```

Here:

- Maximum element = `80`
- Minimum element = `5`

We can find these values by traversing the array and comparing its elements.

## 2. Finding the Maximum Element

To find the maximum element, we compare every element with the current maximum value.

### Algorithm

1. Assume the first element is the maximum.
2. Traverse the remaining elements.
3. Compare each element with the current maximum.
4. If the current element is greater, update the maximum.
5. Continue until all elements have been checked.

### Java Program

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 45, 5, 80, 25};

        int max = numbers[0];

        for (int i = 1; i < numbers.length; i++) {

            if (numbers[i] > max) {
                max = numbers[i];
            }
        }

        System.out.println("Maximum element: " + max);
    }
}
```

**Output:**

```text
Maximum element: 80
```

### Explanation

First, we initialize:

```java
int max = numbers[0];
```

The first element, `10`, is initially considered the maximum.

Then we compare every remaining element with `max`.

```java
if (numbers[i] > max) {
    max = numbers[i];
}
```

If an element is greater than the current maximum, we update `max`.

Finally, the maximum value becomes `80`.

## 3. Dry Run: Finding the Maximum Element

Consider:

```java
int[] numbers = {10, 45, 5, 80, 25};
```

Initially:

```java
max = 10;
```

The comparisons happen as follows:

| Current Element | Comparison | Updated Maximum |
|---|---|---:|
| 45 | 45 > 10 | 45 |
| 5 | 5 > 45 | 45 |
| 80 | 80 > 45 | 80 |
| 25 | 25 > 80 | 80 |

At the end:

```text
Maximum element = 80
```

## 4. Finding the Minimum Element

The same approach can be used to find the smallest element.

### Algorithm

1. Assume the first element is the minimum.
2. Traverse the remaining elements.
3. Compare each element with the current minimum.
4. If the current element is smaller, update the minimum.
5. Continue until all elements have been checked.

### Java Program

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 45, 5, 80, 25};

        int min = numbers[0];

        for (int i = 1; i < numbers.length; i++) {

            if (numbers[i] < min) {
                min = numbers[i];
            }
        }

        System.out.println("Minimum element: " + min);
    }
}
```

**Output:**

```text
Minimum element: 5
```

### Explanation

Initially:

```java
int min = numbers[0];
```

The first element, `10`, is considered the minimum.

Then:

```java
if (numbers[i] < min) {
    min = numbers[i];
}
```

If an element is smaller than the current minimum, we update `min`.

Finally, the minimum value becomes `5`.

## 5. Dry Run: Finding the Minimum Element

Consider:

```java
int[] numbers = {10, 45, 5, 80, 25};
```

Initially:

```java
min = 10;
```

The comparisons happen as follows:

| Current Element | Comparison | Updated Minimum |
|---|---|---:|
| 45 | 45 < 10 | 10 |
| 5 | 5 < 10 | 5 |
| 80 | 80 < 5 | 5 |
| 25 | 25 < 5 | 5 |

At the end:

```text
Minimum element = 5
```

## 6. Finding Both Maximum and Minimum in a Single Traversal

Instead of writing two separate loops, we can find both values using a single loop.

### Java Program

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 45, 5, 80, 25};

        int max = numbers[0];
        int min = numbers[0];

        for (int i = 1; i < numbers.length; i++) {

            if (numbers[i] > max) {
                max = numbers[i];
            }

            if (numbers[i] < min) {
                min = numbers[i];
            }
        }

        System.out.println("Maximum element: " + max);
        System.out.println("Minimum element: " + min);
    }
}
```

**Output:**

```text
Maximum element: 80
Minimum element: 5
```

### Explanation

We initialize both variables using the first element:

```java
int max = numbers[0];
int min = numbers[0];
```

During every iteration:

- The first `if` condition checks whether the current element is greater than `max`.
- The second `if` condition checks whether the current element is smaller than `min`.

Both values are updated whenever necessary.

This approach visits the array only once.

## 7. Finding Maximum and Minimum Using Enhanced for Loop

We can also use an enhanced `for` loop to find the maximum and minimum values.

### Java Program

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 45, 5, 80, 25};

        int max = numbers[0];
        int min = numbers[0];

        for (int number : numbers) {

            if (number > max) {
                max = number;
            }

            if (number < min) {
                min = number;
            }
        }

        System.out.println("Maximum: " + max);
        System.out.println("Minimum: " + min);
    }
}
```

**Output:**

```text
Maximum: 80
Minimum: 5
```

The enhanced `for` loop automatically visits every element without requiring an index variable.

## 8. Taking Array Input from the User

We can combine the `Scanner` class with array traversal to find the maximum and minimum values entered by the user.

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

            System.out.println("Enter array elements:");

            for (int i = 0; i < numbers.length; i++) {
                numbers[i] = sc.nextInt();
            }

            int max = numbers[0];
            int min = numbers[0];

            for (int i = 1; i < numbers.length; i++) {

                if (numbers[i] > max) {
                    max = numbers[i];
                }

                if (numbers[i] < min) {
                    min = numbers[i];
                }
            }

            System.out.println("Maximum element: " + max);
            System.out.println("Minimum element: " + min);
        }

        sc.close();
    }
}
```

**Sample Input:**

```text
Enter array size: 5
Enter array elements:
12 45 8 90 23
```

**Output:**

```text
Maximum element: 90
Minimum element: 8
```

### Explanation

The program:

1. Takes the array size from the user.
2. Creates an integer array.
3. Reads all array elements.
4. Initializes `max` and `min` with the first element.
5. Traverses the array to compare values.
6. Displays the maximum and minimum elements.

The size check ensures that we do not access the first element of an empty array.

## 9. Using Math.max() and Math.min()

Java also provides built-in methods for comparing two values.

- `Math.max(a, b)` returns the greater value.
- `Math.min(a, b)` returns the smaller value.

We can use these methods while traversing an array.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[] numbers = {10, 45, 5, 80, 25};

        int max = numbers[0];
        int min = numbers[0];

        for (int i = 1; i < numbers.length; i++) {

            max = Math.max(max, numbers[i]);
            min = Math.min(min, numbers[i]);
        }

        System.out.println("Maximum: " + max);
        System.out.println("Minimum: " + min);
    }
}
```

**Output:**

```text
Maximum: 80
Minimum: 5
```

### Explanation

```java
max = Math.max(max, numbers[i]);
```

This compares the current maximum with the current array element and returns the greater value.

Similarly:

```java
min = Math.min(min, numbers[i]);
```

returns the smaller value.

## 10. Common Mistakes

### Mistake 1: Initializing Maximum and Minimum with Zero

Incorrect:

```java
int max = 0;
int min = 0;
```

This can produce incorrect results when all array elements are negative or all are positive.

Correct:

```java
int max = numbers[0];
int min = numbers[0];
```

This works for both positive and negative values, provided the array is not empty.

### Mistake 2: Starting the Loop from Index 0

If we have already initialized `max` and `min` using `numbers[0]`, we can start the comparison loop from index `1`.

```java
for (int i = 1; i < numbers.length; i++)
```

Starting from `0` is also valid, but it compares the first element with itself unnecessarily.

### Mistake 3: Using the Wrong Comparison Operator

For maximum:

```java
if (numbers[i] > max)
```

For minimum:

```java
if (numbers[i] < min)
```

Using the wrong comparison operator may produce incorrect results.

### Mistake 4: Accessing the First Element of an Empty Array

Incorrect:

```java
int[] numbers = new int[0];

int max = numbers[0];
```

An empty array has no element at index `0`, so this causes `ArrayIndexOutOfBoundsException`.

Always check that the array contains at least one element before accessing `numbers[0]`.

## 11. Time and Space Complexity

Suppose an array contains `n` elements.

| Operation | Time Complexity |
|---|---|
| Finding maximum | O(n) |
| Finding minimum | O(n) |
| Finding both in one traversal | O(n) |

**Auxiliary Space Complexity:** O(1), because we only use a fixed number of additional variables.

## 12. Important Points to Remember

1. Maximum means the largest element in an array.
2. Minimum means the smallest element in an array.
3. Initialize `max` and `min` using the first element.
4. Use `>` to compare values for maximum.
5. Use `<` to compare values for minimum.
6. Both values can be found in a single traversal.
7. `Math.max()` and `Math.min()` are useful built-in methods.
8. Always check that the array is not empty before accessing its first element.
9. Finding maximum and minimum takes O(n) time.

## 13. Summary

Finding the maximum and minimum elements is a fundamental array problem.

The basic approach is to initialize both values with the first array element and compare every remaining element against them.

We can find both values in a single traversal using a `for` loop or an enhanced `for` loop.

This technique is useful in many programming problems involving arrays.

---

## Navigation

- Previous: [09 - Sum and Average of Array Elements](09-Sum-and-Average-of-Array-Elements.md)
- Next: [11 - Searching in Arrays](11-Searching-in-Arrays.md)

[Back to Arrays README](README.md)
