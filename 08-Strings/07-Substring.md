# Substring in Java

## 1. Introduction to Substring

A substring is a part of an existing String.

Java provides the `substring()` method to extract a portion of a String.

For example, consider the String:

```java
String str = "Programming";
```

Some possible substrings are:

- `"Pro"`
- `"gram"`
- `"ming"`
- `"Programming"`

The `substring()` method is commonly used when we need to extract specific characters or words from a String.

---

## 2. substring() Method

Java provides two overloaded versions of the `substring()` method.

1. `substring(beginIndex)`
2. `substring(beginIndex, endIndex)`

Both methods return a new String.

### Syntax 1: substring(beginIndex)

```java
stringName.substring(beginIndex);
```

This method returns the portion of the String starting from `beginIndex` and continuing until the end of the String.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Programming";

        String result = str.substring(3);

        System.out.println(result);
    }
}
```

**Output:**

```text
gramming
```

**Explanation:**

The String `"Programming"` has the following indexes:

| Character | P | r | o | g | r | a | m | m | i | n | g |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |

The expression:

```java
str.substring(3);
```

starts extracting characters from index `3` and continues to the end.

Therefore, the result is `"gramming"`.

---

## 3. substring(beginIndex, endIndex)

This method extracts characters starting from `beginIndex` and ending just before `endIndex`.

### Syntax

```java
stringName.substring(beginIndex, endIndex);
```

**Important:**

- `beginIndex` is included.
- `endIndex` is excluded.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Programming";

        String result = str.substring(0, 7);

        System.out.println(result);
    }
}
```

**Output:**

```text
Program
```

**Explanation:**

The method extracts characters from index `0` through index `6`.

Index `7` is not included.

Therefore, the result is `"Program"`.

### Another Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java Programming";

        System.out.println(str.substring(5, 16));
    }
}
```

**Output:**

```text
Programming
```

The extraction starts at index `5` and ends just before index `16`.

---

## 4. Understanding Substring Indexing

Consider:

```java
String str = "Computer";
```

Its indexes are:

| Character | C | o | m | p | u | t | e | r |
|---|---|---|---|---|---|---|---|---|
| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |

Examples:

| Expression | Result |
|---|---|
| `str.substring(0)` | `"Computer"` |
| `str.substring(3)` | `"puter"` |
| `str.substring(0, 3)` | `"Com"` |
| `str.substring(2, 5)` | `"mpu"` |
| `str.substring(4, 8)` | `"uter"` |

**Remember:** The ending index is always excluded in the two-argument version.

---

## 5. Extracting the First Few Characters

We can use `substring()` to extract the first few characters of a String.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Programming";

        String result = str.substring(0, 4);

        System.out.println(result);
    }
}
```

**Output:**

```text
Prog
```

The extraction starts at index `0` and ends before index `4`.

---

## 6. Extracting the Last Few Characters

We can use `length()` together with `substring()` to extract characters from the end.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Programming";

        String result = str.substring(str.length() - 3);

        System.out.println(result);
    }
}
```

**Output:**

```text
ing
```

**Explanation:**

- String length = 11
- Starting index = 11 - 3 = 8
- Extraction begins at index `8` and continues to the end.

Therefore, the result is `"ing"`.

---

## 7. Extracting a Word from a Sentence

The `substring()` method can also be used to extract words when their positions are known.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "I love Java Programming";

        String result = str.substring(7, 11);

        System.out.println(result);
    }
}
```

**Output:**

```text
Java
```

**Explanation:**

The word `"Java"` starts at index `7` and ends before index `11`.

---

## 8. Using substring() with User Input

We can also extract a portion of a String entered by the user.

