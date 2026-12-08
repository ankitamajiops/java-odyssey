# String Reversal in Java

## 1. Introduction

String reversal means reversing the order of characters in a String.

For example:

```text
Original String:  Java
Reversed String:  avaJ
```

String reversal is a common programming problem and helps us understand:

- String traversal
- Loops
- Character arrays
- StringBuilder
- Character manipulation

Java provides different approaches to reverse a String.

## 2. Reversing a String Using a for Loop

One of the simplest ways to reverse a String is to traverse it from the last character to the first character.

We can use:
- `length()` to find the String length.
- `charAt()` to access individual characters.
- A loop to traverse the String backwards.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java";
        String reversed = "";

        for (int i = str.length() - 1; i >= 0; i--) {
            reversed = reversed + str.charAt(i);
        }

        System.out.println("Original: " + str);
        System.out.println("Reversed: " + reversed);
    }
}
```

**Output:**

```text
Original: Java
Reversed: avaJ
```

**Explanation:**

1. `str.length() - 1` gives the last valid index.
2. The loop starts from the last character.
3. `charAt(i)` accesses the current character.
4. Each character is added to the `reversed` String.
5. `i--` moves towards the first character.
6. The loop stops when `i` becomes smaller than `0`.

## 3. Reversing a String Using a while Loop

We can also use a `while` loop to reverse a String.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Programming";
        String reversed = "";

        int i = str.length() - 1;

        while (i >= 0) {
            reversed = reversed + str.charAt(i);
            i--;
        }

        System.out.println("Reversed String: " + reversed);
    }
}
```

**Output:**

```text
Reversed String: gnimmargorP
```

**Explanation:**

- We initialize `i` with the last index.
- The loop continues while `i >= 0`.
- Each character is added to the reversed String.
- `i--` moves to the previous character.

## 4. Reversing a String Using a Character Array

We can convert a String into a character array using `toCharArray()`.

Then, we can traverse the array backwards and construct the reversed String.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Hello";

        char[] characters = str.toCharArray();

        String reversed = "";

        for (int i = characters.length - 1; i >= 0; i--) {
            reversed = reversed + characters[i];
        }

        System.out.println("Reversed String: " + reversed);
    }
}
```

**Output:**

```text
Reversed String: olleH
```

**Explanation:**

1. `toCharArray()` converts the String into a character array.
2. The loop starts from the last array index.
3. Each character is added to the reversed String.
4. The final String contains the characters in reverse order.

## 5. Reversing a String Using StringBuilder

Java provides a built-in `reverse()` method in the `StringBuilder` class.

This is one of the simplest and most efficient approaches for ordinary String reversal.

### Syntax

```java
StringBuilder sb = new StringBuilder(string);
sb.reverse();
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java";

        StringBuilder sb = new StringBuilder(str);

        sb.reverse();

        String reversed = sb.toString();

        System.out.println("Reversed String: " + reversed);
    }
}
```

**Output:**

```text
Reversed String: avaJ
```

**Explanation:**

- A `StringBuilder` object is created using the original String.
- `reverse()` reverses the characters.
- `toString()` converts the StringBuilder object back into a String.

**Important:** The `reverse()` method modifies the StringBuilder object, not the original String.

## 6. Reversing a String Using Two Pointers

The two-pointer approach uses two indexes:

- One pointer starts at the beginning.
- Another pointer starts at the end.

We swap the characters at these positions and move both pointers towards the centre.

Since Strings are immutable, we first convert the String into a character array.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String str = "HELLO";

        char[] arr = str.toCharArray();

        int left = 0;
        int right = arr.length - 1;

        while (left < right) {

            char temp = arr[left];

            arr[left] = arr[right];

            arr[right] = temp;

            left++;
            right--;
        }

        String reversed = new String(arr);

        System.out.println("Reversed String: " + reversed);
    }
}
```

**Output:**

```text
Reversed String: OLLEH
```

**Explanation:**

1. Convert the String into a character array.
2. Initialize `left` to `0`.
3. Initialize `right` to the last index.
4. Swap the characters at both positions.
5. Move `left` forward and `right` backward.
6. Continue until both pointers meet or cross.
7. Convert the array back into a String.

## 7. Reversing a String Using a Method

We can create a separate method to reverse a String.

This makes the program reusable and easier to organize.

### Example

```java
public class Main {

    static String reverseString(String str) {

        String reversed = "";

        for (int i = str.length() - 1; i >= 0; i--) {
            reversed += str.charAt(i);
        }

        return reversed;
    }

    public static void main(String[] args) {

        String text = "Java";

        String result = reverseString(text);

        System.out.println(result);
    }
}
```

**Output:**

```text
avaJ
```

**Explanation:**

- `reverseString()` accepts a String as a parameter.
- It traverses the String backwards.
- It returns the reversed String.
- The `main()` method calls the method and displays the result.

## 8. Comparing Different String Reversal Approaches

| Approach | Main Concept |
|---|---|
| for loop | Backward traversal |
| while loop | Backward traversal |
| Character array | Convert and traverse |
| StringBuilder | Built-in `reverse()` |
| Two pointers | Swap characters |
| Separate method | Reusable logic |

## 9. Time and Space Complexity

Let `n` represent the number of characters in the String.

| Approach | Time Complexity | Extra Space |
|---|---|---|
| Loop with String concatenation | Can be O(n²) | O(n) |
| Character array with StringBuilder or array-based construction | O(n) | O(n) |
| StringBuilder `reverse()` | O(n) | O(n) |
| Two-pointer character array | O(n) | O(n) |

**Why can String concatenation take O(n²) time?**

Strings are immutable. Every concatenation can create a new String and copy the existing characters. Repeating this inside a loop can therefore result in quadratic time.

For better performance, prefer `StringBuilder` when repeatedly building a String.

## 10. Important Points to Remember

1. String reversal changes the order of characters.
2. String indexing starts from `0`.
3. The last valid index is `length() - 1`.
4. `charAt()` accesses an individual character.
5. `toCharArray()` converts a String into a character array.
6. `StringBuilder` provides a built-in `reverse()` method.
7. Strings are immutable in Java.
8. Character arrays allow direct modification of individual characters.
9. The two-pointer approach swaps characters from opposite ends.
10. Repeated String concatenation inside loops can be inefficient.

## 11. Conclusion

String reversal is a fundamental programming problem in Java.

It helps develop an understanding of loops, String methods, character arrays, and the two-pointer technique.

Although there are multiple approaches, `StringBuilder.reverse()` is a convenient built-in solution, while loop-based and two-pointer approaches are useful for understanding programming logic and problem-solving.

## Previous Topic

[11 - String Traversal](11-String-Traversal.md)

## Next Topic

[13 - String Palindrome](13-String-Palindrome.md)
