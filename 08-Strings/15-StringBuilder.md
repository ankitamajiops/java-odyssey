# StringBuilder in Java

## 1. Introduction

In Java, Strings are immutable. This means that once a String object is created, its contents cannot be changed.

Whenever we modify a String using operations such as concatenation, Java creates a new String object instead of changing the original one.

For example:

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

Although the output looks like the original String was modified, Java actually creates a new String.

When we need to modify text frequently, creating new String objects repeatedly can be inefficient.

Java provides the **StringBuilder** class to solve this problem.

StringBuilder represents a mutable sequence of characters. This means we can modify its contents without creating a new String object for every operation.

## 2. Creating a StringBuilder Object

We can create a StringBuilder object using its constructor.

### Syntax

```java
StringBuilder objectName = new StringBuilder();
```

We can also initialize it with an existing String.

```java
StringBuilder objectName = new StringBuilder("Hello");
```

### Example 1: Empty StringBuilder

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder();

        sb.append("Java");

        System.out.println(sb);
    }
}
```

**Output:**

```text
Java
```

### Example 2: StringBuilder with Initial Value

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder("Hello");

        System.out.println(sb);
    }
}
```

**Output:**

```text
Hello
```

**Explanation:**

- `StringBuilder` is the class.
- `sb` is the reference variable.
- `new StringBuilder("Hello")` creates a StringBuilder object containing `"Hello"`.

## 3. append() Method

The `append()` method adds characters or other values to the end of the existing StringBuilder.

### Syntax

```java
sb.append(value);
```

### Example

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

**Explanation:**

- Initially, the StringBuilder contains `"Java"`.
- `append()` adds `" Programming"` to the end.
- The existing StringBuilder object is modified.

We can also append different data types.

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder("Age: ");

        sb.append(18);
        sb.append(", Score: ");
        sb.append(95.5);

        System.out.println(sb);
    }
}
```

**Output:**

```text
Age: 18, Score: 95.5
```

## 4. insert() Method

The `insert()` method inserts a value at a specified index.

### Syntax

```java
sb.insert(index, value);
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder("Java");

        sb.insert(0, "Learn ");

        System.out.println(sb);
    }
}
```

**Output:**

```text
Learn Java
```

**Explanation:**

- The original StringBuilder contains `"Java"`.
- `insert(0, "Learn ")` inserts the text at index `0`.
- The final content becomes `"Learn Java"`.

Another example:

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder("Jvaa");

        sb.insert(2, "a");

        System.out.println(sb);
    }
}
```

**Output:**

```text
Java
```

## 5. replace() Method

The `replace()` method replaces a sequence of characters within a specified range.

### Syntax

```java
sb.replace(startIndex, endIndex, newString);
```

The starting index is inclusive, while the ending index is exclusive.

### Example

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder("I like Python");

        sb.replace(7, 13, "Java");

        System.out.println(sb);
    }
}
```

**Output:**

```text
I like Java
```

**Explanation:**

- The replacement starts at index `7`.
- The ending index `13` is excluded.
- `"Python"` is replaced with `"Java"`.

## 6. delete() Method

The `delete()` method removes characters from a specified range.

### Syntax

```java
sb.delete(startIndex, endIndex);
```

The starting index is inclusive, and the ending index is exclusive.

### Example

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder("Hello World");

        sb.delete(5, 11);

        System.out.println(sb);
    }
}
```

**Output:**

```text
Hello
```

**Explanation:**

The characters from index `5` through index `10` are removed.

## 7. deleteCharAt() Method

The `deleteCharAt()` method removes a single character at a specified index.

### Syntax

```java
sb.deleteCharAt(index);
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder("Hello");

        sb.deleteCharAt(1);

        System.out.println(sb);
    }
}
```

**Output:**

```text
Hllo
```

The character `'e'` at index `1` is removed.

## 8. reverse() Method

The `reverse()` method reverses the sequence of characters.

### Syntax

```java
sb.reverse();
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder("Java");

        sb.reverse();

        System.out.println(sb);
    }
}
```

**Output:**

```text
avaJ
```

**Explanation:**

The original sequence `"Java"` is reversed to `"avaJ"`.

## 9. length() Method

The `length()` method returns the number of characters currently stored in the StringBuilder.

### Syntax

```java
sb.length();
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder("Programming");

        System.out.println(sb.length());
    }
}
```

**Output:**

```text
11
```

Unlike an array's `length` property, StringBuilder uses the `length()` method.

## 10. capacity() Method

The `capacity()` method returns the current storage capacity of the StringBuilder.

Capacity represents how many characters can be stored before the internal storage needs to grow.

### Syntax

```java
sb.capacity();
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder();

        System.out.println(sb.capacity());

        sb.append("Java");

        System.out.println(sb.capacity());
    }
}
```

**Output:**

```text
16
16
```

**Explanation:**

- An empty StringBuilder normally starts with a default capacity of `16`.
- Adding four characters does not require additional capacity.
- Therefore, its capacity remains `16`.

**Important:** Capacity and length are different.

