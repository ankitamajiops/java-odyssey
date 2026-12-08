# StringBuffer in Java

## 1. Introduction to StringBuffer

`StringBuffer` is a class in Java used to create and modify mutable sequences of characters.

Unlike `String`, which is immutable, a `StringBuffer` object can be modified without creating a completely new object for every change.

It is available in the `java.lang` package, so no import statement is required.

### Example

```java
public class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("Hello");

        sb.append(" World");

        System.out.println(sb);
    }
}
```

**Output:**
```text
Hello World
```

Here, the original `StringBuffer` object is modified by adding `" World"`.

---

## 2. Why Do We Use StringBuffer?

Suppose we repeatedly modify a string.

With `String`, every modification creates a new object.

With `StringBuffer`, modifications happen to the existing mutable object.

### Example using String

```java
public class Main {
    public static void main(String[] args) {
        String str = "Hello";

        str = str + " World";

        System.out.println(str);
    }
}
```

**Output:**
```text
Hello World
```

### Example using StringBuffer

```java
public class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("Hello");

        sb.append(" World");

        System.out.println(sb);
    }
}
```

**Output:**
```text
Hello World
```

The `StringBuffer` object is modified directly.

---

## 3. Creating a StringBuffer

We can create a `StringBuffer` object in different ways.

### A. Empty StringBuffer

```java
StringBuffer sb = new StringBuffer();
```

Creates an empty buffer with a default capacity of 16 characters.

### B. StringBuffer with an Initial Value

```java
StringBuffer sb = new StringBuffer("Java");
```

Creates a buffer containing `"Java"`.

Its initial capacity is 20 because the default additional capacity is 16.

### C. StringBuffer with a Specific Capacity

```java
StringBuffer sb = new StringBuffer(50);
```

Creates an empty buffer with an initial capacity of 50 characters.

---

## 4. Important StringBuffer Methods

### A. append()

Adds characters at the end of the existing content.

```java
StringBuffer sb = new StringBuffer("Hello");

sb.append(" Java");

System.out.println(sb);
```

**Output:**
```text
Hello Java
```

### B. insert()

Inserts characters at a specified index.

```java
StringBuffer sb = new StringBuffer("Hello");

sb.insert(5, " Java");

System.out.println(sb);
```

**Output:**
```text
Hello Java
```

### C. replace()

Replaces characters between the specified start and end indexes.

The ending index is exclusive.

```java
StringBuffer sb = new StringBuffer("Hello World");

sb.replace(6, 11, "Java");

System.out.println(sb);
```

**Output:**
```text
Hello Java
```

### D. delete()

Removes characters between the specified start and end indexes.

The ending index is exclusive.

```java
StringBuffer sb = new StringBuffer("Hello World");

sb.delete(5, 11);

System.out.println(sb);
```

**Output:**
```text
Hello
```

### E. deleteCharAt()

Removes the character at a specified index.

```java
StringBuffer sb = new StringBuffer("Hello");

sb.deleteCharAt(1);

System.out.println(sb);
```

**Output:**
```text
Hllo
```

### F. reverse()

Reverses the character sequence.

```java
StringBuffer sb = new StringBuffer("Java");

sb.reverse();

System.out.println(sb);
```

**Output:**
```text
avaJ
```

### G. length()

Returns the number of characters currently stored.

```java
StringBuffer sb = new StringBuffer("Java");

System.out.println(sb.length());
```

**Output:**
```text
4
```

### H. capacity()

Returns the current allocated capacity of the buffer.

```java
StringBuffer sb = new StringBuffer();

System.out.println(sb.capacity());
```

**Output:**
```text
16
```

### I. ensureCapacity()

Ensures that the buffer has at least the specified capacity.

```java
StringBuffer sb = new StringBuffer();

sb.ensureCapacity(50);

System.out.println(sb.capacity());
```

**Output:**
```text
50
```

### J. setCharAt()

Changes the character at a specified index.

```java
StringBuffer sb = new StringBuffer("Java");

sb.setCharAt(0, 'L');

System.out.println(sb);
```

**Output:**
```text
Lava
```

### K. charAt()

Returns the character at a specified index.

```java
StringBuffer sb = new StringBuffer("Java");

System.out.println(sb.charAt(1));
```

**Output:**
```text
a
```

### L. substring()

Returns a part of the character sequence as a `String`.

```java
StringBuffer sb = new StringBuffer("Programming");

System.out.println(sb.substring(0, 7));
```

**Output:**
```text
Program
```

Remember: `substring()` does not modify the original `StringBuffer`.

