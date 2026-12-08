# String Searching in Java

## 1. Introduction

String searching means finding a particular character, word, or sequence of characters inside a String.

Java provides several built-in methods to search for characters and words.

For example:

```java
String text = "Java is easy to learn";
```

We can search for:
- A particular character, such as `'a'`
- A word, such as `"easy"`
- A sequence of characters, such as `"learn"`

The commonly used String searching methods are:

- `indexOf()`
- `lastIndexOf()`
- `contains()`
- `startsWith()`
- `endsWith()`
- `matches()`

## 2. indexOf() Method

The `indexOf()` method returns the index of the first occurrence of a specified character or String.

If the character or String is not found, it returns `-1`.

### Syntax

```java
string.indexOf(character);
string.indexOf(String);
```

### Example 1: Searching for a character

```java
public class Main {
    public static void main(String[] args) {

        String text = "Programming";

        int result = text.indexOf('g');

        System.out.println(result);
    }
}
```

**Output:**

```text
3
```

**Explanation:**

- Java String indexing starts from `0`.
- The first occurrence of `'g'` is at index `3`.
- Therefore, `indexOf()` returns `3`.

### Example 2: Searching for a word

```java
public class Main {
    public static void main(String[] args) {

        String text = "Java is easy to learn";

        int result = text.indexOf("easy");

        System.out.println(result);
    }
}
```

**Output:**

```text
8
```

The word `"easy"` starts at index `8`.

## 3. indexOf() with fromIndex

Java also provides an overloaded version of `indexOf()` that allows searching from a particular index.

### Syntax

```java
string.indexOf(character, fromIndex);
string.indexOf(String, fromIndex);
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String text = "banana";

        System.out.println(text.indexOf('a'));
        System.out.println(text.indexOf('a', 2));
    }
}
```

**Output:**

```text
1
3
```

**Explanation:**

- The first search starts from index `0`, so the first `'a'` is found at index `1`.
- The second search starts from index `2`, so the next `'a'` is found at index `3`.

This is useful when searching for repeated characters or words.

## 4. lastIndexOf() Method

The `lastIndexOf()` method returns the index of the last occurrence of a specified character or String.

If the character or String is not found, it returns `-1`.

### Syntax

```java
string.lastIndexOf(character);
string.lastIndexOf(String);
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String text = "banana";

        System.out.println(text.lastIndexOf('a'));
        System.out.println(text.lastIndexOf("na"));
    }
}
```

**Output:**

```text
5
4
```

**Explanation:**

- The last occurrence of `'a'` is at index `5`.
- The last occurrence of `"na"` starts at index `4`.

## 5. lastIndexOf() with fromIndex

The overloaded `lastIndexOf()` method allows searching backwards, starting from a specified index.

### Syntax

```java
string.lastIndexOf(character, fromIndex);
string.lastIndexOf(String, fromIndex);
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String text = "banana";

        System.out.println(text.lastIndexOf('a', 3));
    }
}
```

**Output:**

```text
3
```

**Explanation:**

The search considers occurrences at or before index `3`. The last matching `'a'` in that range is at index `3`.

## 6. contains() Method

The `contains()` method checks whether a String contains a specified sequence of characters.

It returns:
- `true` if the sequence is found.
- `false` if the sequence is not found.

### Syntax

```java
string.contains("sequence");
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String text = "Java Programming";

        System.out.println(text.contains("Java"));
        System.out.println(text.contains("Python"));
    }
}
```

**Output:**

```text
true
false
```

**Explanation:**

- `"Java"` is present in the String.
- `"Python"` is not present.
- Therefore, the method returns `true` and `false`, respectively.

Unlike `indexOf()`, `contains()` does not return the position of the matching text.

## 7. startsWith() Method

The `startsWith()` method checks whether a String begins with a specified prefix.

It returns a boolean value.

### Syntax

```java
string.startsWith("prefix");
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String text = "Java Programming";

        System.out.println(text.startsWith("Java"));
        System.out.println(text.startsWith("Python"));
    }
}
```

**Output:**

```text
true
false
```

The String starts with `"Java"`, but it does not start with `"Python"`.

## 8. endsWith() Method

The `endsWith()` method checks whether a String ends with a specified suffix.

### Syntax

```java
string.endsWith("suffix");
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String text = "Java Programming";

        System.out.println(text.endsWith("Programming"));
        System.out.println(text.endsWith("Java"));
    }
}
```

**Output:**

```text
true
false
```

The String ends with `"Programming"`, not `"Java"`.

## 9. matches() Method

The `matches()` method checks whether the entire String matches a specified regular expression (regex).

It returns `true` if the complete String matches the pattern; otherwise, it returns `false`.

### Syntax

```java
string.matches("regex");
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String text = "Java123";

        System.out.println(text.matches("[A-Za-z]+[0-9]+"));
        System.out.println(text.matches("[0-9]+"));
    }
}
```

**Output:**

```text
true
false
```

**Explanation:**

- `[A-Za-z]+` matches one or more letters.
- `[0-9]+` matches one or more digits.
- `"Java123"` matches the complete pattern.
- It does not consist only of digits.

**Important:** `matches()` checks the entire String against the regular expression. It is not the same as searching for a smaller substring.

## 10. Case Sensitivity in String Searching

Java String searching methods are generally case-sensitive.

This means uppercase and lowercase characters are treated differently.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String text = "Java Programming";

        System.out.println(text.indexOf("java"));
        System.out.println(text.contains("JAVA"));
        System.out.println(text.startsWith("java"));
    }
}
```

**Output:**

```text
-1
false
false
```

**Explanation:**

The original String contains `"Java"` with an uppercase `J`.

Searching for `"java"` or `"JAVA"` does not produce a match because the letter cases are different.

If you need case-insensitive searching, you can convert both Strings to the same case using `toLowerCase()` or `toUpperCase()` before comparing.

## 11. Difference Between String Searching Methods

| Method | Purpose | Return Type |
|---|---|---|
| `indexOf()` | Finds the first occurrence | `int` |
| `lastIndexOf()` | Finds the last occurrence | `int` |
| `contains()` | Checks whether text exists | `boolean` |
| `startsWith()` | Checks the beginning | `boolean` |
| `endsWith()` | Checks the ending | `boolean` |
| `matches()` | Checks the entire String against a regex | `boolean` |

## 12. Important Points to Remember

1. String indexing starts from `0`.
2. `indexOf()` returns the first matching position.
3. `lastIndexOf()` returns the last matching position.
4. Both `indexOf()` and `lastIndexOf()` return `-1` when no match is found.
5. `contains()` returns only `true` or `false`.
6. `startsWith()` checks the beginning of a String.
7. `endsWith()` checks the ending of a String.
8. `matches()` checks the entire String against a regular expression.
9. String searching methods are case-sensitive.
10. Strings are immutable, so searching does not modify the original String.

## 13. Conclusion

String searching is an important part of Java programming.

Methods such as `indexOf()`, `lastIndexOf()`, and `contains()` help locate characters and words inside Strings. Other methods such as `startsWith()` and `endsWith()` help check specific positions.

These methods are useful in text processing, input validation, searching applications, and many programming problems.

## Previous Topic

[08 - String Concatenation](08-String-Concatenation.md)

## Next Topic

[10 - String Conversion](10-String-Conversion.md)
