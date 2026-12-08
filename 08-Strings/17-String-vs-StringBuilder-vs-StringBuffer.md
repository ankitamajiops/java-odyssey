# String vs StringBuilder vs StringBuffer in Java

## 1. Introduction

Java provides three commonly used classes for working with character sequences:

1. `String`
2. `StringBuilder`
3. `StringBuffer`

All three store text, but they differ in how they handle modifications.

The most important differences are:

- Mutability
- Performance
- Thread safety
- Memory behavior
- Suitable use cases

---

## 2. String in Java

`String` is an immutable class.

Once a String object is created, its content cannot be changed. Any operation that appears to modify a string creates or returns another String value.

### Example

```java
public class Main {
    public static void main(String[] args) {
        String str = "Hello";

        str.concat(" Java");

        System.out.println(str);
    }
}
```

**Output:**

```text
Hello
```

Why?

The `concat()` method returns a new String. It does not modify the original object.

To store the modified result:

```java
String str = "Hello";

str = str.concat(" Java");

System.out.println(str);
```

**Output:**

```text
Hello Java
```

### Important Features

- Immutable.
- Safe to share because its content cannot change.
- String literals can be stored in the String pool.
- Repeated modifications may create many temporary objects.

---

## 3. StringBuilder in Java

`StringBuilder` is a mutable class.

Its content can be modified without creating a new StringBuilder object for every operation.

### Example

```java
public class Main {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder("Hello");

        sb.append(" Java");

        System.out.println(sb);
    }
}
```

**Output:**

```text
Hello Java
```

The existing StringBuilder object is modified.

### Important Features

- Mutable.
- Not synchronized.
- Generally faster than StringBuffer for similar modifications.
- Suitable for single-threaded string operations.

---

## 4. StringBuffer in Java

`StringBuffer` is also a mutable class.

Its methods are synchronized, making individual operations suitable for shared access between multiple threads.

### Example

```java
public class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("Hello");

        sb.append(" Java");

        System.out.println(sb);
    }
}
```

**Output:**

```text
Hello Java
```

### Important Features

- Mutable.
- Synchronized methods.
- Supports thread-safe individual operations.
- May have synchronization overhead compared with StringBuilder.

---

## 5. Main Differences

| Feature | String | StringBuilder | StringBuffer |
|---|---|---|---|
| Mutability | Immutable | Mutable | Mutable |
| Modification | Creates a new String value | Modifies existing object | Modifies existing object |
| Thread safety | Safe to share due to immutability | Not synchronized | Synchronized methods |
| Performance for repeated modifications | Often less efficient | Generally fastest of the three | Synchronization adds overhead |
| String pool | String literals can use it | No String pool for its mutable contents | No String pool for its mutable contents |
| Introduced | Java 1.0 | Java 5 | Java 1.0 |

---

## 6. Understanding Mutability with an Example

### A. String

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

The original String remains unchanged.

### B. StringBuilder

```java
public class Main {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder("Java");

        sb.append(" Programming");

        System.out.println(sb);
    }
}
```

**Output:**

```text
Java Programming
```

The existing object is modified.

### C. StringBuffer

```java
public class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("Java");

        sb.append(" Programming");

        System.out.println(sb);
    }
}
```

**Output:**

```text
Java Programming
```

The existing object is modified.

---

## 7. Understanding Performance

Suppose we need to append text many times.

Using String repeatedly can create many intermediate String objects.

StringBuilder and StringBuffer are designed to make repeated modifications more convenient and efficient.

### Example using StringBuilder

```java
public class Main {
    public static void main(String[] args) {
        StringBuilder sb = new StringBuilder();

        for (int i = 1; i <= 5; i++) {
            sb.append(i).append(" ");
        }

        System.out.println(sb);
    }
}
```

**Output:**

```text
1 2 3 4 5
```

StringBuilder is generally a good choice for building strings inside loops when only one thread is modifying the builder.

---

## 8. Understanding Thread Safety

Thread safety becomes important when multiple threads access the same object.

### String

A String object is immutable, so its content cannot be changed after creation. This makes sharing String values safe with respect to their contents.

### StringBuilder

StringBuilder does not synchronize its methods.

If multiple threads modify the same StringBuilder without proper coordination, their operations can interfere with each other.

### StringBuffer

StringBuffer synchronizes its methods.

This helps prevent simultaneous execution of individual synchronized methods on the same object.

However, multiple method calls together are not automatically atomic. If an entire sequence must be performed as one operation, additional synchronization may be required.

---

## 9. Common Methods

StringBuilder and StringBuffer share many methods.

| Method | Purpose |
|---|---|
| `append()` | Adds characters at the end |
| `insert()` | Inserts characters at an index |
| `replace()` | Replaces a range of characters |
| `delete()` | Deletes a range of characters |
| `deleteCharAt()` | Deletes one character |
| `reverse()` | Reverses the content |
| `length()` | Returns the number of characters |
| `capacity()` | Returns the allocated capacity |
| `charAt()` | Returns a character at an index |
| `setCharAt()` | Changes a character at an index |
| `toString()` | Converts the content into a String |

String has its own methods, such as `substring()`, `concat()`, `trim()`, and `toUpperCase()`.

---

## 10. When Should We Use Each One?

### Use String when:

- The text does not need frequent modification.
- You are storing names, messages, or fixed text.
- You want an immutable value.
- You need to share text without worrying about its content being modified.

### Use StringBuilder when:

- You need frequent string modifications.
- You are building strings inside loops.
- One thread is responsible for modifying the object.
- Performance is important and synchronization is unnecessary.

### Use StringBuffer when:

- Multiple threads share a buffer.
- Synchronized individual operations are useful.
- You need a mutable character sequence with synchronized methods.

---

## 11. Complete Comparison Program

```java
public class Main {
    public static void main(String[] args) {

        // String
        String str = "Hello";
        str = str.concat(" Java");

        // StringBuilder
        StringBuilder sb = new StringBuilder("Hello");
        sb.append(" Java");

        // StringBuffer
        StringBuffer sbf = new StringBuffer("Hello");
        sbf.append(" Java");

        System.out.println("String: " + str);
        System.out.println("StringBuilder: " + sb);
        System.out.println("StringBuffer: " + sbf);
    }
}
```

**Output:**

```text
String: Hello Java
StringBuilder: Hello Java
StringBuffer: Hello Java
```

All three display the same text, but their internal modification behavior is different.

---

## 12. Important Points to Remember

1. String is immutable.
2. StringBuilder is mutable.
3. StringBuffer is mutable.
4. StringBuilder methods are not synchronized.
5. StringBuffer methods are synchronized.
6. StringBuilder is generally preferred for single-threaded modifications.
7. StringBuffer is useful when synchronized buffer operations are required.
8. String literals can use the String pool.
9. StringBuilder and StringBuffer are not immutable String objects.
10. Both StringBuilder and StringBuffer can be converted into String using `toString()`.

---

## 13. Quick Revision Table

| Question | Answer |
|---|---|
| Which class is immutable? | String |
| Which classes are mutable? | StringBuilder and StringBuffer |
| Which class has synchronized methods? | StringBuffer |
| Which is generally faster for single-threaded modifications? | StringBuilder |
| Which class is commonly used for fixed text? | String |
| Which method converts a builder into String? | `toString()` |
| Which method adds text at the end? | `append()` |

---

## 14. Previous and Next Topics

**Previous Topic:** [StringBuffer in Java](16-StringBuffer.md)

**Next Topic:** [String Formatting in Java](18-String-Formatting.md)