### M. toString()

Converts the `StringBuffer` into a `String`.

```java
StringBuffer sb = new StringBuffer("Java");

String str = sb.toString();

System.out.println(str);
```

**Output:**
```text
Java
```

---

## 5. Understanding Length and Capacity

Length and capacity are different concepts.

- **Length:** Number of characters currently stored.
- **Capacity:** Amount of character storage currently allocated.

### Example

```java
public class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("Java");

        System.out.println("Length: " + sb.length());
        System.out.println("Capacity: " + sb.capacity());
    }
}
```

**Output:**
```text
Length: 4
Capacity: 20
```

The initial capacity is calculated as:

```text
Initial capacity = String length + 16
```

For `"Java"`:

```text
4 + 16 = 20
```

When more space is required, Java can automatically increase the capacity.

---

## 6. StringBuffer Is Mutable

A `StringBuffer` object can be modified after its creation.

### Example

```java
public class Main {
    public static void main(String[] args) {
        StringBuffer sb = new StringBuffer("Hello");

        sb.append(" Java");
        sb.insert(0, "Learn ");
        sb.replace(6, 11, "Programming");

        System.out.println(sb);
    }
}
```

**Output:**
```text
Learn Programming Java
```

The same buffer is modified through multiple operations.

---

## 7. Thread Safety in StringBuffer

One of the important features of `StringBuffer` is thread safety.

Its methods are synchronized, which helps protect individual method operations when multiple threads access the same buffer.

This means that two threads cannot simultaneously execute the same synchronized method on the same object.

However, a sequence of multiple method calls is not automatically one indivisible operation. Additional synchronization may be needed when an entire sequence must happen atomically.

### Important Point

- `StringBuffer` is synchronized.
- `StringBuilder` is not synchronized.
- Synchronization can introduce some performance overhead.

---

## 8. StringBuffer vs StringBuilder

Both classes are mutable, but they differ in synchronization.

| Feature | StringBuffer | StringBuilder |
|---|---|---|
| Mutability | Mutable | Mutable |
| Thread safety | Synchronized methods | Not synchronized |
| Performance | May have synchronization overhead | Generally faster |
| Introduced | Java 1.0 | Java 5 |
| Best use | Shared buffer with synchronization needs | Single-threaded modifications |

### Example

```java
StringBuffer sb1 = new StringBuffer("Java");

StringBuilder sb2 = new StringBuilder("Java");
```

Both support methods such as `append()`, `insert()`, `delete()` and `reverse()`.

---

## 9. Complete Example

```java
public class Main {
    public static void main(String[] args) {

        StringBuffer sb = new StringBuffer("Hello");

        // Add text
        sb.append(" World");
        System.out.println(sb);

        // Insert text
        sb.insert(6, "Java ");
        System.out.println(sb);

        // Replace text
        sb.replace(6, 11, "Beautiful");
        System.out.println(sb);

        // Delete characters
        sb.delete(5, 15);
        System.out.println(sb);

        // Reverse the content
        sb.reverse();
        System.out.println(sb);

        // Display length and capacity
        System.out.println("Length: " + sb.length());
        System.out.println("Capacity: " + sb.capacity());
    }
}
```

**Output:**
```text
Hello World
Hello Java World
Hello Beautiful World
Hello World
dlroW olleH
Length: 11
Capacity: 21
```

---

## 10. Important Points to Remember

1. `StringBuffer` is a mutable sequence of characters.
2. It belongs to the `java.lang` package.
3. Its methods are synchronized.
4. Its default capacity is 16.
5. When initialized with a string, its initial capacity is the string length plus 16.
6. `append()` adds characters at the end.
7. `insert()` adds characters at a specified position.
8. `delete()` removes a range of characters.
9. `reverse()` reverses the content.
10. `toString()` converts the buffer into a `String`.
11. `length()` and `capacity()` return different values.
12. `StringBuffer` does not override `equals()`, so its equality comparison uses object identity rather than comparing character content.

---

## 11. When Should We Use StringBuffer?

Use `StringBuffer` when:

- Multiple threads may access the same buffer.
- You need synchronized individual buffer operations.
- You frequently modify character sequences in a shared context.

For ordinary single-threaded string modifications, `StringBuilder` is generally preferred because it avoids synchronization overhead.

---

## 12. Previous and Next Topics

**Previous Topic:** [StringBuilder in Java](15-StringBuilder.md)

**Next Topic:** [String vs StringBuilder vs StringBuffer](17-String-vs-StringBuilder-vs-StringBuffer.md)
