# String Comparison in Java

## 1. Introduction to String Comparison

String comparison means checking whether two Strings are equal or determining how they differ.

Java provides several methods and operators for comparing Strings.

The most commonly used ones are:

1. `==` Operator
2. `equals()` Method
3. `equalsIgnoreCase()` Method
4. `compareTo()` Method
5. `compareToIgnoreCase()` Method

Understanding the difference between these is important because comparing String references is not the same as comparing String content.

---

## 2. Comparing Strings Using == Operator

The `==` operator checks whether two reference variables refer to the same object in memory.

It does not directly compare the actual contents of two Strings.

### Example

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

**Explanation:**

Both Strings are literals with the same content.

Java can reuse the same String object from the String Pool. Therefore, both references point to the same object, and `==` returns `true`.

### Another Example

```java
public class Main {
    public static void main(String[] args) {

        String s1 = new String("Java");
        String s2 = new String("Java");

        System.out.println(s1 == s2);
    }
}
```

**Output:**

```text
false
```

**Explanation:**

- `new String("Java")` creates a new String object.
- Each statement creates a separate object.
- Both objects contain the same text, but they are different objects.
- Therefore, `==` returns `false`.

---

## 3. Comparing Strings Using equals()

The `equals()` method compares the actual content of two Strings.

It returns:

- `true` if both Strings contain the same sequence of characters.
- `false` if their contents are different.

### Syntax

```java
string1.equals(string2);
```

### Example 1: Equal Strings

```java
public class Main {
    public static void main(String[] args) {

        String s1 = "Java";
        String s2 = new String("Java");

        System.out.println(s1.equals(s2));
    }
}
```

**Output:**

```text
true
```

**Explanation:**

Although the two variables refer to different objects, their contents are identical.

Therefore, `equals()` returns `true`.

### Example 2: Different Strings

```java
public class Main {
    public static void main(String[] args) {

        String s1 = "Java";
        String s2 = "Python";

        System.out.println(s1.equals(s2));
    }
}
```

**Output:**

```text
false
```

The contents are different, so the method returns `false`.

---

## 4. Comparing Strings Using equalsIgnoreCase()

The `equalsIgnoreCase()` method compares two Strings without considering differences between uppercase and lowercase letters.

### Syntax

```java
string1.equalsIgnoreCase(string2);
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String s1 = "Java";
        String s2 = "JAVA";

        System.out.println(s1.equals(s2));
        System.out.println(s1.equalsIgnoreCase(s2));
    }
}
```

**Output:**

```text
false
true
```

**Explanation:**

- `equals()` considers uppercase and lowercase differences.
- `equalsIgnoreCase()` ignores those differences for comparison.

### Another Example

```java
public class Main {
    public static void main(String[] args) {

        String s1 = "hello";
        String s2 = "HELLO";
        String s3 = "Hello";

        System.out.println(s1.equalsIgnoreCase(s2));
        System.out.println(s1.equalsIgnoreCase(s3));
    }
}
```

**Output:**

```text
true
true
```

---

## 5. Comparing Strings Using compareTo()

The `compareTo()` method compares two Strings lexicographically.

Lexicographical comparison means comparing Strings based on the Unicode values of their characters, from left to right.

### Syntax

```java
string1.compareTo(string2);
```

### Return Values

| Return value | Meaning |
|---|---|
| `0` | Both Strings are equal |
| Negative value | First String comes before the second |
| Positive value | First String comes after the second |

The method returns an integer. The exact non-zero value depends on the first differing characters or the String lengths when one String is a prefix of the other.

### Example 1: Equal Strings

```java
public class Main {
    public static void main(String[] args) {

        String s1 = "Java";
        String s2 = "Java";

        System.out.println(s1.compareTo(s2));
    }
}
```

**Output:**

```text
0
```

Both Strings are equal, so the result is `0`.

### Example 2: First String Comes Before the Second

```java
public class Main {
    public static void main(String[] args) {

        String s1 = "Apple";
        String s2 = "Banana";

        System.out.println(s1.compareTo(s2));
    }
}
```

**Output:**

```text
-1
```

The first differing characters are `A` and `B`.

Their Unicode values are 65 and 66.

Therefore:

`65 - 66 = -1`

### Example 3: First String Comes After the Second

```java
public class Main {
    public static void main(String[] args) {

        String s1 = "Banana";
        String s2 = "Apple";

        System.out.println(s1.compareTo(s2));
    }
}
```

**Output:**

```text
1
```

The first differing characters are `B` and `A`.

Their Unicode values are 66 and 65.

Therefore:

`66 - 65 = 1`

