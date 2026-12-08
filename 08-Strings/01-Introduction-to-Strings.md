# Introduction to Strings in Java

## 1. What Is a String?

A String in Java is a sequence of characters used to represent text.

For example:

- `"Hello"`
- `"Java Programming"`
- `"Ankita"`
- `"12345"`

Strings are used to store names, messages, addresses, sentences, and other text-based information.

In Java, `String` is a predefined class available in the `java.lang` package.

This means we do not need to import it separately.

## 2. Creating a String

There are two common ways to create a String in Java:

1. Using a String literal.
2. Using the `new` keyword.

### A. Using a String Literal

This is the simplest and most commonly used approach.

**Syntax:**

```java
String variableName = "text";
```

**Example:**

```java
public class Main {
    public static void main(String[] args) {

        String name = "Ankita";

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
- `"Ankita"` is the string value.

### B. Using the new Keyword

We can also create a String object using the `new` keyword.

**Example:**

```java
public class Main {
    public static void main(String[] args) {

        String name = new String("Java");

        System.out.println(name);
    }
}
```

**Output:**

```text
Java
```

Both approaches create a String that can be used to represent text, but their object creation behavior differs.

## 3. String Is a Class, Not a Primitive Data Type

Java has eight primitive data types:

- `byte`
- `short`
- `int`
- `long`
- `float`
- `double`
- `char`
- `boolean`

String is not one of these primitive types.

It is a class in Java.

**Example:**

```java
int age = 18;
char grade = 'A';
String name = "Ankita";
```

Here:
- `int` is a primitive data type.
- `char` is a primitive data type.
- `String` is a reference type.

## 4. String Declaration and Initialization

Declaration means creating a variable with a specified type and name.

Initialization means assigning a value to that variable.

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

We can also declare and initialize a String in one statement:

```java
String language = "Java";
```

## 5. Printing Strings

We can display String values using `System.out.println()` and `System.out.print()`.

### Using println()

```java
public class Main {
    public static void main(String[] args) {

        String firstName = "Ankita";
        String language = "Java";

        System.out.println(firstName);
        System.out.println(language);
    }
}
```

**Output:**

```text
Ankita
Java
```

### Using print()

```java
public class Main {
    public static void main(String[] args) {

        String firstName = "Ankita";
        String language = "Java";

        System.out.print(firstName);
        System.out.print(language);
    }
}
```

**Output:**

```text
AnkitaJava
```

`println()` moves to the next line after printing, while `print()` does not.

## 6. String Values Must Use Double Quotes

In Java, String literals are written inside double quotation marks.

### Correct

```java
String name = "Ankita";
```

### Incorrect

```java
String name = 'Ankita';
```

Single quotation marks are used for a single `char` value, not a String.

For example:

```java
char grade = 'A';
String gradeName = "Excellent";
```

## 7. Strings Can Contain Spaces and Special Characters

A String can contain letters, numbers, spaces, and special characters.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String message = "Welcome to Java Programming!";
        String sentence = "Java is easy to learn.";

        System.out.println(message);
        System.out.println(sentence);
    }
}
```

**Output:**

```text
Welcome to Java Programming!
Java is easy to learn.
```

## 8. Strings Are Immutable in Java

One of the most important properties of String is immutability.

Immutable means that once a String object is created, its contents cannot be changed.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String language = "Java";

        language.concat(" Programming");

        System.out.println(language);
    }
}
```

**Output:**

```text
Java
```

Why?

The `concat()` method creates a new String. It does not modify the original String object.

To store the result, assign it back:

```java
public class Main {
    public static void main(String[] args) {

        String language = "Java";

        language = language.concat(" Programming");

        System.out.println(language);
    }
}
```

**Output:**

```text
Java Programming
```

We will study String immutability in more detail later.

## 9. String and Character Array

A String represents a sequence of characters.

A character array can also store multiple characters.

### Character Array Example

```java
public class Main {
    public static void main(String[] args) {

        char[] letters = {'J', 'a', 'v', 'a'};

        for (int i = 0; i < letters.length; i++) {
            System.out.print(letters[i]);
        }
    }
}
```

**Output:**

```text
Java
```

### String Example

```java
public class Main {
    public static void main(String[] args) {

        String language = "Java";

        System.out.println(language);
    }
}
```

**Output:**

```text
Java
```

Both can represent text, but they are different types with different features.

## 10. Important Differences Between String and char

| String | char |
|---|---|
| Reference type | Primitive type |
| Stores a sequence of characters | Stores one character |
| Uses double quotes | Uses single quotes |
| Example: `"Java"` | Example: `'J'` |
| Can have methods | Does not have String methods |

## 11. Common Mistakes

1. Using single quotes for a String.
2. Using double quotes for a `char`.
3. Assuming String is a primitive data type.
4. Assuming String methods directly modify the original object.
5. Forgetting to assign the result of `concat()` when you want to keep the combined String.
6. Confusing `print()` with `println()`.

## 12. Important Points to Remember

- String is a class in Java.
- String belongs to the `java.lang` package.
- String is a reference type.
- String literals use double quotation marks.
- A String can contain multiple characters.
- Strings are immutable.
- We can create Strings using literals or the `new` keyword.
- String and `char` are different.

## 13. Previous and Next Topics

**Previous:** [Arrays Best Practices](../07-Arrays/27-Arrays-Best-Practices.md)

**Next:** [String Declaration and Creation](02-String-Declaration-and-Creation.md)