- `length()` gives the number of characters currently stored.
- `capacity()` gives the current available storage capacity.

## 11. ensureCapacity() Method

The `ensureCapacity()` method ensures that the StringBuilder has at least the specified capacity.

### Syntax

```java
sb.ensureCapacity(minimumCapacity);
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder();

        sb.ensureCapacity(50);

        System.out.println(sb.capacity());
    }
}
```

**Output:**

```text
50
```

The capacity is increased to at least `50` if it was smaller.

## 12. setCharAt() Method

The `setCharAt()` method replaces the character at a specified index.

### Syntax

```java
sb.setCharAt(index, character);
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder("Java");

        sb.setCharAt(0, 'K');

        System.out.println(sb);
    }
}
```

**Output:**

```text
Kava
```

The character at index `0` changes from `'J'` to `'K'`.

## 13. charAt() Method

The `charAt()` method returns the character at a specified index.

### Syntax

```java
sb.charAt(index);
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder("Java");

        System.out.println(sb.charAt(0));
        System.out.println(sb.charAt(2));
    }
}
```

**Output:**

```text
J
v
```

## 14. substring() Method

StringBuilder provides the `substring()` method to extract a portion of its character sequence.

It returns a String and does not modify the original StringBuilder.

### Syntax

```java
sb.substring(startIndex);
sb.substring(startIndex, endIndex);
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder("Programming");

        String result = sb.substring(0, 7);

        System.out.println(result);
        System.out.println(sb);
    }
}
```

**Output:**

```text
Program
Programming
```

**Explanation:**

- `substring(0, 7)` extracts characters from index `0` to `6`.
- The result is a String.
- The original StringBuilder remains unchanged.

## 15. toString() Method

The `toString()` method converts a StringBuilder object into a String.

### Syntax

```java
String str = sb.toString();
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder("Java");

        String str = sb.toString();

        System.out.println(str);
    }
}
```

**Output:**

```text
Java
```

This is useful when we need to use the final result as a normal String.

## 16. Comparing StringBuilder Objects

StringBuilder does not override `equals()` to compare character contents.

Therefore, two different StringBuilder objects containing the same text are not considered equal by `equals()`.

### Example

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb1 = new StringBuilder("Java");
        StringBuilder sb2 = new StringBuilder("Java");

        System.out.println(sb1.equals(sb2));
        System.out.println(sb1.toString().equals(sb2.toString()));
    }
}
```

**Output:**

```text
false
true
```

**Explanation:**

- `sb1.equals(sb2)` checks whether both references identify the same object.
- `toString().equals()` compares the actual String contents.

## 17. Complete StringBuilder Example

The following program demonstrates several StringBuilder methods together.

```java
public class Main {
    public static void main(String[] args) {

        StringBuilder sb = new StringBuilder("Java");

        System.out.println("Original: " + sb);

        sb.append(" Programming");
        System.out.println("After append: " + sb);

        sb.insert(0, "Learn ");
        System.out.println("After insert: " + sb);

        sb.replace(0, 5, "Study");
        System.out.println("After replace: " + sb);

        sb.delete(0, 6);
        System.out.println("After delete: " + sb);

        sb.reverse();
        System.out.println("After reverse: " + sb);
    }
}
```

**Output:**

```text
Original: Java
After append: Java Programming
After insert: Learn Java Programming
After replace: Study Java Programming
After delete: Java Programming
After reverse: gnimmargorP avaJ
```

## 18. StringBuilder and Performance

StringBuilder is especially useful when we need to perform repeated modifications to text.

Consider this example:

```java
StringBuilder sb = new StringBuilder();

for (int i = 1; i <= 5; i++) {
    sb.append(i);
}

System.out.println(sb);
```

**Output:**

```text
12345
```

Instead of repeatedly creating new String objects through concatenation, StringBuilder modifies its existing character sequence.

For repeated String modifications, StringBuilder is generally more efficient than repeated String concatenation.

## 19. Important Points to Remember

1. StringBuilder is a mutable sequence of characters.
2. It belongs to the `java.lang` package.
3. It does not need an explicit import statement.
4. `append()` adds content at the end.
5. `insert()` adds content at a specified position.
6. `replace()` replaces characters in a range.
7. `delete()` removes characters in a range.
8. `deleteCharAt()` removes one character.
9. `reverse()` reverses the character sequence.
10. `length()` returns the number of characters.
11. `capacity()` returns the current storage capacity.
12. `setCharAt()` modifies a character at a specified index.
13. `toString()` converts StringBuilder into a String.
14. StringBuilder is not synchronized and is not designed for unsynchronized shared modifications across multiple threads.

## 20. Conclusion

StringBuilder is an important Java class used for modifying text efficiently.

Unlike String, StringBuilder is mutable, so its contents can be changed without creating a new object for every modification.

Methods such as `append()`, `insert()`, `replace()`, `delete()`, and `reverse()` make it useful for text manipulation and programming problems.

## Previous Topic

[14 - String Arrays](14-String-Arrays.md)

## Next Topic

[16 - StringBuffer](16-StringBuffer.md)
