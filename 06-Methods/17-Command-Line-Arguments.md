# Command-Line Arguments in Java

**Topic 17 of 18 – Methods**

## 1. Introduction

Command-line arguments are values passed to a Java program when it is executed from a terminal or command prompt.

These arguments allow us to provide input to a program without using the `Scanner` class.

In Java, command-line arguments are received through the `String[] args` parameter of the `main()` method.

```java
public static void main(String[] args)
```

Here:

- `String[]` represents an array of strings.
- `args` is the variable name that stores the command-line arguments.
- Each argument is stored as a separate element of the array.

## 2. Basic Example

Let's create a simple Java program that displays a command-line argument.

### Java Program

```java
public class Main {

    public static void main(String[] args) {

        System.out.println(args[0]);
    }
}
```

### Compile the Program

Open the terminal in the folder containing `Main.java` and execute:

```bash
javac Main.java
```

### Run the Program with an Argument

```bash
java Main Ankita
```

**Output:**

```text
Ankita
```

Here, `Ankita` is passed as a command-line argument and stored in `args[0]`.

## 3. Understanding the args Array

Suppose we execute:

```bash
java Main Ankita 20 CSE
```

The arguments are stored in the array as follows:

| Array Element | Value |
|---|---|
| `args[0]` | `"Ankita"` |
| `args[1]` | `"20"` |
| `args[2]` | `"CSE"` |

The index of the first element is always `0`.

We can display all arguments using a loop.

### Java Program

```java
public class Main {

    public static void main(String[] args) {

        for (int i = 0; i < args.length; i++) {

            System.out.println(args[i]);
        }
    }
}
```

**Command:**

```bash
java Main Ankita 20 CSE
```

**Output:**

```text
Ankita
20
CSE
```

## 4. Using args.length

The `length` property tells us how many command-line arguments were passed.

### Example

```java
public class Main {

    public static void main(String[] args) {

        System.out.println("Number of arguments: " + args.length);
    }
}
```

**Command:**

```bash
java Main Java Programming CSE
```

**Output:**

```text
Number of arguments: 3
```

If no arguments are passed, `args.length` is `0`.

## 5. Command-Line Arguments Are Strings

An important point is that all command-line arguments are received as strings, even when we pass numbers.

For example:

```bash
java Main 10 20
```

Both `10` and `20` are stored as strings.

If we want to perform mathematical calculations, we must convert them into numeric data types.

Java provides methods such as:

- `Integer.parseInt()` – converts a string into an `int`.
- `Double.parseDouble()` – converts a string into a `double`.
- `Float.parseFloat()` – converts a string into a `float`.
- `Long.parseLong()` – converts a string into a `long`.

## 6. Converting Command-Line Arguments into Integers

### Example: Addition of Two Numbers

```java
public class Main {

    public static void main(String[] args) {

        int a = Integer.parseInt(args[0]);
        int b = Integer.parseInt(args[1]);

        int sum = a + b;

        System.out.println("Sum = " + sum);
    }
}
```

**Command:**

```bash
java Main 10 20
```

**Output:**

```text
Sum = 30
```

### Explanation

1. `args[0]` contains `"10"`.
2. `args[1]` contains `"20"`.
3. `Integer.parseInt()` converts both strings into integers.
4. The program adds the two numbers and displays the result.

## 7. Example: Multiplication of Two Numbers

```java
public class Main {

    public static void main(String[] args) {

        if (args.length < 2) {
            System.out.println("Please provide two numbers.");
            return;
        }

        int a = Integer.parseInt(args[0]);
        int b = Integer.parseInt(args[1]);

        System.out.println("Product = " + (a * b));
    }
}
```

**Command:**

```bash
java Main 5 4
```

**Output:**

```text
Product = 20
```

The condition checks whether at least two arguments have been provided before accessing the array elements.

## 8. Handling Invalid Input

What happens if we pass text instead of a number?

For example:

```bash
java Main Hello 20
```

If the program tries to convert `"Hello"` using `Integer.parseInt()`, Java throws a `NumberFormatException`.

We can handle this using a `try-catch` block.

### Example

```java
public class Main {

    public static void main(String[] args) {

        if (args.length < 2) {
            System.out.println("Please provide two numbers.");
            return;
        }

        try {

            int a = Integer.parseInt(args[0]);
            int b = Integer.parseInt(args[1]);

            System.out.println("Sum = " + (a + b));

        } catch (NumberFormatException e) {

            System.out.println("Please enter valid integers.");
        }
    }
}
```

**Command 1:**

```bash
java Main 10 20
```

**Output:**

```text
Sum = 30
```

**Command 2:**

```bash
java Main Hello 20
```

**Output:**

```text
Please enter valid integers.
```

## 9. Passing Multiple Arguments

We can pass any number of command-line arguments, subject to practical system limits.

### Example: Display Student Details

```java
public class Main {

    public static void main(String[] args) {

        if (args.length < 3) {
            System.out.println("Please provide name, age and branch.");
            return;
        }

        String name = args[0];
        int age = Integer.parseInt(args[1]);
        String branch = args[2];

        System.out.println("Student Details");
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
        System.out.println("Branch: " + branch);
    }
}
```

**Command:**

```bash
java Main Ankita 18 CSE
```

**Output:**

```text
Student Details
Name: Ankita
Age: 18
Branch: CSE
```

## 10. Passing Arguments Containing Spaces

By default, spaces separate command-line arguments.

If we want to pass multiple words as a single argument, we can enclose them in double quotation marks.

**Command:**

```bash
java Main "Ankita Maji" 18 CSE
```

In this case:

| Array Element | Value |
|---|---|
| `args[0]` | `"Ankita Maji"` |
| `args[1]` | `"18"` |
| `args[2]` | `"CSE"` |

The double quotation marks group the words into one argument. They are not part of the argument value.

## 11. Command-Line Arguments vs Scanner

Both command-line arguments and `Scanner` can be used to provide input to Java programs.

| Command-Line Arguments | Scanner |
|---|---|
| Input is provided when the program starts. | Input is generally provided while the program is running. |
| Values are stored in `String[] args`. | Values are read using Scanner methods. |
| All arguments are initially strings. | Scanner provides methods to read different data types. |
| Useful for scripts and automated execution. | Useful for interactive programs. |

### Scanner Example

```java
import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter your name: ");
        String name = sc.nextLine();

        System.out.println("Hello, " + name);

        sc.close();
    }
}
```

## 12. Important Points to Remember

1. Command-line arguments are passed when executing a Java program.
2. They are received through `String[] args` in the `main()` method.
3. Array indexing starts from `0`.
4. All command-line arguments are initially stored as strings.
5. Use `Integer.parseInt()` to convert a string into an integer.
6. Use `args.length` to find the number of arguments.
7. Check the array length before accessing its elements.
8. Invalid numeric input can cause a `NumberFormatException`.
9. Use quotation marks to pass multiple words as one argument.

## 13. Summary

Command-line arguments allow users to pass values to a Java program during execution.

Java stores these values in the `String[] args` parameter of the `main()` method.

We can access individual arguments using array indexing, determine their count using `args.length`, and convert them into other data types when required.

## 14. Previous and Next Topics

**Previous Topic:** [16. Recursion vs Iteration](16-Recursion-vs-Iteration.md)

**Next Topic:** [18. Methods Best Practices](18-Methods-Best-Practices.md)
