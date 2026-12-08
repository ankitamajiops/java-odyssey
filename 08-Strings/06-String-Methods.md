# String Methods in Java

## 1. Introduction to String Methods

Java provides many built-in methods in the `String` class to perform operations on Strings.

These methods help us:

- Find the length of a String.
- Convert uppercase letters to lowercase and vice versa.
- Remove unwanted spaces.
- Replace characters or words.
- Check whether a String contains specific text.
- Check how a String starts or ends.
- Extract parts of a String.

String methods are useful because they allow us to perform common operations without writing everything from scratch.

**Syntax:**

```java
stringName.methodName();
```

Some methods also accept arguments:

```java
stringName.methodName(argument);
```

---

## 2. toUpperCase()

The `toUpperCase()` method converts all lowercase letters in a String to uppercase.

### Syntax

```java
stringName.toUpperCase();
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "hello java";

        String result = str.toUpperCase();

        System.out.println(result);
    }
}
```

**Output:**

```text
HELLO JAVA
```

**Explanation:**

- The original String is `"hello java"`.
- `toUpperCase()` returns a new String with uppercase letters.
- The result is stored in `result`.

---

## 3. toLowerCase()

The `toLowerCase()` method converts uppercase letters in a String to lowercase.

### Syntax

```java
stringName.toLowerCase();
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "HELLO JAVA";

        String result = str.toLowerCase();

        System.out.println(result);
    }
}
```

**Output:**

```text
hello java
```

---

## 4. trim()

The `trim()` method removes leading and trailing characters whose values are less than or equal to the space character U+0020.

It does not remove spaces between words.

### Syntax

```java
stringName.trim();
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "   Hello Java   ";

        String result = str.trim();

        System.out.println(result);
    }
}
```

**Output:**

```text
Hello Java
```

**Explanation:**

- Spaces before `Hello` are removed.
- Spaces after `Java` are removed.
- The space between the two words remains.

---

## 5. strip()

The `strip()` method removes leading and trailing whitespace based on Java's Unicode whitespace rules.

It was introduced in Java 11.

### Syntax

```java
stringName.strip();
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "   Hello Java   ";

        System.out.println(str.strip());
    }
}
```

**Output:**

```text
Hello Java
```

### Difference Between trim() and strip()

| Feature | trim() | strip() |
|---|---|---|
| Introduced | Early Java versions | Java 11 |
| Whitespace handling | Removes characters up to U+0020 | Uses Unicode whitespace rules |
| Unicode whitespace | Limited | Better support |

---

## 6. replace()

The `replace()` method replaces occurrences of a character or a sequence of characters with another character or sequence.

### Syntax

```java
stringName.replace(oldValue, newValue);
```

### Example 1: Replacing Characters

```java
public class Main {
    public static void main(String[] args) {

        String str = "banana";

        String result = str.replace('a', 'o');

        System.out.println(result);
    }
}
```

**Output:**

```text
bonono
```

### Example 2: Replacing Words

```java
public class Main {
    public static void main(String[] args) {

        String str = "I like Python";

        String result = str.replace("Python", "Java");

        System.out.println(result);
    }
}
```

**Output:**

```text
I like Java
```

---

## 7. contains()

The `contains()` method checks whether a String contains a particular sequence of characters.

It returns a boolean value.

### Syntax

```java
stringName.contains(sequence);
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java Programming";

        System.out.println(str.contains("Java"));
        System.out.println(str.contains("Python"));
    }
}
```

**Output:**

```text
true
false
```

**Explanation:**

- `"Java"` exists in the String, so the result is `true`.
- `"Python"` does not exist, so the result is `false`.

The method is case-sensitive.

---

## 8. startsWith()

The `startsWith()` method checks whether a String begins with a specified prefix.

### Syntax

```java
stringName.startsWith(prefix);
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java Programming";

        System.out.println(str.startsWith("Java"));
        System.out.println(str.startsWith("Python"));
    }
}
```

**Output:**

```text
true
false
```

---

## 9. endsWith()

The `endsWith()` method checks whether a String ends with a specified suffix.

### Syntax

```java
stringName.endsWith(suffix);
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String file = "notes.pdf";

        System.out.println(file.endsWith(".pdf"));
        System.out.println(file.endsWith(".txt"));
    }
}
```

**Output:**

```text
true
false
```

---

## 10. isEmpty()

The `isEmpty()` method checks whether a String has zero characters.

It returns `true` if the length is zero; otherwise, it returns `false`.

### Syntax

```java
stringName.isEmpty();
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String s1 = "";
        String s2 = "Java";

        System.out.println(s1.isEmpty());
        System.out.println(s2.isEmpty());
    }
}
```

**Output:**

```text
true
false
```

**Important:** A String containing only spaces is not empty.

```java
String str = "   ";

System.out.println(str.isEmpty());
```

**Output:**

```text
false
```

---

## 11. isBlank()

The `isBlank()` method checks whether a String is empty or contains only whitespace characters as defined by Java's `Character.isWhitespace()` method.

It was introduced in Java 11.

### Syntax

```java
stringName.isBlank();
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String s1 = "";
        String s2 = "   ";
        String s3 = "Java";

        System.out.println(s1.isBlank());
        System.out.println(s2.isBlank());
        System.out.println(s3.isBlank());
    }
}
```

**Output:**

```text
true
true
false
```

### Difference Between isEmpty() and isBlank()

