# String Palindrome in Java

## 1. Introduction

A palindrome is a word, number, or sequence that reads the same forward and backward.

For example:

```text
madam
level
radar
```

If we reverse these words, they remain unchanged.

In Java, we can check whether a String is a palindrome using loops, StringBuilder, or the two-pointer approach.

Palindrome checking is a common programming problem that helps us understand:

- String traversal
- String reversal
- Character comparison
- Loops and conditional statements
- Two-pointer technique

## 2. Checking a Palindrome Using String Reversal

One simple approach is to reverse the original String and compare it with the reversed String.

If both Strings are equal, the original String is a palindrome.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "madam";

        String reversed = "";

        for (int i = str.length() - 1; i >= 0; i--) {
            reversed += str.charAt(i);
        }

        if (str.equals(reversed)) {
            System.out.println("Palindrome");
        } else {
            System.out.println("Not a palindrome");
        }
    }
}
```

**Output:**

```text
Palindrome
```

**Explanation:**

1. The original String is `"madam"`.
2. The loop reverses the String.
3. The reversed String is also `"madam"`.
4. `equals()` compares the contents of both Strings.
5. Since both are equal, the String is a palindrome.

**Important:** Use `equals()` to compare String contents, not `==`.

## 3. Checking a Non-Palindrome String

Let's check a String that does not read the same forward and backward.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "hello";

        String reversed = "";

        for (int i = str.length() - 1; i >= 0; i--) {
            reversed += str.charAt(i);
        }

        if (str.equals(reversed)) {
            System.out.println("Palindrome");
        } else {
            System.out.println("Not a palindrome");
        }
    }
}
```

**Output:**

```text
Not a palindrome
```

The reversed String is `"olleh"`, which is different from the original String.

## 4. Checking a Palindrome Using StringBuilder

Java provides the `reverse()` method in the `StringBuilder` class.

We can use it to reverse a String and compare the result with the original.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "level";

        String reversed = new StringBuilder(str)
                            .reverse()
                            .toString();

        if (str.equals(reversed)) {
            System.out.println("Palindrome");
        } else {
            System.out.println("Not a palindrome");
        }
    }
}
```

**Output:**

```text
Palindrome
```

**Explanation:**

- `new StringBuilder(str)` creates a StringBuilder object.
- `reverse()` reverses its characters.
- `toString()` converts the result into a String.
- `equals()` compares the original and reversed Strings.

## 5. Checking a Palindrome Using Two Pointers

The two-pointer approach checks characters from both ends of a String.

We use two variables:

- `left` starts at index `0`.
- `right` starts at the last index.

We compare the characters at both positions.

If they are different, the String is not a palindrome.

If they are equal, we move both pointers towards the centre.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "madam";

        int left = 0;
        int right = str.length() - 1;

        boolean isPalindrome = true;

        while (left < right) {

            if (str.charAt(left) != str.charAt(right)) {
                isPalindrome = false;
                break;
            }

            left++;
            right--;
        }

        if (isPalindrome) {
            System.out.println("Palindrome");
        } else {
            System.out.println("Not a palindrome");
        }
    }
}
```

**Output:**

```text
Palindrome
```

**Explanation:**

1. The first and last characters are compared.
2. If they match, both pointers move towards the centre.
3. This continues until the pointers meet or cross.
4. If any pair does not match, the String is not a palindrome.

This approach avoids constructing a separate reversed String.

## 6. Checking a Palindrome Using a Method

We can create a separate method to check whether a String is a palindrome.

This makes our code reusable and organized.

### Example

```java
public class Main {

    static boolean isPalindrome(String str) {

        int left = 0;
        int right = str.length() - 1;

        while (left < right) {

            if (str.charAt(left) != str.charAt(right)) {
                return false;
            }

            left++;
            right--;
        }

        return true;
    }

    public static void main(String[] args) {

        String text = "radar";

        if (isPalindrome(text)) {
            System.out.println("Palindrome");
        } else {
            System.out.println("Not a palindrome");
        }
    }
}
```

