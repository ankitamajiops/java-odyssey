# Methods Best Practices in Java

**Topic 18 of 18 – Methods**

## 1. Introduction

Methods are an important part of Java programming. They help divide a large program into smaller, manageable parts.

Writing methods is not only about making a program work. We should also make our code readable, reusable, organized, and easy to maintain.

Following best practices helps us write better Java programs.

## 2. Use Meaningful Method Names

Always choose method names that clearly describe what the method does.

Java follows the `camelCase` naming convention for method names.

### Good Example

```java
static void calculateTotal() {
    // Calculation logic
}

static void displayStudentDetails() {
    // Display logic
}

static int findMaximum() {
    return 100;
}
```

### Bad Example

```java
static void abc() {
    // Code
}

static void x() {
    // Code
}
```

**Why?**

Meaningful names make methods easier to understand without reading every line of code.

## 3. Follow the Single Responsibility Principle

A method should ideally perform one specific task.

Avoid writing one method that handles multiple unrelated operations.

### Bad Example

```java
static void processStudent() {

    // Take student input

    // Calculate marks

    // Calculate percentage

    // Display result

    // Save student details
}
```

This method performs several different tasks.

### Better Example

```java
static void takeInput() {
    System.out.println("Taking student input");
}

static double calculatePercentage(int marks, int total) {
    return (marks * 100.0) / total;
}

static void displayResult(double percentage) {
    System.out.println("Percentage: " + percentage);
}
```

Each method has a separate responsibility.

## 4. Avoid Repeating the Same Code

If the same logic is required multiple times, create a method instead of writing the same code repeatedly.

This follows the DRY principle.

**DRY = Don't Repeat Yourself**

### Without a Method

```java
public class Main {

    public static void main(String[] args) {

        System.out.println(5 * 5);
        System.out.println(10 * 10);
        System.out.println(15 * 15);
    }
}
```

### With a Method

```java
public class Main {

    static int square(int n) {
        return n * n;
    }

    public static void main(String[] args) {

        System.out.println(square(5));
        System.out.println(square(10));
        System.out.println(square(15));
    }
}
```

**Output:**

```text
25
100
225
```

The method can be reused with different arguments.

## 5. Use Parameters Instead of Hardcoding Values

Avoid writing methods that work only with fixed values when those values should be changeable.

### Bad Example

```java
static int add() {
    int a = 10;
    int b = 20;

    return a + b;
}
```

This method always adds `10` and `20`.

### Better Example

```java
static int add(int a, int b) {
    return a + b;
}
```

Now we can use different values:

```java
System.out.println(add(10, 20));
System.out.println(add(50, 30));
```

**Output:**

```text
30
80
```

## 6. Choose Appropriate Return Types

Choose a return type according to the result produced by the method.

- Use `int` when returning an integer.
- Use `double` when returning a decimal value.
- Use `String` when returning text.
- Use `boolean` when returning `true` or `false`.
- Use `void` when the method does not return a value.

### Example

```java
static int getAge() {
    return 18;
}

static double getPercentage() {
    return 95.5;
}

static String getName() {
    return "Ankita";
}

static boolean isPassed() {
    return true;
}

static void displayMessage() {
    System.out.println("Welcome to Java");
}
```

Using suitable return types makes methods easier to use and understand.

## 7. Avoid Unnecessarily Long Methods

A method should not become too large or difficult to understand.

If a method contains many unrelated operations, divide it into smaller methods.

### Example

```java
public class Main {

    static int calculateTotal(int a, int b, int c) {
        return a + b + c;
    }

    static double calculateAverage(int total, int count) {
        return (double) total / count;
    }

    static void displayAverage(double average) {
        System.out.println("Average = " + average);
    }

    public static void main(String[] args) {

        int total = calculateTotal(80, 90, 85);

        double average = calculateAverage(total, 3);

        displayAverage(average);
    }
}
```

**Output:**

```text
Average = 85.0
```

Each method performs a specific task, making the program easier to maintain.

## 8. Use Static and Instance Methods Correctly

Choose between static and instance methods according to what the method represents.

### Static Method

A static method belongs to the class and can be called using the class name.

```java
class Calculator {

    static int add(int a, int b) {
        return a + b;
    }
}

public class Main {

    public static void main(String[] args) {

        int result = Calculator.add(10, 20);

        System.out.println(result);
    }
}
```

### Instance Method

An instance method belongs to an object and is called using an object reference.