### Example

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter a word: ");
        String str = sc.nextLine();

        System.out.print("Enter starting index: ");
        int start = sc.nextInt();

        System.out.print("Enter ending index: ");
        int end = sc.nextInt();

        if (start >= 0 && start <= end && end <= str.length()) {

            System.out.println("Substring: " + str.substring(start, end));

        } else {

            System.out.println("Invalid indexes");

        }

        sc.close();
    }
}
```

**Sample Input:**

```text
Enter a word: Programming
Enter starting index: 0
Enter ending index: 7
```

**Output:**

```text
Substring: Program
```

**Explanation:**

Before calling `substring()`, we check that:

- The starting index is not negative.
- The ending index is not smaller than the starting index.
- The ending index does not exceed the String length.

This prevents an invalid range from being used.

---

## 9. What Happens When Invalid Indexes Are Used?

The `substring()` method throws a `StringIndexOutOfBoundsException` when the supplied indexes are invalid.

### Example 1: Ending Index Too Large

```java
String str = "Java";

System.out.println(str.substring(0, 5));
```

**Result:**

```text
StringIndexOutOfBoundsException
```

The String length is `4`, so index `5` is not a valid ending boundary.

### Example 2: Negative Starting Index

```java
String str = "Java";

System.out.println(str.substring(-1));
```

**Result:**

```text
StringIndexOutOfBoundsException
```

A negative starting index is invalid.

### Example 3: Starting Index Greater Than Ending Index

```java
String str = "Java";

System.out.println(str.substring(3, 1));
```

**Result:**

```text
StringIndexOutOfBoundsException
```

The starting index cannot be greater than the ending index.

### Valid Index Rules

For a String of length `n`:

- `beginIndex` must be between `0` and `n`, inclusive.
- `endIndex` must be between `0` and `n`, inclusive.
- `beginIndex` must not be greater than `endIndex`.

---

## 10. Difference Between charAt() and substring()

Both methods are used to access parts of a String, but they return different types of values.

| Feature | charAt() | substring() |
|---|---|---|
| Purpose | Accesses one character | Extracts a portion of a String |
| Return type | `char` | `String` |
| Argument | One index | One or two indexes |
| Example | `str.charAt(2)` | `str.substring(0, 3)` |

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java";

        char ch = str.charAt(1);
        String part = str.substring(0, 3);

        System.out.println(ch);
        System.out.println(part);
    }
}
```

**Output:**

```text
a
Jav
```

---

## 11. Important Points to Remember

1. A substring is a portion of an existing String.
2. Java provides two versions of `substring()`.
3. `substring(beginIndex)` extracts from the given index to the end.
4. `substring(beginIndex, endIndex)` extracts from the beginning index up to, but not including, the ending index.
5. String indexing starts from `0`.
6. The ending index is excluded.
7. `substring()` returns a String.
8. Invalid indexes cause `StringIndexOutOfBoundsException`.
9. The original String remains unchanged because Strings are immutable.

---

## 12. Common Mistakes

### Mistake 1: Including the Ending Index

```java
String str = "Programming";

System.out.println(str.substring(0, 4));
```

**Output:**

```text
Prog
```

The ending index `4` is not included.

### Mistake 2: Using length() as an Invalid Boundary

```java
String str = "Java";

System.out.println(str.substring(0, str.length()));
```

This is actually valid because the ending boundary can equal the String length.

**Output:**

```text
Java
```

### Mistake 3: Forgetting to Check Indexes

Always ensure that the starting and ending indexes are within the valid range before calling `substring()` when indexes come from user input.

---

## 13. Summary

The `substring()` method is used to extract a portion of a String.

We learned:

- `substring(beginIndex)` extracts from a given index to the end.
- `substring(beginIndex, endIndex)` extracts a range of characters.
- The starting index is included.
- The ending index is excluded.
- `length()` can help calculate positions from the end.
- Invalid index ranges cause an exception.

The `substring()` method is useful in text processing, searching, and many String-based programming problems.

---

## Navigation

- Previous: [String Methods](./06-String-Methods.md)
- Next: [String Concatenation](./08-String-Concatenation.md)

**Back to:** [Strings - README](./README.md)
