# Common String Problems in Java

## 1. Introduction

String problems are an important part of Java programming and Data Structures and Algorithms (DSA).

They help us understand:

- String manipulation
- Character traversal
- Loops and conditions
- String methods
- Character arrays
- Searching and comparison
- Basic problem-solving techniques

In this guide, we will solve common string problems with Java programs and explanations.

---

## 2. Finding the Length of a String Without Using length()

We can find the number of characters by traversing the string using `charAt()`.

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "Programming";
        int count = 0;

        for (int i = 0; i < str.length(); i++) {
            count++;
        }

        System.out.println("Length: " + count);
    }
}
```

**Output:**

```text
Length: 11
```

### Explanation

- Initialize `count` to 0.
- Traverse every character.
- Increase `count` by 1 for each character.
- Print the final count.

**Time Complexity:** O(n)

---

## 3. Counting Vowels and Consonants

A vowel is one of the following letters: `a`, `e`, `i`, `o`, `u`.

Other English alphabet letters are consonants.

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java Programming";

        int vowels = 0;
        int consonants = 0;

        str = str.toLowerCase();

        for (int i = 0; i < str.length(); i++) {

            char ch = str.charAt(i);

            if (ch >= 'a' && ch <= 'z') {

                if (ch == 'a' || ch == 'e' ||
                    ch == 'i' || ch == 'o' ||
                    ch == 'u') {

                    vowels++;
                } else {
                    consonants++;
                }
            }
        }

        System.out.println("Vowels: " + vowels);
        System.out.println("Consonants: " + consonants);
    }
}
```

**Output:**

```text
Vowels: 5
Consonants: 10
```

### Explanation

- Convert the string to lowercase.
- Traverse each character.
- Check whether it is an English alphabet letter.
- If it is a vowel, increase `vowels`.
- Otherwise, increase `consonants`.

Spaces and other non-letter characters are ignored.

**Time Complexity:** O(n)

---

## 4. Counting Uppercase and Lowercase Letters

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java Programming";

        int upper = 0;
        int lower = 0;

        for (int i = 0; i < str.length(); i++) {

            char ch = str.charAt(i);

            if (ch >= 'A' && ch <= 'Z') {
                upper++;
            } else if (ch >= 'a' && ch <= 'z') {
                lower++;
            }
        }

        System.out.println("Uppercase: " + upper);
        System.out.println("Lowercase: " + lower);
    }
}
```

**Output:**

```text
Uppercase: 2
Lowercase: 13
```

### Explanation

- Check whether each character belongs to the uppercase alphabet range.
- If not, check whether it belongs to the lowercase alphabet range.
- Increase the corresponding counter.

**Time Complexity:** O(n)

---

## 5. Counting Digits, Spaces and Special Characters

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java 123 @2026";

        int digits = 0;
        int spaces = 0;
        int special = 0;

        for (int i = 0; i < str.length(); i++) {

            char ch = str.charAt(i);

            if (ch >= '0' && ch <= '9') {
                digits++;
            } else if (ch == ' ') {
                spaces++;
            } else if (!((ch >= 'a' && ch <= 'z') ||
                         (ch >= 'A' && ch <= 'Z'))) {
                special++;
            }
        }

        System.out.println("Digits: " + digits);
        System.out.println("Spaces: " + spaces);
        System.out.println("Special Characters: " + special);
    }
}
```

**Output:**

```text
Digits: 7
Spaces: 2
Special Characters: 1
```

### Explanation

- Check whether the character is a digit.
- Otherwise, check whether it is a space.
- Otherwise, identify characters that are neither English letters nor digits.

**Time Complexity:** O(n)

---

## 6. Reversing a String

We can reverse a string by traversing it from the last character to the first.

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java";
        String reversed = "";

        for (int i = str.length() - 1; i >= 0; i--) {
            reversed = reversed + str.charAt(i);
        }

        System.out.println("Reversed: " + reversed);
    }
}
```

**Output:**

```text
Reversed: avaJ
```

### Explanation

- Start from the last index.
- Move backwards.
- Add each character to the new string.

**Time Complexity:** O(n²) with repeated String concatenation in this example.

For more efficient construction, use `StringBuilder`.

---

## 7. Checking Whether a String Is a Palindrome

A palindrome reads the same forwards and backwards.

Examples:

- `madam`
- `level`
- `racecar`

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "madam";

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

### Explanation

- Reverse the original string.
- Compare the original and reversed strings using `equals()`.
- If they are equal, the string is a palindrome.

**Time Complexity:** O(n)

---

## 8. Checking Whether Two Strings Are Anagrams

Two strings are anagrams if they contain the same characters with the same frequencies, but possibly in a different order.

Example:

```text
listen
silent
```

### Program

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        String str1 = "listen";
        String str2 = "silent";

        char[] arr1 = str1.toCharArray();
        char[] arr2 = str2.toCharArray();

        Arrays.sort(arr1);
        Arrays.sort(arr2);

        if (Arrays.equals(arr1, arr2)) {
            System.out.println("Anagrams");
        } else {
            System.out.println("Not Anagrams");
        }
    }
}
```

