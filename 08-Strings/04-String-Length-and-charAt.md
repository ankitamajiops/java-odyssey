# String Length and charAt() in Java

## 1. Introduction

Java provides several built-in methods to work with Strings.

Two important methods are:

1. `length()` – Returns the number of characters in a String.
2. `charAt()` – Returns the character at a specified index.

Both methods are commonly used when working with Strings and solving programming problems.

---

## 2. length() Method

The `length()` method returns the total number of characters present in a String.

### Syntax

```java
stringName.length();
```

### Example 1: Finding String Length

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java";

        int len = str.length();

        System.out.println("Length: " + len);
    }
}
```

**Output:**

```text
Length: 4
```

**Explanation:**

The String `"Java"` contains four characters:

- J
- a
- v
- a

Therefore, `length()` returns `4`.

### Example 2: Length Including Spaces

```java
public class Main {
    public static void main(String[] args) {

        String str = "Hello World";

        System.out.println(str.length());
    }
}
```

**Output:**

```text
11
```

**Explanation:**

The `length()` method also counts spaces.

`"Hello World"` contains:

- 5 letters in `Hello`
- 1 space
- 5 letters in `World`

Total = 11 characters.

### Example 3: Empty String Length

```java
public class Main {
    public static void main(String[] args) {

        String str = "";

        System.out.println(str.length());
    }
}
```

**Output:**

```text
0
```

An empty String contains zero characters.

---

## 3. charAt() Method

The `charAt()` method returns the character present at a particular index in a String.

### Syntax

```java
stringName.charAt(index);
```

Here, `index` represents the position of the character.

### Important: String Indexing

In Java, String indexing starts from `0`, not `1`.

For example:

```java
String str = "Java";
```

| Character | J | a | v | a |
|---|---|---|---|---|
| Index | 0 | 1 | 2 | 3 |

Therefore:

- `str.charAt(0)` returns `'J'`.
- `str.charAt(1)` returns `'a'`.
- `str.charAt(2)` returns `'v'`.
- `str.charAt(3)` returns `'a'`.

### Example 1: Accessing a Character

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java";

        System.out.println(str.charAt(0));
        System.out.println(str.charAt(1));
        System.out.println(str.charAt(2));
        System.out.println(str.charAt(3));
    }
}
```

**Output:**

```text
J
a
v
a
```

### Example 2: Storing a Character

The return type of `charAt()` is `char`.

```java
public class Main {
    public static void main(String[] args) {

        String str = "Programming";

        char ch = str.charAt(0);

        System.out.println("Character: " + ch);
    }
}
```

**Output:**

```text
Character: P
```

---

## 4. Using length() and charAt() Together

We can use both methods together to access characters in a String.

### Example: Printing Every Character

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java";

        for (int i = 0; i < str.length(); i++) {

            System.out.println(str.charAt(i));
        }
    }
}
```

**Output:**

```text
J
a
v
a
```

**Explanation:**

1. `str.length()` returns `4`.
2. The loop starts with `i = 0`.
3. `charAt(i)` accesses the character at the current index.
4. The loop continues while `i < 4`.
5. Each character is printed separately.

---

## 5. Accessing the First and Last Character

We can use `charAt()` and `length()` to access the first and last characters of a String.

### First Character

```java
String str = "Java";

System.out.println(str.charAt(0));
```

**Output:**

```text
J
```

The first character is always at index `0` for a non-empty String.

### Last Character

```java
String str = "Java";

System.out.println(str.charAt(str.length() - 1));
```

**Output:**

```text
a
```

**Explanation:**

- String length = 4
- Last index = 4 - 1 = 3
- `charAt(3)` returns `'a'`.

### Complete Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "Programming";

        char first = str.charAt(0);
        char last = str.charAt(str.length() - 1);

        System.out.println("First Character: " + first);
        System.out.println("Last Character: " + last);
    }
}
```

**Output:**

```text
First Character: P
Last Character: g
```

---

## 6. What Happens When an Invalid Index Is Used?

The valid index range of a String is:

```text
0 to length() - 1
```

If we try to access an index outside this range, Java throws a `StringIndexOutOfBoundsException`.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java";

        System.out.println(str.charAt(4));
    }
}
```

**Result:**

```text
StringIndexOutOfBoundsException
```

**Explanation:**

The valid indexes of `"Java"` are `0`, `1`, `2`, and `3`.

Index `4` does not exist.

### Correct Approach

Check the index before accessing a character.

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java";

        int index = 3;

        if (index >= 0 && index < str.length()) {
            System.out.println(str.charAt(index));
        } else {
            System.out.println("Invalid index");
        }
    }
}
```

**Output:**

```text
a
```

---

## 7. Difference Between length() and charAt()

| Feature | length() | charAt() |
|---|---|---|
| Purpose | Returns String length | Returns character at an index |
| Return type | `int` | `char` |
| Argument | No argument | Takes an index |
| Example | `str.length()` | `str.charAt(0)` |

**Remember:**

- `length()` is a method used with Strings.
- `charAt()` is used to access individual characters.
- For arrays, Java uses the `length` property without parentheses.

---

## 8. Important Points to Remember

1. String indexing starts from `0`.
2. `length()` returns the total number of characters.
3. Spaces are also counted by `length()`.
4. `charAt()` returns a character of type `char`.
5. The last valid index is `length() - 1`.
6. An invalid index causes `StringIndexOutOfBoundsException`.
7. An empty String has a length of `0`, so it has no valid character index.

---

## 9. Common Mistakes

### Mistake 1: Starting the Index from 1

```java
String str = "Java";

System.out.println(str.charAt(1));
```

**Output:**

```text
a
```

The first character is at index `0`, not index `1`.

### Mistake 2: Using length() as the Last Index

```java
String str = "Java";

System.out.println(str.charAt(str.length()));
```

This causes `StringIndexOutOfBoundsException`.

**Correction:**

```java
System.out.println(str.charAt(str.length() - 1));
```

### Mistake 3: Confusing String length() with Array length

For Strings:

```java
str.length();
```

For arrays:

```java
arr.length;
```

---

## 10. Summary

- `length()` returns the total number of characters in a String.
- `charAt()` returns a character at a specified index.
- String indexes start from `0`.
- The last valid index is `length() - 1`.
- Always ensure that an index is within the valid range before using `charAt()`.

---

## Navigation

- Previous: [String Immutability](./03-String-Immutability.md)
- Next: [String Comparison](./05-String-Comparison.md)

**Back to:** [Strings - README](./README.md)
