# Base Case and Recursive Case in Java

**Topic 15 of 18 – Methods**

## 1. Introduction

Recursion is a programming technique in which a method calls itself to solve a problem.

Every recursive method should have two important parts:

1. **Base Case:** The condition that stops the recursion.
2. **Recursive Case:** The part where the method calls itself with a smaller or simpler problem.

Both are necessary for recursion to work correctly.

Without a proper base case, recursive calls may continue indefinitely until Java throws a `StackOverflowError`.

## 2. What Is a Base Case?

A **base case** is the condition that stops a recursive method from calling itself.

When the base case is reached, the method stops making new recursive calls and starts returning control to the previous calls.

### Example

```java
public class Main {

    static void countDown(int n) {

        if (n == 0) {
            System.out.println("Finished!");
            return;
        }

        System.out.println(n);
        countDown(n - 1);
    }

    public static void main(String[] args) {
        countDown(3);
    }
}
```

**Output:**

```text
3
2
1
Finished!
```

Here:

```java
if (n == 0)
```

is the base case.

When `n` becomes `0`, the method stops calling itself.

## 3. What Is a Recursive Case?

A **recursive case** is the part of a method where it calls itself to solve a smaller or simpler version of the original problem.

For example:

```java
countDown(n - 1);
```

This is the recursive case because the method calls itself with a smaller value of `n`.

A recursive case should make progress toward the base case.

## 4. Understanding Both Cases Together

Consider this method:

```java
static void printNumbers(int n) {

    // Base Case
    if (n == 0) {
        return;
    }

    // Recursive Case
    System.out.println(n);
    printNumbers(n - 1);
}
```

If we call:

```java
printNumbers(4);
```

The method works as follows:

| Method Call | Condition | Action |
|---|---|---|
| `printNumbers(4)` | `4 == 0` is false | Prints 4 |
| `printNumbers(3)` | `3 == 0` is false | Prints 3 |
| `printNumbers(2)` | `2 == 0` is false | Prints 2 |
| `printNumbers(1)` | `1 == 0` is false | Prints 1 |
| `printNumbers(0)` | `0 == 0` is true | Stops |

**Output:**

```text
4
3
2
1
```

Notice that the recursive calls stop when the base case becomes true.

## 5. Example: Factorial Using Recursion

The factorial of a non-negative integer is the product of all positive integers up to that number.

For example:

\[
5! = 5 \times 4 \times 3 \times 2 \times 1 = 120
\]

The mathematical base case is:

\[
0! = 1
\]

### Java Program

```java
public class Main {

    static int factorial(int n) {

        // Base Case
        if (n == 0) {
            return 1;
        }

        // Recursive Case
        return n * factorial(n - 1);
    }

    public static void main(String[] args) {

        int result = factorial(5);

        System.out.println("Factorial = " + result);
    }
}
```

**Output:**

```text
Factorial = 120
```

### Understanding the Code

**Base Case:**

```java
if (n == 0) {
    return 1;
}
```

When `n` becomes `0`, the method returns `1` and stops making recursive calls.

**Recursive Case:**

```java
return n * factorial(n - 1);
```

The method calls itself with `n - 1` and multiplies the returned result by the current value of `n`.

### Recursive Call Trace

When `factorial(5)` is called:

```text
factorial(5)
    5 * factorial(4)
        4 * factorial(3)
            3 * factorial(2)
                2 * factorial(1)
                    1 * factorial(0)
```

The base case is reached at `factorial(0)`.

Now the results return in reverse order:

```text
factorial(0) = 1
factorial(1) = 1 * 1 = 1
factorial(2) = 2 * 1 = 2
factorial(3) = 3 * 2 = 6
factorial(4) = 4 * 6 = 24
factorial(5) = 5 * 24 = 120
```

This process is called **unwinding of recursion**.

## 6. Example: Sum of Natural Numbers Using Recursion

We can calculate the sum of the first `n` natural numbers using recursion.

For example:

\[
Sum(5) = 5 + 4 + 3 + 2 + 1 = 15
\]

### Java Program

```java
public class Main {

    static int sum(int n) {

        // Base Case
        if (n == 0) {
            return 0;
        }

        // Recursive Case
        return n + sum(n - 1);
    }

    public static void main(String[] args) {

        int result = sum(5);

        System.out.println("Sum = " + result);
    }
}
```

**Output:**

```text
Sum = 15
```

### Explanation

- Base case: When `n == 0`, return `0`.
- Recursive case: Add the current value of `n` to the sum of the smaller numbers.

The calculation is:

```text
sum(5) = 5 + sum(4)
       = 5 + 4 + sum(3)
       = 5 + 4 + 3 + sum(2)
       = 5 + 4 + 3 + 2 + sum(1)
       = 5 + 4 + 3 + 2 + 1 + sum(0)
       = 5 + 4 + 3 + 2 + 1 + 0
       = 15
```

## 7. What Happens Without a Base Case?

Consider this example:

```java
public class Main {

    static void display(int n) {

        System.out.println(n);

        display(n + 1);
    }

    public static void main(String[] args) {
        display(1);
    }
}
```

This method keeps calling itself because it does not contain a stopping condition.

As a result, recursive calls keep using more stack space until Java may throw a `StackOverflowError`.

**Important:** Every recursive method must have a reachable base case.

## 8. Important Rules for Recursion

1. Every recursive method should have a base case.
2. The base case must be reachable.
3. The recursive case should move toward the base case.
4. Each recursive call gets its own method execution context.
5. Once the base case is reached, previous calls start returning.
6. Very deep recursion can cause a `StackOverflowError`.
7. Always consider edge cases such as zero and negative inputs.

### Handling Negative Inputs

For example, the factorial method is defined here only for non-negative integers. We can validate its input:

```java
static int factorial(int n) {

    if (n < 0) {
        throw new IllegalArgumentException(
            "Factorial is not defined for negative numbers."
        );
    }

    if (n == 0) {
        return 1;
    }

    return n * factorial(n - 1);
}
```

This prevents negative input from entering the recursive calculation.

## 9. Difference Between Base Case and Recursive Case

| Base Case | Recursive Case |
|---|---|
| Stops recursion. | Continues recursion. |
| Does not make another recursive call. | Calls the same method again. |
| Provides the simplest result. | Breaks the problem into smaller parts. |
| Prevents endless recursive calls when reachable. | Must make progress toward the base case. |

## 10. Summary

- Recursion means a method calling itself.
- A base case is the stopping condition.
- A recursive case is where the method calls itself.
- Recursive calls should gradually approach the base case.
- After reaching the base case, the previous calls return their results.
- Missing or unreachable base cases can cause a `StackOverflowError`.

Understanding base cases and recursive cases is essential before learning more complex recursive problems.

## 11. Previous and Next Topics

**Previous Topic:** [14. Recursion](14-Recursion.md)

**Next Topic:** [16. Recursion vs Iteration](16-Recursion-vs-Iteration.md)
