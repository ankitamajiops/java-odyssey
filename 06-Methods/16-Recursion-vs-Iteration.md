# Recursion vs Iteration in Java

**Topic 16 of 18 – Methods**

## 1. Introduction

In Java, we can repeat a set of instructions using two common approaches:

1. **Recursion:** A method calls itself repeatedly until a stopping condition is reached.
2. **Iteration:** A block of code repeats using loops such as `for`, `while`, or `do-while`.

Both techniques help solve repetitive problems, but they work differently.

## 2. What Is Recursion?

Recursion is a programming technique in which a method calls itself to solve a smaller version of the same problem.

A recursive method generally contains:

- Base Case: Stops the recursive calls.
- Recursive Case: Calls the same method with a smaller or simpler problem.

### Example: Sum of Natural Numbers Using Recursion

```java
public class Main {

    static int sum(int n) {

        if (n == 0) {
            return 0;
        }

        return n + sum(n - 1);
    }

    public static void main(String[] args) {

        System.out.println(sum(5));
    }
}
```

**Output:**

```text
15
```

Here, `sum()` keeps calling itself with a smaller value until `n` becomes `0`.

## 3. What Is Iteration?

Iteration is a programming technique in which a block of code is repeated using loops.

Java provides three commonly used loops:

- `for` loop
- `while` loop
- `do-while` loop

### Example: Sum of Natural Numbers Using a Loop

```java
public class Main {

    public static void main(String[] args) {

        int n = 5;
        int sum = 0;

        for (int i = 1; i <= n; i++) {
            sum = sum + i;
        }

        System.out.println(sum);
    }
}
```

**Output:**

```text
15
```

Here, the `for` loop repeats the addition until `i` becomes greater than `n`.

## 4. Recursion vs Iteration: Same Problem, Different Approaches

Let's understand both techniques by calculating the factorial of a number.

### A. Factorial Using Recursion

```java
public class Main {

    static int factorial(int n) {

        if (n == 0) {
            return 1;
        }

        return n * factorial(n - 1);
    }

    public static void main(String[] args) {

        System.out.println(factorial(5));
    }
}
```

**Output:**

```text
120
```

### B. Factorial Using Iteration

```java
public class Main {

    public static void main(String[] args) {

        int n = 5;
        int factorial = 1;

        for (int i = 1; i <= n; i++) {
            factorial = factorial * i;
        }

        System.out.println(factorial);
    }
}
```

**Output:**

```text
120
```

Both programs produce the same result, but their approaches are different.

## 5. How Do They Work Internally?

### Recursion

When a method calls itself, Java creates a new method execution frame on the call stack.

For example:

```java
factorial(5);
```

The calls are made in this order:

```text
factorial(5)
factorial(4)
factorial(3)
factorial(2)
factorial(1)
factorial(0)
```

After reaching the base case, the calls return in reverse order.

This is known as the unwinding of recursion.

### Iteration

In iteration, the loop repeatedly executes its statements while its condition remains true.

For example:

```java
for (int i = 1; i <= 5; i++) {
    System.out.println(i);
}
```

The loop updates `i` after every iteration and stops when the condition becomes false.

## 6. Differences Between Recursion and Iteration

| Recursion | Iteration |
|---|---|
| A method calls itself. | A loop repeats statements. |
| Requires a base case. | Requires a loop termination condition. |
| Uses the call stack for method calls. | Does not create a new method call for every loop iteration. |
| Can use more memory due to recursive call frames. | Usually uses less additional memory for simple loops. |
| Deep recursion may cause `StackOverflowError`. | Does not cause stack overflow simply because a loop has many iterations. |
| Sometimes makes complex problems easier to express. | Often provides a straightforward way to repeat operations. |

## 7. Advantages of Recursion

1. Can make certain problems easier to understand and express.
2. Useful for problems that naturally contain smaller versions of themselves.
3. Commonly used in tree traversal and divide-and-conquer algorithms.
4. Can produce shorter and cleaner code for some problems.

## 8. Disadvantages of Recursion

1. Each recursive call uses additional call-stack space.
2. Deep recursion can cause `StackOverflowError`.
3. It may be slower than an equivalent loop due to method-call overhead.
4. Incorrect base cases can cause endless recursive calls.

## 9. Advantages of Iteration

1. Generally uses less additional memory for simple repetitive tasks.
2. Avoids recursive call-stack growth.
3. Often easier to trace for straightforward repetition.
4. Suitable for processing arrays, counting, and repeated calculations.

## 10. Disadvantages of Iteration

1. Some problems may require more complicated loop logic.
2. Nested loops can make code difficult to understand.
3. Managing loop conditions and updates incorrectly can create infinite loops.

## 11. When Should We Use Recursion or Iteration?

| Situation | Suitable Approach |
|---|---|
| Printing numbers from 1 to 100 | Iteration |
| Calculating a simple sum | Iteration |
| Traversing a tree | Recursion is often convenient |
| Binary search | Both approaches are possible |
| Factorial calculation | Both approaches are possible |
| Processing an array | Iteration is often convenient |
| Divide-and-conquer algorithms | Recursion is often convenient |

The choice depends on the problem, readability, memory requirements, and expected input size.

## 12. Can Recursion Be Replaced With Iteration?

Yes. Many recursive problems can also be solved using loops.

For example, factorial can be calculated using either recursion or iteration.

However, some recursive algorithms are easier to express recursively. Converting them into iterative solutions may require an explicit stack or additional logic.

## 13. Important Points to Remember

- Recursion means a method calling itself.
- Iteration means repeating statements using loops.
- Both can solve many of the same problems.
- Recursion uses the call stack to manage method calls.
- Iteration generally avoids repeated recursive method-call frames.
- Recursion requires a reachable base case.
- Iteration requires a correct termination condition.
- Choose the approach that makes the solution clear and efficient.

## 14. Summary

Recursion and iteration are two important techniques for solving repetitive problems in Java.

Recursion solves a problem by calling the same method with a smaller problem, while iteration repeats instructions using loops.

Neither approach is always better. The best choice depends on the nature of the problem and the resources required.

## 15. Previous and Next Topics

**Previous Topic:** [15. Base Case and Recursive Case](15-Base-Case-and-Recursive-Case.md)

**Next Topic:** [17. Command-Line Arguments](17-Command-Line-Arguments.md)
