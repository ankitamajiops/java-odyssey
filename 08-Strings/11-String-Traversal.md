# String Traversal in Java

## 1. Introduction

String traversal means visiting each character of a String one by one.

It is commonly used when we need to:

- Print every character of a String.
- Count the number of vowels and consonants.
- Find a particular character.
- Calculate the frequency of characters.
- Reverse a String.
- Check whether a String is a palindrome.

For example:

```java
String text = "JAVA";
```

Traversing this String means accessing:

```text
J
A
V
A
```

Java provides different ways to traverse a String.

## 2. Traversing a String Using a for Loop

A traditional `for` loop is one of the most common ways to traverse a String.

We use:
- `length()` to get the number of characters.
- `charAt()` to access a character at a particular index.

### Syntax

```java
for (int i = 0; i < str.length(); i++) {
    System.out.println(str.charAt(i));
}
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "JAVA";

        for (int i = 0; i < str.length(); i++) {
            System.out.println(str.charAt(i));
        }
    }
}
```

**Output:**

```text
J
A
V
A
```

**Explanation:**

1. Initially, `i = 0`.
2. `charAt(i)` accesses the character at the current index.
3. The loop continues while `i` is smaller than the String length.
4. After every iteration, `i` increases by `1`.
5. The loop stops when all characters have been visited.

## 3. Traversing a String Using an Enhanced for Loop

Java's enhanced `for` loop cannot directly iterate over a String because a String is not an array or an Iterable collection.

However, we can first convert the String into a character array using `toCharArray()`.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "JAVA";

        for (char ch : str.toCharArray()) {
            System.out.println(ch);
        }
    }
}
```

**Output:**

```text
J
A
V
A
```

**Explanation:**

- `toCharArray()` converts the String into a character array.
- The enhanced `for` loop visits each character.
- The variable `ch` stores the current character.

## 4. Traversing a String Using a while Loop

We can also use a `while` loop to access each character of a String.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "JAVA";

        int i = 0;

        while (i < str.length()) {
            System.out.println(str.charAt(i));
            i++;
        }
    }
}
```

**Output:**

```text
J
A
V
A
```

**Explanation:**

- We initialize `i` to `0`.
- The loop runs while `i` is smaller than the String length.
- `charAt(i)` accesses the current character.
- `i++` moves to the next index.

## 5. Traversing a String in Reverse Order

We can traverse a String from the last character to the first character.

For this, initialize the loop variable with `str.length() - 1` and decrease it after each iteration.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "JAVA";

        for (int i = str.length() - 1; i >= 0; i--) {
            System.out.println(str.charAt(i));
        }
    }
}
```

**Output:**

```text
A
V
A
J
```

**Explanation:**

- The last valid index is `length() - 1`.
- We start from that index.
- `i--` decreases the index after every iteration.
- The loop stops when `i` becomes smaller than `0`.

## 6. Traversing a String Using a for Loop to Print on One Line

Instead of printing every character on a separate line, we can use `print()`.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "PROGRAMMING";

        for (int i = 0; i < str.length(); i++) {
            System.out.print(str.charAt(i) + " ");
        }
    }
}
```

**Output:**

```text
P R O G R A M M I N G
```

**Explanation:**

- `print()` displays output without moving to a new line.
- A space is added after each character.

## 7. Counting Vowels in a String

String traversal can be used to count how many vowels are present in a String.

The vowels are:

```text
a, e, i, o, u
```

We can use `charAt()` and a loop to check every character.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Programming";

        int count = 0;

        for (int i = 0; i < str.length(); i++) {

            char ch = Character.toLowerCase(str.charAt(i));

            if (ch == 'a' || ch == 'e' || ch == 'i' ||
                ch == 'o' || ch == 'u') {

                count++;
            }
        }

        System.out.println("Number of vowels: " + count);
    }
}
```

**Output:**

```text
Number of vowels: 3
```

**Explanation:**

1. The loop visits every character.
2. `Character.toLowerCase()` converts the current character to lowercase.
3. The `if` condition checks whether it is a vowel.
4. If it is a vowel, `count` increases by `1`.

## 8. Counting Consonants in a String

We can also count consonants by checking whether a character is a letter but not a vowel.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Programming";

        int count = 0;

        for (int i = 0; i < str.length(); i++) {

            char ch = Character.toLowerCase(str.charAt(i));

            if (ch >= 'a' && ch <= 'z' &&
                ch != 'a' && ch != 'e' && ch != 'i' &&
                ch != 'o' && ch != 'u') {

                count++;
            }
        }

        System.out.println("Number of consonants: " + count);
    }
}
```

**Output:**

```text
Number of consonants: 8
```

**Explanation:**

- The first condition checks whether the character is an English alphabet letter.
- The remaining conditions exclude vowels.
- Every character satisfying both conditions is counted as a consonant.

Spaces, digits, and special characters are not counted.

## 9. Finding the Frequency of a Character

Frequency means how many times a particular character appears in a String.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "programming";

        char target = 'm';

        int count = 0;

        for (int i = 0; i < str.length(); i++) {

            if (str.charAt(i) == target) {
                count++;
            }
        }

        System.out.println("Frequency: " + count);
    }
}
```

**Output:**

```text
Frequency: 2
```

**Explanation:**

- The loop checks every character.
- If the current character matches `target`, the counter increases.
- The character `'m'` appears two times.

## 10. Important Points to Remember

1. String traversal means visiting each character one by one.
2. `length()` returns the number of characters in a String.
3. `charAt(index)` returns the character at the specified index.
4. String indexing starts from `0`.
5. The last valid index is `length() - 1`.
6. A `for` loop is commonly used for forward and reverse traversal.
7. A `while` loop can also traverse a String.
8. An enhanced `for` loop can be used after converting the String into a character array.
9. `print()` displays characters on the same line, while `println()` moves to a new line.
10. String traversal is useful for solving many programming problems.

## 11. Conclusion

String traversal is an important concept in Java programming.

It allows us to access and process individual characters of a String using loops and methods such as `length()` and `charAt()`.

Understanding String traversal makes it easier to solve problems involving vowels, consonants, character frequency, searching, and reversing Strings.

## Previous Topic

[10 - String Conversion](10-String-Conversion.md)

## Next Topic

[12 - String Reversal](12-String-Reversal.md)