**Output:**

```text
Palindrome
```

**Explanation:**

- `isPalindrome()` accepts a String as an argument.
- It compares characters from opposite ends.
- If any pair is different, it immediately returns `false`.
- If all pairs match, it returns `true`.

## 7. Checking a Palindrome Without Considering Uppercase and Lowercase

By default, Java String comparisons are case-sensitive.

For example:

```java
String str = "Madam";
```

`"Madam"` and `"madam"` are not equal because their first characters have different cases.

To perform a case-insensitive palindrome check, we can convert the String to lowercase first.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Madam";

        str = str.toLowerCase();

        String reversed = new StringBuilder(str)
                            .reverse()
                            .toString();

        if (str.equals(reversed)) {
            System.out.println("Palindrome");
        } else {
            System.out.println("Not a palindrome");
        }
    }
}
```

**Output:**

```text
Palindrome
```

**Explanation:**

- `toLowerCase()` converts the String to lowercase.
- The converted String is reversed.
- Both Strings are compared using `equals()`.

## 8. Ignoring Spaces and Punctuation

Sometimes, palindrome checking should ignore spaces and punctuation.

For example:

```text
A man, a plan, a canal: Panama
```

After removing spaces and punctuation and converting the letters to lowercase, the sequence reads the same forward and backward.

We can use `replaceAll()` with a regular expression.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "A man, a plan, a canal: Panama";

        str = str.replaceAll("[^a-zA-Z0-9]", "")
                 .toLowerCase();

        String reversed = new StringBuilder(str)
                            .reverse()
                            .toString();

        if (str.equals(reversed)) {
            System.out.println("Palindrome");
        } else {
            System.out.println("Not a palindrome");
        }
    }
}
```

**Output:**

```text
Palindrome
```

**Explanation:**

- `replaceAll()` removes characters that are not English letters or digits.
- `toLowerCase()` converts the remaining letters to lowercase.
- `StringBuilder.reverse()` reverses the cleaned String.
- `equals()` checks whether both Strings match.

**Note:** This example uses an English-letter and digit pattern. More advanced Unicode text may need different handling.

## 9. Comparing Different Palindrome Approaches

| Approach | Main Concept |
|---|---|
| String reversal | Reverse and compare |
| StringBuilder | Use built-in `reverse()` |
| Two pointers | Compare characters from both ends |
| Separate method | Reusable palindrome logic |
| Case conversion | Normalize uppercase and lowercase |
| Removing spaces and punctuation | Normalize text before comparison |

## 10. Time and Space Complexity

Let `n` represent the length of the String.

| Approach | Time Complexity | Extra Space |
|---|---|---|
| Reversal using repeated concatenation | Can be O(n²) | O(n) |
| StringBuilder reversal | O(n) | O(n) |
| Two-pointer comparison | O(n) | O(1) |

The two-pointer approach uses constant auxiliary space because it only needs a few variables for comparison.

## 11. Important Points to Remember

1. A palindrome reads the same forward and backward.
2. `equals()` compares String contents.
3. `==` compares object references.
4. `StringBuilder` provides a built-in `reverse()` method.
5. The two-pointer approach compares characters from opposite ends.
6. `toLowerCase()` can help perform case-insensitive checks.
7. `replaceAll()` can remove spaces and punctuation using a suitable regular expression.
8. Strings are immutable in Java.
9. A separate method makes palindrome logic reusable.
10. Two pointers provide an efficient way to check a palindrome.

## 12. Conclusion

Palindrome checking is an important String problem in Java.

It helps us understand String reversal, character comparison, loops, methods, and the two-pointer technique.

The two-pointer approach is particularly useful because it checks matching characters directly without creating a separate reversed String.

## Previous Topic

[12 - String Reversal](12-String-Reversal.md)

## Next Topic

[14 - String Arrays](14-String-Arrays.md)