**Output:**

```text
Anagrams
```

### Explanation

- Convert both strings into character arrays.
- Sort both arrays.
- Compare the sorted arrays.
- If they match, the strings are anagrams.

This example is case-sensitive and considers spaces as characters.

**Time Complexity:** O(n log n)

---

## 9. Counting the Frequency of Each Character

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "banana";

        for (int i = 0; i < str.length(); i++) {

            char ch = str.charAt(i);

            if (str.indexOf(ch) == i) {

                int count = 0;

                for (int j = 0; j < str.length(); j++) {

                    if (str.charAt(j) == ch) {
                        count++;
                    }
                }

                System.out.println(ch + " = " + count);
            }
        }
    }
}
```

**Output:**

```text
b = 1
a = 3
n = 2
```

### Explanation

- Traverse each character.
- `indexOf(ch)` returns the first occurrence of that character.
- Process the character only when the current index is its first occurrence.
- Count how many times it appears in the complete string.

**Time Complexity:** O(n²)

---

## 10. Finding Duplicate Characters

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "programming";

        for (int i = 0; i < str.length(); i++) {

            char ch = str.charAt(i);

            if (str.indexOf(ch) == i &&
                str.lastIndexOf(ch) != i) {

                System.out.println(ch);
            }
        }
    }
}
```

**Output:**

```text
r
g
m
```

### Explanation

- `indexOf(ch)` finds the first occurrence.
- `lastIndexOf(ch)` finds the last occurrence.
- If both positions differ, the character appears more than once.
- The first-occurrence check prevents printing the same duplicate multiple times.

**Time Complexity:** O(n²)

---

## 11. Removing Duplicate Characters

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "programming";
        String result = "";

        for (int i = 0; i < str.length(); i++) {

            char ch = str.charAt(i);

            if (result.indexOf(ch) == -1) {
                result = result + ch;
            }
        }

        System.out.println(result);
    }
}
```

**Output:**

```text
progamin
```

### Explanation

- Traverse each character.
- Check whether it already exists in `result`.
- If it does not exist, append it.
- The first occurrence of every character is preserved.

**Time Complexity:** O(n²) with repeated String operations.

---

## 12. Finding the First Non-Repeating Character

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "swiss";

        for (int i = 0; i < str.length(); i++) {

            char ch = str.charAt(i);

            if (str.indexOf(ch) == str.lastIndexOf(ch)) {

                System.out.println("First non-repeating character: " + ch);
                break;
            }
        }
    }
}
```

**Output:**

```text
First non-repeating character: w
```

### Explanation

- Traverse the string from left to right.
- Compare the first and last positions of each character.
- If both positions are equal, the character occurs exactly once.
- Print it and stop the loop.

**Time Complexity:** O(n²)

---

## 13. Finding the First Repeating Character

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "programming";

        for (int i = 0; i < str.length(); i++) {

            char ch = str.charAt(i);

            if (str.indexOf(ch) != str.lastIndexOf(ch)) {

                System.out.println("First repeating character: " + ch);
                break;
            }
        }
    }
}
```

**Output:**

```text
First repeating character: r
```

### Explanation

- Traverse the string from left to right.
- Check whether the first and last positions differ.
- The first character satisfying this condition is printed.

**Time Complexity:** O(n²)

---

## 14. Removing All Whitespaces

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java is easy to learn";

        String result = str.replaceAll("\\s+", "");

        System.out.println(result);
    }
}
```

**Output:**

```text
Javaiseasytolearn
```

### Explanation

- `replaceAll()` replaces all matches of a regular expression.
- `\\s+` matches one or more whitespace characters.
- The replacement is an empty string.

**Time Complexity:** O(n) for this typical operation.

---

## 15. Replacing Spaces with Hyphens

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java Programming Language";

        String result = str.replace(" ", "-");

        System.out.println(result);
    }
}
```

**Output:**

```text
Java-Programming-Language
```

### Explanation

The `replace()` method replaces every occurrence of the specified character sequence.

**Time Complexity:** O(n)

---

## 16. Counting Words in a String

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java is easy to learn";

        String trimmed = str.trim();

        int count;

        if (trimmed.isEmpty()) {
            count = 0;
        } else {
            count = trimmed.split("\\s+").length;
        }

        System.out.println("Words: " + count);
    }
}
```

**Output:**

```text
Words: 5
```

### Explanation

- `trim()` removes leading and trailing whitespace.
- `isEmpty()` checks whether the resulting string is empty.
- `split("\\s+")` separates the text wherever one or more whitespace characters occur.
- The length of the resulting array gives the word count.

