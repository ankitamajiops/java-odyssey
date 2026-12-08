# String Immutability in Java

## 1. What is String Immutability?

In Java, Strings are **immutable**, which means that once a String object is created, its original content cannot be changed.

If we perform an operation that appears to modify a String, Java creates a new String object instead of changing the existing one.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java";

        str.concat(" Programming");

        System.out.println(str);
    }
}
```

**Output:**

```text
Java
```

**Explanation:**

- We created a String object containing `"Java"`.
- The `concat()` method returns a new String containing `"Java Programming"`.
- We did not store that returned String.
- Therefore, the original String remains unchanged.

---

## 2. How to Store the Modified String

If we want to use the modified String, we must assign the returned value to a variable.

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java";

        str = str.concat(" Programming");

        System.out.println(str);
    }
}
```

**Output:**

```text
Java Programming
```

**Explanation:**

- Initially, `str` refers to the String `"Java"`.
- `concat()` creates and returns a new String.
- The assignment makes `str` refer to the new String.
- The original String object is not modified.

---

## 3. More Examples of String Immutability

Many String methods return new String objects rather than modifying the original String.

### Example 1: toUpperCase()

```java
public class Main {
    public static void main(String[] args) {

        String str = "java";

        str.toUpperCase();

        System.out.println(str);
    }
}
```

**Output:**

```text
java
```

To store the uppercase result:

```java
str = str.toUpperCase();

System.out.println(str);
```

**Output:**

```text
JAVA
```

### Example 2: replace()

```java
public class Main {
    public static void main(String[] args) {

        String str = "Hello Java";

        str.replace("Java", "World");

        System.out.println(str);
    }
}
```

**Output:**

```text
Hello Java
```

To store the replacement:

```java
str = str.replace("Java", "World");

System.out.println(str);
```

**Output:**

```text
Hello World
```

### Example 3: trim()

```java
public class Main {
    public static void main(String[] args) {

        String str = "   Java   ";

        str.trim();

        System.out.println(str);
    }
}
```

**Output:**

```text
   Java   
```

To store the trimmed result:

```java
str = str.trim();

System.out.println(str);
```

**Output:**

```text
Java
```

---

## 4. Why Are Strings Immutable in Java?

String immutability provides several important benefits.

### 1. Security

Strings are commonly used to store sensitive information such as file paths, usernames, and configuration values.

Immutability helps prevent the original String content from being unexpectedly changed after it has been created.

### 2. String Pool Safety

Java maintains a special memory area called the **String Pool**, where String literals can be reused.

For example:

```java
String s1 = "Java";
String s2 = "Java";
```

Both variables can refer to the same String object in the String Pool.

Since Strings are immutable, one reference cannot change the shared object's content and unexpectedly affect the other reference.

### 3. Thread Safety

Immutable objects can be safely shared between multiple threads because their state cannot be modified after creation.

This makes Strings easier to use in multithreaded programs.

### 4. Performance and Hashing

Strings are frequently used as keys in collections such as `HashMap`.

Because their content cannot change, their hash code remains consistent. This helps collections work reliably.

---

## 5. String Immutability vs Variable Reassignment

These two concepts are different.

- **Immutability:** The content of an existing String object cannot be changed.
- **Reassignment:** A variable can be made to refer to another String object.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Hello";

        str = "World";

        System.out.println(str);
    }
}
```

**Output:**

```text
World
```

The variable `str` now refers to `"World"` instead of `"Hello"`.

The original String object `"Hello"` was not modified.

---

## 6. String vs StringBuilder

Java provides another class called `StringBuilder`, which allows us to modify its content.

| Feature | String | StringBuilder |
|---|---|---|
| Mutability | Immutable | Mutable |
| Modification | Creates a new String when needed | Modifies the existing object |
| Performance | Less suitable for repeated modifications | Generally better for repeated modifications |
| Thread Safety | Safe to share due to immutability | Not synchronized |

### Example

**Using String:**

```java
String str = "Hello";

str = str.concat(" World");

System.out.println(str);
```

**Output:**

```text
Hello World
```

**Using StringBuilder:**

```java
StringBuilder sb = new StringBuilder("Hello");

sb.append(" World");

System.out.println(sb);
```

**Output:**

```text
Hello World
```

The important difference is that `StringBuilder` modifies its existing object, whereas String operations that change content return a new String.

We will study StringBuilder in detail later.

---

## 7. Important Points to Remember

1. Strings in Java are immutable.
2. Once a String object is created, its content cannot be changed.
3. Methods like `concat()`, `replace()`, `trim()`, and `toUpperCase()` return String results.
4. Assign the returned value if you want to use the modified String.
5. Reassigning a String variable does not modify the original object.
6. String immutability makes sharing String objects safer.
7. StringBuilder and StringBuffer are mutable classes.

---

## 8. Common Mistakes

### Mistake 1: Expecting concat() to modify the original String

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

### Mistake 2: Confusing reassignment with modification

```java
String str = "Java";

str = "Python";
```

This does not modify the original String object. It makes the variable refer to another String.

### Mistake 3: Thinking String is immutable because variables are final

A String variable does not need to be declared `final` for String immutability to apply.

Even a normal String variable cannot change the content of an existing String object.

---

## 9. Summary

String immutability is an important concept in Java.

- Strings cannot be modified after creation.
- String methods return new String results when an operation changes the content.
- Reassignment changes what a variable refers to, not the original String object.
- Immutability provides benefits related to security, sharing, and reliable hashing.
- StringBuilder and StringBuffer provide mutable alternatives.

---

## Navigation

- Previous: [String Declaration and Creation](./02-String-Declaration-and-Creation.md)
- Next: [String Length and charAt()](./04-String-Length-and-charAt.md)

**Back to:** [Strings - README](./README.md)
