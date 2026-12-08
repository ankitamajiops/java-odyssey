# Recursion in Java

## 1. Introduction

Recursion is a programming technique in which a method calls itself to solve a problem.

Instead of solving the entire problem at once, recursion breaks it into smaller versions of the same problem.

Recursion is commonly used in:

- Mathematical calculations.
- Tree and graph algorithms.
- Searching and sorting.
- Backtracking problems.
- Divide-and-conquer algorithms.

## 2. How Does Recursion Work?

A recursive method calls itself with a modified argument.

For recursion to work correctly, it generally needs two important parts:

1. **Base Case:** The condition that stops further recursive calls.
2. **Recursive Case:** The part where the method calls itself with a smaller or simpler problem.

Without a proper base case, recursion may continue until the program encounters a `StackOverflowError`.

## 3. Basic Syntax

```java
returnType methodName(parameters) {

    if (baseCondition) {
        return baseValue;
    }

    // Recursive call
    return methodName(modifiedParameters);
}
```

The exact structure depends on whether the method returns a value or uses `void`.

## 4. Simple Example of Recursion

Let's print numbers from 5 to 1 using recursion.

```java
public class Main {

    static void count(int n) {

        if (n == 0) {
            return;
        }

        System.out.println(n);

        count(n - 1);
    }

    public static void main(String[] args) {
        count(5);
    }
}
```

**Output:**

```text
5
4
3
2
1
```

**Explanation:**

1. `count(5)` is called.
2. It prints `5` and calls `count(4)`.
3. It prints `4` and calls `count(3)`.
4. This continues until `count(0)` is reached.
5. The base case stops further recursive calls.

## 5. Understanding Recursive Calls

Consider:

```java
count(3);
```

The recursive calls happen in this order:

```text
count(3)
   |
   v
count(2)
   |
   v
count(1)
   |
   v
count(0)
   |
   v
Return
```

Each call gets a separate method execution with its own parameter value.

## 6. Recursion with Return Values

A recursive method can also return a value.

### Example: Factorial Using Recursion

The factorial of a positive integer is the product of all positive integers from 1 up to that number.

For example:

\[
5! = 5 \times 4 \times 3 \times 2 \times 1 = 120
\]

In Java:

```java
public class Main {

    static int factorial(int n) {

        if (n == 0 || n == 1) {
            return 1;
        }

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

**Explanation:**

The method works as follows:

```text
factorial(5)
= 5 * factorial(4)
= 5 * 4 * factorial(3)
= 5 * 4 * 3 * factorial(2)
= 5 * 4 * 3 * 2 * factorial(1)
= 5 * 4 * 3 * 2 * 1
= 120
```

## 7. Recursion with Multiple Parameters

A recursive method can accept more than one parameter.

### Example: Sum of Natural Numbers

```java
public class Main {

    static int sum(int n) {

        if (n == 0) {
            return 0;
        }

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

The calculation is:

\[
5 + 4 + 3 + 2 + 1 = 15
\]

## 8. What Happens Internally During Recursion?

Java uses a memory area called the **stack** to manage method calls.

When a method is called:

1. A new stack frame is created.
2. The method's parameters and local variables are stored in that frame.
3. If the method calls itself, another stack frame is created.
4. When a method finishes, its stack frame is removed.

Recursive calls are managed using this call stack.

## 9. Advantages of Recursion

1. Can make certain problems easier to express.
2. Useful for tree and graph traversal.
3. Helps implement divide-and-conquer algorithms.
4. Useful in backtracking problems.
5. Can reduce complicated logic into smaller repeated steps.

## 10. Disadvantages of Recursion

1. Each recursive call uses stack memory.
2. Deep recursion can cause a `StackOverflowError`.
3. It may be less efficient than an iterative solution for some problems.
4. Understanding the flow of recursive calls can be challenging for beginners.
5. Incorrect base conditions can cause uncontrolled recursive calls.

## 11. Common Mistakes

### Mistake 1: Forgetting the Base Case

Incorrect:

```java
static void display(int n) {
    System.out.println(n);
    display(n - 1);
}
```

This method has no stopping condition and can continue until a `StackOverflowError` occurs.

Correct:

```java
static void display(int n) {

    if (n == 0) {
        return;
    }

    System.out.println(n);
    display(n - 1);
}
```

### Mistake 2: Not Moving Toward the Base Case

A recursive call should generally make progress toward its stopping condition.

For example, if the base case is `n == 0`, calling `count(n - 1)` moves toward it when starting with a positive integer.

### Mistake 3: Incorrect Return Expression

For a factorial method, returning only `factorial(n - 1)` would miss multiplication by `n`.

Correct:

```java
return n * factorial(n - 1);
```

## 12. Summary

Recursion is a technique in which a method calls itself to solve a problem.

A recursive method generally contains a base case to stop recursion and a recursive case to continue solving smaller problems.

Understanding recursion is essential for learning advanced DSA concepts such as tree traversal, backtracking, and divide-and-conquer algorithms.

---

**Previous Topic:** [Pass-by-Value in Java](13-Pass-by-Value-in-Java.md)

**Next Topic:** [Base Case and Recursive Case](15-Base-Case-and-Recursive-Case.md)