| Feature | isEmpty() | isBlank() |
|---|---|---|
| Checks | Zero-length String | Empty or whitespace-only String |
| Spaces | Returns false | Returns true |
| Introduced | Java 6 | Java 11 |

---

## 12. repeat()

The `repeat()` method repeats a String a specified number of times.

It was introduced in Java 11.

### Syntax

```java
stringName.repeat(count);
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java ";

        System.out.println(str.repeat(3));
    }
}
```

**Output:**

```text
Java Java Java
```

**Explanation:**

The String `"Java "` is repeated three times.

A count of zero returns an empty String. A negative count causes an `IllegalArgumentException`.

---

## 13. toCharArray()

The `toCharArray()` method converts a String into a character array.

### Syntax

```java
stringName.toCharArray();
```

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        String str = "Java";

        char[] arr = str.toCharArray();

        System.out.println(Arrays.toString(arr));
    }
}
```

**Output:**

```text
[J, a, v, a]
```

**Explanation:**

The String `"Java"` is converted into a character array containing four characters.

---

## 14. valueOf()

The `String.valueOf()` method converts different types of values into their String representation.

It is a static method of the String class.

### Syntax

```java
String.valueOf(value);
```

### Example 1: Converting an Integer

```java
public class Main {
    public static void main(String[] args) {

        int num = 100;

        String str = String.valueOf(num);

        System.out.println(str);
    }
}
```

**Output:**

```text
100
```

### Example 2: Converting a Boolean

```java
public class Main {
    public static void main(String[] args) {

        boolean result = true;

        String str = String.valueOf(result);

        System.out.println(str);
    }
}
```

**Output:**

```text
true
```

---

## 15. format()

The `String.format()` method creates a formatted String using format specifiers.

### Syntax

```java
String.format(format, arguments);
```

### Common Format Specifiers

| Specifier | Meaning |
|---|---|
| `%s` | String |
| `%d` | Integer |
| `%f` | Floating-point number |
| `%c` | Character |
| `%b` | Boolean |

### Example

```java
public class Main {
    public static void main(String[] args) {

        String name = "Ankita";
        int age = 18;
        double marks = 95.5;

        String result = String.format(
            "Name: %s, Age: %d, Marks: %.1f",
            name, age, marks
        );

        System.out.println(result);
    }
}
```

**Output:**

```text
Name: Ankita, Age: 18, Marks: 95.5
```

**Explanation:**

- `%s` is replaced by the String value.
- `%d` is replaced by the integer value.
- `%.1f` displays the floating-point value with one digit after the decimal point.

---

## 16. Quick Reference Table

| Method | Purpose | Return Type |
|---|---|---|
| `toUpperCase()` | Converts to uppercase | String |
| `toLowerCase()` | Converts to lowercase | String |
| `trim()` | Removes leading and trailing characters up to U+0020 | String |
| `strip()` | Removes leading and trailing Unicode whitespace | String |
| `replace()` | Replaces characters or text | String |
| `contains()` | Checks whether text exists | boolean |
| `startsWith()` | Checks the beginning | boolean |
| `endsWith()` | Checks the ending | boolean |
| `isEmpty()` | Checks zero length | boolean |
| `isBlank()` | Checks empty or whitespace-only content | boolean |
| `repeat()` | Repeats a String | String |
| `toCharArray()` | Converts to a character array | char[] |
| `valueOf()` | Converts a value to String representation | String |
| `format()` | Creates a formatted String | String |

---

## 17. Important Points to Remember

1. String methods are used to perform common operations on text.
2. Strings are immutable, so methods that produce modified text return a String result.
3. Use `toUpperCase()` and `toLowerCase()` for case conversion.
4. Use `trim()` or `strip()` to remove leading and trailing whitespace according to their rules.
5. Use `contains()` to check whether text exists inside a String.
6. Use `startsWith()` and `endsWith()` to check prefixes and suffixes.
7. Use `isEmpty()` and `isBlank()` to check empty or whitespace-only Strings.
8. Use `toCharArray()` when you need to work with individual characters.
9. `String.valueOf()` converts values into String representations.
10. `String.format()` helps create formatted text.

---

## 18. Common Mistakes

### Mistake 1: Forgetting to Store the Returned String

```java
String str = "java";

str.toUpperCase();

System.out.println(str);
```

**Output:**

```text
java
```

**Correction:**

```java
str = str.toUpperCase();

System.out.println(str);
```

**Output:**

```text
JAVA
```

### Mistake 2: Confusing isEmpty() and isBlank()

```java
String str = "   ";

System.out.println(str.isEmpty());
System.out.println(str.isBlank());
```

**Output:**

```text
false
true
```

### Mistake 3: Expecting contains() to Ignore Case

```java
String str = "Java Programming";

System.out.println(str.contains("java"));
```

**Output:**

```text
false
```

The `contains()` method is case-sensitive.

---

## 19. Summary

Java provides many built-in String methods that make text processing easier.

In this guide, we learned how to:

- Convert Strings to uppercase and lowercase.
- Remove leading and trailing whitespace.
- Replace characters and words.
- Search for specific text.
- Check prefixes and suffixes.
- Check whether a String is empty or blank.
- Repeat and convert Strings.
- Format text using `String.format()`.

These methods are frequently used in Java programs and problem-solving.

---

## Navigation

- Previous: [String Comparison](./05-String-Comparison.md)
- Next: [Substring](./07-Substring.md)

**Back to:** [Strings - README](./README.md)
