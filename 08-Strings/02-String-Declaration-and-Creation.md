# String Declaration and Creation in Java

## 1. Introduction

A String is an object used to represent a sequence of characters in Java.

Before working with String methods and operations, we need to understand how to declare, initialize, and create String objects.

Java provides different ways to create Strings:

1. Using String literals.
2. Using the `new` keyword.
3. Using an empty String.
4. Using a character array.

## 2. String Declaration

Declaration means specifying the data type and variable name.

**Syntax:**

```java
String variableName;
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String name;

        name = "Ankita";

        System.out.println(name);
    }
}
```

**Output:**

```text
Ankita
```

Here:
- `String` is the data type.
- `name` is the variable name.
- `"Ankita"` is the assigned value.

## 3. String Initialization

Initialization means assigning a value to a String variable.

### A. Declaration and Initialization Together

```java
String language = "Java";
```

### B. Declaration and Initialization Separately

```java
String language;

language = "Java";
```

Both approaches are valid.

## 4. Creating a String Using a String Literal

This is the most commonly used way to create a String.

**Syntax:**

```java
String variableName = "value";
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String language = "Java";
        String topic = "Programming";

        System.out.println(language);
        System.out.println(topic);
    }
}
```

**Output:**

```text
Java
Programming
```

### Understanding the String Pool

Java maintains a special memory area called the String Pool.

When a String literal is created, Java can reuse an existing pooled String object if an identical literal is already available.

Example:

```java
public class Main {
    public static void main(String[] args) {

        String s1 = "Java";
        String s2 = "Java";

        System.out.println(s1 == s2);
    }
}
```

**Output:**

```text
true
```

Both variables refer to the same pooled String object.

## 5. Creating a String Using the new Keyword

We can also create a String object using the `new` keyword.

**Syntax:**

```java
String variableName = new String("value");
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String s1 = new String("Java");

        System.out.println(s1);
    }
}
```

**Output:**

```text
Java
```

Using `new String()` explicitly creates a new String object rather than simply reusing the pooled literal object.

### Comparing String Literal and new String()

```java
public class Main {
    public static void main(String[] args) {

        String s1 = "Java";
        String s2 = new String("Java");

        System.out.println(s1 == s2);
        System.out.println(s1.equals(s2));
    }
}
```

**Output:**

```text
false
true
```

**Explanation:**

- `==` checks whether both references point to the same object.
- `equals()` compares the actual String contents.
- Both Strings contain `"Java"`, but they are different objects.

## 6. Creating an Empty String

An empty String is a String containing zero characters.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String name = "";

        System.out.println("Length = " + name.length());
    }
}
```

**Output:**

```text
Length = 0
```

An empty String is different from `null`.

```java
String a = "";
String b = null;
```

- `a` refers to a valid String containing no characters.
- `b` does not refer to any String object.

Calling a String method on `b` would cause a `NullPointerException`.

## 7. Creating a String From a Character Array

We can create a String using a character array.

### Example

```java
public class Main {
    public static void main(String[] args) {

        char[] letters = {'J', 'a', 'v', 'a'};

        String language = new String(letters);

        System.out.println(language);
    }
}
```

**Output:**

```text
Java
```

The character array is used to create a String containing those characters.

## 8. Creating a String From a Part of a Character Array

The `String` constructor can also create a String from a selected portion of a character array.

**Syntax:**

```java
new String(charArray, offset, count);
```

- `charArray`: The source character array.
- `offset`: Starting index.
- `count`: Number of characters to copy.

### Example

```java
public class Main {
    public static void main(String[] args) {

        char[] letters = {'P', 'r', 'o', 'g', 'r', 'a', 'm'};

        String result = new String(letters, 0, 4);

        System.out.println(result);
    }
}
```

**Output:**

```text
Prog
```

The String contains four characters starting from index `0`.

## 9. Creating a String Using String.valueOf()

The `valueOf()` method converts different data types into their String representation.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int number = 100;
        double price = 99.5;
        boolean status = true;

        String s1 = String.valueOf(number);
        String s2 = String.valueOf(price);
        String s3 = String.valueOf(status);

        System.out.println(s1);
        System.out.println(s2);
        System.out.println(s3);
    }
}
```

**Output:**

```text
100
99.5
true
```

This method is useful when we need to convert primitive values into Strings.

## 10. String Declaration vs Initialization vs Creation

| Term | Meaning | Example |
|---|---|---|
| Declaration | Declaring a String variable | `String name;` |
| Initialization | Assigning a value | `name = "Java";` |
| Creation | Creating a String object | `new String("Java")` |

These terms are related but have different meanings.

## 11. Important Differences Between String Literal and new String()

| String Literal | new String() |
|---|---|
| Uses double quotation marks directly | Uses the `new` keyword |
| Can reuse an existing pooled String | Explicitly creates a new String object |
| Usually preferred for ordinary text | Used when explicit object creation is required |
| Example: `"Java"` | Example: `new String("Java")` |

## 12. Common Mistakes

1. Using single quotes instead of double quotes.
2. Forgetting to initialize a local String variable before using it.
3. Confusing an empty String with `null`.
4. Using `==` when comparing String contents.
5. Assuming `new String("Java")` and `"Java"` refer to the same object.
6. Forgetting that String objects are immutable.

## 13. Important Points to Remember

- String is a reference type in Java.
- String belongs to the `java.lang` package.
- String literals use double quotation marks.
- String objects can be created using literals or the `new` keyword.
- Java maintains a String Pool for String literals.
- `==` compares object references.
- `equals()` compares String contents.
- An empty String has length zero.
- `String.valueOf()` converts values into Strings.
- Strings are immutable.

## 14. Previous and Next Topics

**Previous:** [Introduction to Strings](01-Introduction-to-Strings.md)

**Next:** [String Immutability](03-String-Immutability.md)
