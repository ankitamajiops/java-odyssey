# String Formatting in Java

## 1. Introduction to String Formatting

String formatting is the process of arranging and displaying text and values in a specific format.

Java provides formatting methods that allow us to control:

- How numbers are displayed.
- How many decimal places are shown.
- How text is aligned.
- How values are inserted into a string.
- How dates and other values are represented.

Java commonly uses:

1. `printf()`
2. `String.format()`
3. `formatted()`

---

## 2. Using printf()

The `printf()` method is used to display formatted output.

It allows us to insert values into a string using format specifiers.

### Syntax

```java
System.out.printf("format string", arguments);
```

### Example

```java
public class Main {
    public static void main(String[] args) {
        String name = "Ankita";
        int age = 18;

        System.out.printf("Name: %s, Age: %d", name, age);
    }
}
```

**Output:**

```text
Name: Ankita, Age: 18
```

Here:

- `%s` represents a String.
- `%d` represents an integer.
- The supplied arguments replace the corresponding format specifiers.

Note: `printf()` does not automatically add a new line at the end.

---

## 3. Common Format Specifiers

Format specifiers determine how values are displayed.

| Specifier | Meaning | Example |
|---|---|---|
| `%s` | String | `"Java"` |
| `%d` | Integer | `100` |
| `%f` | Floating-point number | `10.5` |
| `%c` | Character | `'A'` |
| `%b` | Boolean | `true` |
| `%n` | Platform-specific newline | New line |
| `%%` | Percent symbol | `%` |

### Example

```java
public class Main {
    public static void main(String[] args) {
        String name = "Java";
        int number = 100;
        double price = 99.5;
        char grade = 'A';
        boolean passed = true;

        System.out.printf("Name: %s%n", name);
        System.out.printf("Number: %d%n", number);
        System.out.printf("Price: %f%n", price);
        System.out.printf("Grade: %c%n", grade);
        System.out.printf("Passed: %b%n", passed);
    }
}
```

**Output:**

```text
Name: Java
Number: 100
Price: 99.500000
Grade: A
Passed: true
```

---

## 4. Formatting Decimal Numbers

By default, `%f` displays six digits after the decimal point.

We can control the number of decimal places using precision.

### Syntax

```java
%.2f
```

This displays two digits after the decimal point.

### Example

```java
public class Main {
    public static void main(String[] args) {
        double price = 123.456789;

        System.out.printf("%.2f%n", price);
        System.out.printf("%.3f%n", price);
        System.out.printf("%.4f%n", price);
    }
}
```

**Output:**

```text
123.46
123.457
123.4568
```

Java rounds the displayed value according to the formatting rules.

Important: Formatting the output does not change the original variable.

---

## 5. Controlling Width

We can specify the minimum width of a formatted value.

### Example

```java
public class Main {
    public static void main(String[] args) {
        int number = 25;

        System.out.printf("%5d%n", number);
        System.out.printf("%10d%n", number);
    }
}
```

**Output:**

```text
   25
        25
```

The number is right-aligned by default.

The width specifies a minimum field width, not a maximum. If the value is longer, Java displays the complete value.

---

## 6. Left Alignment

We can use the `-` flag to align text or numbers to the left.

### Example

```java
public class Main {
    public static void main(String[] args) {
        System.out.printf("|%-10s|%n", "Java");
        System.out.printf("|%-10d|%n", 25);
    }
}
```

**Output:**

```text
|Java      |
|25        |
```

Here:

- `10` specifies the minimum width.
- `-` specifies left alignment.

---

## 7. Adding Leading Zeros

We can use the `0` flag to fill unused numeric positions with zeros.

### Example

```java
public class Main {
    public static void main(String[] args) {
        int number = 25;

        System.out.printf("%05d%n", number);
    }
}
```

**Output:**

```text
00025
```

The number is displayed using at least five positions.

---

## 8. Using String.format()

`String.format()` works similarly to `printf()`, but instead of directly displaying the result, it returns a formatted String.

### Syntax

```java
String result = String.format("format string", arguments);
```

### Example

```java
public class Main {
    public static void main(String[] args) {
        String name = "Ankita";
        int age = 18;

        String result = String.format(
            "Name: %s, Age: %d", name, age
        );

        System.out.println(result);
    }
}
```

**Output:**

```text
Name: Ankita, Age: 18
```

### Difference Between printf() and String.format()

