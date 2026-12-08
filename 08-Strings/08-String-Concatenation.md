# String Concatenation in Java

## 1. Introduction to String Concatenation

String concatenation means joining two or more Strings to create a single String.

Java provides different ways to concatenate Strings.

The commonly used approaches are:

1. Using the `+` operator
2. Using the `concat()` method
3. Using the `StringBuilder` class
4. Using the `String.join()` method
5. Using the `String.join()` method with a delimiter

String concatenation is frequently used when displaying messages, combining user input, and processing text.

---

## 2. Concatenation Using the + Operator

The `+` operator can join two or more Strings.

### Syntax

```java
String result = string1 + string2;
```

### Example 1: Joining Two Strings

```java
public class Main {
    public static void main(String[] args) {

        String first = "Hello";
        String second = "Java";

        String result = first + second;

        System.out.println(result);
    }
}
```

**Output:**

```text
HelloJava
```

**Explanation:**

- `first` contains `"Hello"`.
- `second` contains `"Java"`.
- The `+` operator joins both Strings.
- The result is stored in `result`.

### Example 2: Joining Strings with a Space

```java
public class Main {
    public static void main(String[] args) {

        String first = "Hello";
        String second = "Java";

        String result = first + " " + second;

        System.out.println(result);
    }
}
```

**Output:**

```text
Hello Java
```

The extra `" "` adds a space between the two words.

### Example 3: Joining Multiple Strings

```java
public class Main {
    public static void main(String[] args) {

        String a = "I";
        String b = "Love";
        String c = "Java";

        String result = a + " " + b + " " + c;

        System.out.println(result);
    }
}
```

**Output:**

```text
I Love Java
```

---

## 3. Concatenating Strings with Variables

We can combine Strings stored in different variables.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String name = "Ankita";
        String course = "Computer Science";

        String result = name + " studies " + course;

        System.out.println(result);
    }
}
```

**Output:**

```text
Ankita studies Computer Science
```

---

## 4. Concatenating Strings with Other Data Types

Java allows us to combine Strings with values of other data types using the `+` operator.

When one operand is a String, Java converts the other operand to its String representation.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String name = "Ankita";
        int age = 18;
        double marks = 95.5;

        String result = name + " is " + age
                        + " years old and scored " + marks;

        System.out.println(result);
    }
}
```

**Output:**

```text
Ankita is 18 years old and scored 95.5
```

### Another Example

```java
public class Main {
    public static void main(String[] args) {

        int number = 100;

        String result = "Number: " + number;

        System.out.println(result);
    }
}
```

**Output:**

```text
Number: 100
```

---

## 5. Understanding Operator Precedence During Concatenation

When the `+` operator is used with both numbers and Strings, the order of evaluation matters.

Java evaluates operators according to their precedence and associativity.

### Example 1

```java
public class Main {
    public static void main(String[] args) {

        System.out.println("Result: " + 10 + 20);
    }
}
```

**Output:**

```text
Result: 1020
```

**Explanation:**

Java evaluates the expression from left to right:

1. `"Result: " + 10` produces `"Result: 10"`.
2. `"Result: 10" + 20` produces `"Result: 1020"`.

### Example 2

```java
public class Main {
    public static void main(String[] args) {

        System.out.println("Result: " + (10 + 20));
    }
}
```

**Output:**

```text
Result: 30
```

**Explanation:**

Parentheses are evaluated first.

1. `10 + 20` produces `30`.
2. `"Result: " + 30` produces `"Result: 30"`.

**Important:** Use parentheses when you want arithmetic operations to happen before String concatenation.

---

## 6. Concatenation Using concat() Method

Java provides the `concat()` method to join two Strings.

### Syntax

```java
string1.concat(string2);
```

It returns a new String containing the combined text.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String first = "Hello";
        String second = " Java";

        String result = first.concat(second);

        System.out.println(result);
    }
}
```

**Output:**

```text
Hello Java
```

### Concatenating Multiple Strings

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java";

        str = str.concat(" is");
        str = str.concat(" powerful");

        System.out.println(str);
    }
}
```

**Output:**

```text
Java is powerful
```

**Explanation:**

Each call to `concat()` returns a new String. We assign the result back to `str` to keep the updated text.

---

## 7. Difference Between + and concat()

| Feature | `+` Operator | `concat()` Method |
|---|---|---|
| Type | Operator | Method |
| Usage | Joins Strings and other values | Joins Strings |
| Multiple values | Can join several values in one expression | Joins two Strings per call |
| Other data types | Automatically converts values to String when concatenation occurs | Requires a String argument |
| Return | String result | String result |

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java";

        System.out.println(str + " Programming");
        System.out.println(str.concat(" Programming"));
    }
}
```

**Output:**

```text
Java Programming
Java Programming
```

---

## 8. Concatenation Using StringBuilder

`StringBuilder` is a mutable class used to build and modify Strings.

Unlike String, it can modify its existing content without creating a new String for every append operation.

The `append()` method adds text to the end of the current content.

### Syntax

```java
StringBuilder sb = new StringBuilder("Hello");