**Time Complexity:** O(n) for typical input.

---

## 17. Finding the Longest Word in a Sentence

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java programming is interesting";

        String[] words = str.split("\\s+");

        String longest = "";

        for (String word : words) {

            if (word.length() > longest.length()) {
                longest = word;
            }
        }

        System.out.println("Longest word: " + longest);
    }
}
```

**Output:**

```text
Longest word: programming
```

### Explanation

- Split the sentence into words.
- Assume the longest word is initially empty.
- Compare the length of every word.
- Update `longest` whenever a longer word is found.

**Time Complexity:** O(n), where n is the total input length.

---

## 18. Checking Whether a String Contains Only Digits

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "123456";

        boolean isDigit = !str.isEmpty();

        for (int i = 0; i < str.length(); i++) {

            if (str.charAt(i) < '0' ||
                str.charAt(i) > '9') {

                isDigit = false;
                break;
            }
        }

        if (isDigit) {
            System.out.println("Contains only digits");
        } else {
            System.out.println("Contains non-digit characters or is empty");
        }
    }
}
```

**Output:**

```text
Contains only digits
```

### Explanation

- Start by assuming the string contains only digits, provided it is not empty.
- Check every character.
- If a character is outside the range `'0'` to `'9'`, set the result to `false`.
- Stop checking once a non-digit is found.

**Time Complexity:** O(n)

---

## 19. Converting the First Letter to Uppercase

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str = "java programming";

        if (!str.isEmpty()) {
            String result = str.substring(0, 1).toUpperCase()
                           + str.substring(1);

            System.out.println(result);
        }
    }
}
```

**Output:**

```text
Java programming
```

### Explanation

- `substring(0, 1)` extracts the first character as a String.
- `toUpperCase()` converts it to uppercase.
- `substring(1)` extracts the remaining text.
- Both parts are joined together.

**Time Complexity:** O(n)

---

## 20. Checking Whether Two Strings Are Equal Without equals()

### Program

```java
public class Main {
    public static void main(String[] args) {

        String str1 = "Java";
        String str2 = "Java";

        boolean equal = true;

        if (str1.length() != str2.length()) {
            equal = false;
        } else {

            for (int i = 0; i < str1.length(); i++) {

                if (str1.charAt(i) != str2.charAt(i)) {
                    equal = false;
                    break;
                }
            }
        }

        if (equal) {
            System.out.println("Strings are equal");
        } else {
            System.out.println("Strings are not equal");
        }
    }
}
```

**Output:**

```text
Strings are equal
```

### Explanation

- First compare the lengths.
- If lengths differ, the strings cannot be equal.
- Otherwise, compare characters at corresponding indexes.
- If every character matches, the strings are equal.

**Time Complexity:** O(n)

---

## 21. Swapping Two Strings Without a Third Variable

### Program

```java
public class Main {
    public static void main(String[] args) {

        String a = "Hello";
        String b = "Java";

        a = a + b;

        b = a.substring(0, a.length() - b.length());
        a = a.substring(b.length());

        System.out.println("a = " + a);
        System.out.println("b = " + b);
    }
}
```

**Output:**

```text
a = Java
b = Hello
```

### Explanation

Initially:

```text
a = Hello
b = Java
```

After concatenation:

```text
a = HelloJava
b = Java
```

Then the original value of `a` is extracted into `b`, and the remaining part becomes the new value of `a`.

This approach creates intermediate String objects and is mainly useful as a learning exercise.

---

## 22. Common String Problem-Solving Techniques

| Technique | Common Uses |
|---|---|
| `charAt()` | Traversing characters |
| `length()` | Finding string length |
| `indexOf()` | Finding first occurrence |
| `lastIndexOf()` | Finding last occurrence |
| `equals()` | Comparing string contents |
| `toCharArray()` | Converting a string into a character array |
| `substring()` | Extracting part of a string |
| `split()` | Dividing a string into parts |
| `replace()` | Replacing characters or text |
| `StringBuilder` | Efficient string construction |

---

## 23. Important Points to Remember

1. Use `equals()` instead of `==` when comparing String contents.
2. Strings are immutable.
3. Use `StringBuilder` for repeated modifications in single-threaded code.
4. String indexes start from 0.
5. The last valid index is `length() - 1`.
6. `charAt()` returns a character at a specified index.
7. `substring()` returns a new String.
8. `split()` returns an array of Strings.
9. Consider empty strings when solving string problems.
10. Understand the time complexity of your solution.
11. Test programs with uppercase letters, lowercase letters, spaces, and repeated characters.
12. Some examples in this guide use simple English alphabet logic rather than handling every possible Unicode character.

---

## 24. Previous and Next Topics

**Previous Topic:** [String Formatting in Java](18-String-Formatting.md)

**Next Topic:** [Strings Best Practices](20-Strings-Best-Practices.md)