```java
class Student {

    void display() {
        System.out.println("Student Details");
    }
}

public class Main {

    public static void main(String[] args) {

        Student s = new Student();

        s.display();
    }
}
```

Use instance methods when the operation depends on an object's individual data.

## 9. Validate Method Inputs

Always consider whether the arguments passed to a method are valid.

For example, dividing by zero is not allowed when using integer division.

### Example

```java
public class Main {

    static int divide(int a, int b) {

        if (b == 0) {
            throw new IllegalArgumentException(
                "Divisor cannot be zero"
            );
        }

        return a / b;
    }

    public static void main(String[] args) {

        System.out.println(divide(20, 5));
    }
}
```

**Output:**

```text
4
```

Input validation helps prevent unexpected behavior.

## 10. Avoid Unnecessary Parameters

Pass only the information that a method actually needs.

### Bad Example

```java
static int square(int number, int age, String name) {
    return number * number;
}
```

The method does not use `age` or `name`.

### Better Example

```java
static int square(int number) {
    return number * number;
}
```

A method should have only the necessary parameters.

## 11. Use Comments When Necessary

Comments can explain complex logic or clarify why a particular approach is used.

However, avoid writing comments that simply repeat what the code already says.

### Example

```java
// Calculates the percentage from obtained and total marks.
static double calculatePercentage(int obtained, int total) {

    if (total <= 0) {
        throw new IllegalArgumentException(
            "Total marks must be positive"
        );
    }

    return (obtained * 100.0) / total;
}
```

The comment explains the purpose of the method.

## 12. Write Reusable Methods

A reusable method can be called from different parts of a program without rewriting its logic.

### Example: Finding the Maximum of Two Numbers

```java
public class Main {

    static int findMaximum(int a, int b) {

        if (a > b) {
            return a;
        }

        return b;
    }

    public static void main(String[] args) {

        System.out.println(findMaximum(10, 20));
        System.out.println(findMaximum(50, 30));
        System.out.println(findMaximum(100, 200));
    }
}
```

**Output:**

```text
20
50
200
```

The same method works for different inputs.

## 13. Common Mistakes to Avoid

| Mistake | Better Practice |
|---|---|
| Using unclear method names | Use meaningful camelCase names. |
| Repeating the same code | Create reusable methods. |
| Writing one extremely long method | Divide it into smaller methods. |
| Using incorrect return types | Choose a suitable return type. |
| Passing unnecessary parameters | Pass only required values. |
| Ignoring invalid inputs | Validate method arguments. |
| Using static everywhere | Choose static or instance methods appropriately. |
| Writing excessive comments | Comment only when clarification is useful. |

## 14. Complete Example: Student Marks Calculator

Let's combine several best practices in one program.

```java
public class Main {

    static int calculateTotal(int m1, int m2, int m3) {
        return m1 + m2 + m3;
    }

    static double calculatePercentage(int total) {
        return total / 3.0;
    }

    static void displayResult(
        String name,
        int total,
        double percentage
    ) {

        System.out.println("Student Name: " + name);
        System.out.println("Total Marks: " + total);
        System.out.println("Percentage: " + percentage);
    }

    public static void main(String[] args) {

        String name = "Ankita";

        int total = calculateTotal(90, 85, 95);

        double percentage = calculatePercentage(total);

        displayResult(name, total, percentage);
    }
}
```

**Output:**

```text
Student Name: Ankita
Total Marks: 270
Percentage: 90.0
```

### Best Practices Used

1. Meaningful method names.
2. Separate methods for separate tasks.
3. Reusable methods.
4. Appropriate return types.
5. Parameters instead of hardcoded values.
6. Organized and readable code.

## 15. Important Points to Remember

1. Use meaningful method names.
2. Follow the single responsibility principle.
3. Avoid repeating code.
4. Use parameters to make methods flexible.
5. Choose appropriate return types.
6. Keep methods reasonably small and focused.
7. Validate method inputs when necessary.
8. Use static and instance methods appropriately.
9. Write reusable and readable code.
10. Follow Java naming conventions.

## 16. Summary

Methods make Java programs modular, reusable, and easier to maintain.

Following good programming practices helps us write clean and efficient code. Instead of focusing only on getting the correct output, we should also focus on making our programs understandable and maintainable.

With this topic, we have completed all 18 topics in the Methods section.

## 17. Previous Topic

**Previous Topic:** [17. Command-Line Arguments](17-Command-Line-Arguments.md)

**Methods Section:** [Return to Methods README](README.md)