sb.append(" Java");
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder("Hello");

        sb.append(" ");
        sb.append("Java");

        System.out.println(sb);
    }
}
```

**Output:**

```text
Hello Java
```

### Converting StringBuilder to String

We can use `toString()` to convert a StringBuilder object into a String.

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder("Hello");

        sb.append(" Java");

        String result = sb.toString();

        System.out.println(result);
    }
}
```

**Output:**

```text
Hello Java
```

We will study StringBuilder in detail in a later topic.

---

## 9. Concatenation Using String.join()

Java provides the static `String.join()` method to join multiple Strings using a specified delimiter.

A delimiter is a character or sequence of characters placed between the joined values.

### Syntax

```java
String.join(delimiter, elements);
```

### Example 1: Joining Words with Spaces

```java
public class Main {
    public static void main(String[] args) {

        String result = String.join(" ", "I", "Love", "Java");

        System.out.println(result);
    }
}
```

**Output:**

```text
I Love Java
```

### Example 2: Joining Words with Hyphens

```java
public class Main {
    public static void main(String[] args) {

        String result = String.join("-", "Java", "Python", "C++");

        System.out.println(result);
    }
}
```

**Output:**

```text
Java-Python-C++
```

### Example 3: Joining Words with Commas

```java
public class Main {
    public static void main(String[] args) {

        String result = String.join(", ", "Apple", "Banana", "Mango");

        System.out.println(result);
    }
}
```

**Output:**

```text
Apple, Banana, Mango
```

---

## 10. Concatenating Strings Using User Input

We can take Strings from the user and combine them.

### Example

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter first name: ");
        String first = sc.nextLine();

        System.out.print("Enter last name: ");
        String last = sc.nextLine();

        String fullName = first + " " + last;

        System.out.println("Full Name: " + fullName);

        sc.close();
    }
}
```

**Sample Input:**

```text
Enter first name: Ankita
Enter last name: Maji
```

**Output:**

```text
Full Name: Ankita Maji
```

---

## 11. String Immutability and Concatenation

Strings are immutable in Java.

This means concatenation does not modify the original String object. Instead, it produces a new String result.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Hello";

        str.concat(" World");

        System.out.println(str);
    }
}
```

**Output:**

```text
Hello
```

The returned String was not assigned to a variable.

### Correct Approach

```java
public class Main {
    public static void main(String[] args) {

        String str = "Hello";

        str = str.concat(" World");

        System.out.println(str);
    }
}
```

**Output:**

```text
Hello World
```

---

## 12. Important Points to Remember

1. String concatenation means joining two or more Strings.
2. The `+` operator is the simplest way to concatenate Strings.
3. The `concat()` method joins two Strings.
4. String concatenation can also combine Strings with numbers and other data types using `+`.
5. Parentheses can control the order of arithmetic and String operations.
6. Strings are immutable, so concatenation returns a new String.
7. `StringBuilder` is useful for repeated modifications.
8. `String.join()` joins multiple Strings using a delimiter.

---

## 13. Common Mistakes

### Mistake 1: Forgetting Spaces Between Words

```java
String result = "Hello" + "Java";

System.out.println(result);
```

**Output:**

```text
HelloJava
```

**Correction:**

```java
String result = "Hello" + " " + "Java";

System.out.println(result);
```

**Output:**

```text
Hello Java
```

### Mistake 2: Incorrect Arithmetic Evaluation

```java
System.out.println("Total: " + 10 + 20);
```

**Output:**

```text
Total: 1020
```

**Correction:**

```java
System.out.println("Total: " + (10 + 20));
```

**Output:**

```text
Total: 30
```

### Mistake 3: Forgetting String Immutability

```java
String str = "Java";

str.concat(" Programming");

System.out.println(str);
```

**Output:**

```text
Java
```

**Correction:**

```java
str = str.concat(" Programming");
```

---

## 14. Summary

String concatenation is used to combine multiple Strings into one.

In this guide, we learned:

- Concatenating Strings using the `+` operator.
- Joining Strings using `concat()`.
- Combining Strings with other data types.
- Understanding operator precedence.
- Building Strings using `StringBuilder`.
- Joining multiple Strings using `String.join()`.
- Taking user input and creating combined Strings.
- Understanding how immutability affects concatenation.

String concatenation is an important concept used in almost every Java application.

---

## Navigation

- Previous: [Substring](./07-Substring.md)
- Next: [String Searching](./09-String-Searching.md)

**Back to:** [Strings - README](./README.md)