| printf() | String.format() |
|---|---|
| Displays formatted output | Returns a formatted String |
| Does not return the formatted text as a String | Returns a String |
| Used for printing | Used for storing or further processing formatted text |

---

## 9. Using formatted()

Java also provides the `formatted()` method on String objects.

It works similarly to `String.format()`.

### Example

```java
public class Main {
    public static void main(String[] args) {
        String name = "Ankita";
        int age = 18;

        String result = "Name: %s, Age: %d".formatted(name, age);

        System.out.println(result);
    }
}
```

**Output:**

```text
Name: Ankita, Age: 18
```

This method was introduced in Java 15.

---

## 10. Formatting Multiple Values

We can use multiple format specifiers in a single formatted string.

### Example

```java
public class Main {
    public static void main(String[] args) {
        String name = "Ankita";
        int rollNumber = 101;
        double marks = 95.678;

        System.out.printf(
            "Name: %s%nRoll Number: %d%nMarks: %.2f%n",
            name, rollNumber, marks
        );
    }
}
```

**Output:**

```text
Name: Ankita
Roll Number: 101
Marks: 95.68
```

The arguments are matched with format specifiers in order.

---

## 11. Formatting a Table

Formatting is useful for displaying organized output.

### Example

```java
public class Main {
    public static void main(String[] args) {

        System.out.printf("%-15s %-10s %-10s%n",
                          "Name", "Age", "Marks");

        System.out.printf("%-15s %-10d %-10.2f%n",
                          "Ankita", 18, 95.50);

        System.out.printf("%-15s %-10d %-10.2f%n",
                          "Rahul", 19, 88.75);

        System.out.printf("%-15s %-10d %-10.2f%n",
                          "Priya", 18, 91.25);
    }
}
```

**Output:**

```text
Name            Age        Marks
Ankita          18         95.50
Rahul           19         88.75
Priya           18         91.25
```

Here:

- `%-15s` displays text in a minimum width of 15 characters.
- `%-10d` displays an integer in a minimum width of 10 characters.
- `%-10.2f` displays a decimal number with two decimal places in a minimum width of 10 characters.

---

## 12. Common Formatting Mistakes

### Mistake 1: Using the Wrong Format Specifier

Incorrect:

```java
int number = 100;

System.out.printf("%s", number);
```

Use the appropriate specifier for the intended value:

```java
System.out.printf("%d", number);
```

### Mistake 2: Forgetting the Newline

```java
System.out.printf("Hello");
System.out.printf("Java");
```

Output:

```text
HelloJava
```

Use `%n` when a new line is required:

```java
System.out.printf("Hello%n");
System.out.printf("Java%n");
```

### Mistake 3: Using Incorrect Decimal Precision

```java
double value = 12.3456;

System.out.printf("%.2f", value);
```

Output:

```text
12.35
```

Remember that `.2` controls the number of digits displayed after the decimal point.

### Mistake 4: Mismatching Format Specifiers and Arguments

Make sure the supplied values match the intended format specifiers and their order. Incompatible types can cause formatting exceptions.

---

## 13. Complete Example

```java
public class Main {
    public static void main(String[] args) {

        String name = "Ankita";
        int rollNumber = 101;
        double marks = 95.6789;
        char grade = 'A';

        System.out.println("STUDENT DETAILS");
        System.out.println("----------------------------");

        System.out.printf("Name        : %s%n", name);
        System.out.printf("Roll Number : %05d%n", rollNumber);
        System.out.printf("Marks       : %.2f%n", marks);
        System.out.printf("Grade       : %c%n", grade);
    }
}
```

**Output:**

```text
STUDENT DETAILS
----------------------------
Name        : Ankita
Roll Number : 00101
Marks       : 95.68
Grade       : A
```

---

## 14. Important Points to Remember

1. `printf()` displays formatted output.
2. `String.format()` returns a formatted String.
3. `formatted()` is available from Java 15.
4. `%s` is used for strings.
5. `%d` is used for integers.
6. `%f` is used for floating-point values.
7. `%.2f` displays two decimal places.
8. `%n` inserts a platform-specific newline.
9. `%-10s` left-aligns text within a minimum width of 10.
10. `%05d` displays an integer using at least five positions, filling unused positions with zeros.
11. Formatting output does not modify the original variable.

---

## 15. Previous and Next Topics

**Previous Topic:** [String vs StringBuilder vs StringBuffer](17-String-vs-StringBuilder-vs-StringBuffer.md)

**Next Topic:** [Common String Problems in Java](19-Common-String-Problems.md)