### Example 4: Comparing Strings with Different Lengths

```java
public class Main {
    public static void main(String[] args) {

        String s1 = "Java";
        String s2 = "Java Programming";

        System.out.println(s1.compareTo(s2));
    }
}
```

**Output:**

```text
-12
```

**Explanation:**

The first String is a prefix of the second.

When all characters in the shorter String match, the comparison uses the difference in lengths:

`4 - 16 = -12`

---

## 6. Comparing Strings Using compareToIgnoreCase()

The `compareToIgnoreCase()` method compares two Strings lexicographically without considering uppercase and lowercase differences.

### Syntax

```java
string1.compareToIgnoreCase(string2);
```

### Return Values

- `0` means the Strings are equal ignoring case.
- A negative value means the first String comes before the second.
- A positive value means the first String comes after the second.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String s1 = "java";
        String s2 = "JAVA";

        System.out.println(s1.compareTo(s2));
        System.out.println(s1.compareToIgnoreCase(s2));
    }
}
```

**Output:**

```text
32
0
```

**Explanation:**

- `compareTo()` considers the case difference.
- `compareToIgnoreCase()` ignores that difference.
- Therefore, the second comparison returns `0`.

---

## 7. Difference Between == and equals()

This is one of the most important differences in Java String comparison.

| Feature | `==` | `equals()` |
|---|---|---|
| Purpose | Compares references | Compares String contents |
| Checks | Same object reference | Same character sequence |
| Return type | `boolean` | `boolean` |
| Common use | Reference comparison | Content comparison |

### Example

```java
public class Main {
    public static void main(String[] args) {

        String s1 = new String("Java");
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

**Remember:**

Use `equals()` when you want to check whether two Strings contain the same text.

---

## 8. Difference Between String Comparison Methods

| Method | Purpose | Case-sensitive? |
|---|---|---|
| `==` | Compares references | Not a content comparison |
| `equals()` | Compares content | Yes |
| `equalsIgnoreCase()` | Compares content | No |
| `compareTo()` | Lexicographical comparison | Yes |
| `compareToIgnoreCase()` | Lexicographical comparison | No |

---

## 9. Comparing Strings Using User Input

We can also compare Strings entered by the user using the `Scanner` class.

### Example

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter first word: ");
        String s1 = sc.nextLine();

        System.out.print("Enter second word: ");
        String s2 = sc.nextLine();

        if (s1.equals(s2)) {
            System.out.println("Both Strings are equal");
        } else {
            System.out.println("Strings are different");
        }

        sc.close();
    }
}
```

**Sample Input:**

```text
Java
Java
```

**Output:**

```text
Enter first word: Java
Enter second word: Java
Both Strings are equal
```

---

## 10. Important Points to Remember

1. `==` compares object references, not String content.
2. `equals()` compares the actual content of Strings.
3. `equalsIgnoreCase()` ignores uppercase and lowercase differences.
4. `compareTo()` performs lexicographical comparison.
5. `compareToIgnoreCase()` performs lexicographical comparison without case sensitivity.
6. A zero result from `compareTo()` means the Strings are equal.
7. A negative or positive result indicates their lexicographical order.
8. Prefer `equals()` for ordinary String content comparison.

---

## 11. Common Mistakes

### Mistake 1: Using == to Compare String Content

```java
String s1 = new String("Java");
String s2 = new String("Java");

System.out.println(s1 == s2);
```

**Output:**

```text
false
```

**Correction:**

```java
System.out.println(s1.equals(s2));
```

**Output:**

```text
true
```

### Mistake 2: Forgetting Case Sensitivity

```java
String s1 = "Java";
String s2 = "JAVA";

System.out.println(s1.equals(s2));
```

**Output:**

```text
false
```

Use `equalsIgnoreCase()` if case differences should be ignored.

### Mistake 3: Assuming compareTo() Returns Only -1, 0, or 1

The method can return other negative or positive integers too.

Always check whether the result is less than zero, equal to zero, or greater than zero.

---

## 12. Summary

String comparison is used to check whether two Strings are equal or to determine their lexicographical order.

- Use `==` to compare references.
- Use `equals()` to compare String content.
- Use `equalsIgnoreCase()` for case-insensitive content comparison.
- Use `compareTo()` for case-sensitive lexicographical comparison.
- Use `compareToIgnoreCase()` for case-insensitive lexicographical comparison.

---

## Navigation

- Previous: [String Length and charAt()](./04-String-Length-and-charAt.md)
- Next: [String Methods](./06-String-Methods.md)

**Back to:** [Strings - README](./README.md)
