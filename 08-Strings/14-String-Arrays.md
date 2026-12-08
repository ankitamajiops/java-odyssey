# String Arrays in Java

## 1. Introduction

A String array is an array that stores multiple String values.

Instead of declaring separate variables for every String, we can store multiple Strings in a single array.

For example:

```java
String[] names = {"Ankita", "Rahul", "Priya", "Amit"};
```

Here:
- `String[]` declares an array of Strings.
- `names` is the array variable.
- Each element stores a String.
- Array indexing starts from `0`.

String arrays are useful for storing:

- Student names
- City names
- Product names
- Email addresses
- Lists of words

## 2. Declaring a String Array

We can declare a String array using the following syntax:

```java
String[] arrayName;
```

Another valid declaration is:

```java
String arrayName[];
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String[] names;

        names = new String[3];

        System.out.println(names.length);
    }
}
```

**Output:**

```text
3
```

**Explanation:**

- `String[] names` declares a String array reference.
- `new String[3]` creates an array that can store three String references.
- The `length` property returns the number of elements.

**Important:** Array elements of a reference type are initially `null` if they are not explicitly initialized.

## 3. Creating and Initializing a String Array

We can create and initialize a String array in different ways.

### A. Using the new Keyword

```java
public class Main {
    public static void main(String[] args) {

        String[] fruits = new String[3];

        fruits[0] = "Apple";
        fruits[1] = "Banana";
        fruits[2] = "Mango";

        System.out.println(fruits[0]);
        System.out.println(fruits[1]);
        System.out.println(fruits[2]);
    }
}
```

**Output:**

```text
Apple
Banana
Mango
```

### B. Using Array Initializer

We can directly initialize an array with values.

```java
public class Main {
    public static void main(String[] args) {

        String[] fruits = {"Apple", "Banana", "Mango"};

        System.out.println(fruits[0]);
        System.out.println(fruits[1]);
        System.out.println(fruits[2]);
    }
}
```

**Output:**

```text
Apple
Banana
Mango
```

### C. Using the new Keyword with an Array Initializer

```java
String[] fruits = new String[]{"Apple", "Banana", "Mango"};
```

All three approaches create a String array containing the same values.

## 4. Accessing String Array Elements

We can access individual elements using their index.

### Syntax

```java
arrayName[index];
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String[] languages = {"Java", "Python", "C++", "JavaScript"};

        System.out.println(languages[0]);
        System.out.println(languages[1]);
        System.out.println(languages[2]);
        System.out.println(languages[3]);
    }
}
```

**Output:**

```text
Java
Python
C++
JavaScript
```

**Explanation:**

| Index | Element |
|---|---|
| 0 | Java |
| 1 | Python |
| 2 | C++ |
| 3 | JavaScript |

The first element is at index `0`, and the last element is at index `length - 1`.

## 5. Updating String Array Elements

We can update an array element by assigning a new String value to a particular index.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String[] names = {"Ankita", "Rahul", "Priya"};

        names[1] = "Amit";

        System.out.println(names[0]);
        System.out.println(names[1]);
        System.out.println(names[2]);
    }
}
```

**Output:**

```text
Ankita
Amit
Priya
```

The element at index `1` changes from `"Rahul"` to `"Amit"`.

The array itself is mutable, even though individual String objects are immutable.

## 6. Finding the Length of a String Array

Java provides the `length` property to find the number of elements in an array.

### Syntax

```java
arrayName.length;
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        String[] names = {"Ankita", "Rahul", "Priya", "Amit"};

        System.out.println("Array length: " + names.length);
    }
}
```

**Output:**

```text
Array length: 4
```

**Important distinction:**

- `arrayName.length` is a property used for arrays.
- `stringName.length()` is a method used for Strings.

## 7. Traversing a String Array Using a for Loop

We can use a traditional `for` loop to access every element of a String array.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String[] names = {"Ankita", "Rahul", "Priya", "Amit"};

        for (int i = 0; i < names.length; i++) {
            System.out.println(names[i]);
        }
    }
}
```

**Output:**

```text
Ankita
Rahul
Priya
Amit
```

**Explanation:**

1. The loop starts from index `0`.
2. `names[i]` accesses the current String.
3. The index increases after each iteration.
4. The loop stops when `i` reaches the array length.

## 8. Traversing a String Array Using an Enhanced for Loop

An enhanced `for` loop provides a simpler way to access every element.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String[] names = {"Ankita", "Rahul", "Priya", "Amit"};

        for (String name : names) {
            System.out.println(name);
        }
    }
}
```

**Output:**

```text
Ankita
Rahul
Priya
Amit
```

**Explanation:**

- `String name` declares a variable for the current element.
- `names` is the array being traversed.
- The loop automatically visits every element.

Use an enhanced `for` loop when you only need to read elements and do not need their indexes.

## 9. Taking String Array Input Using Scanner

We can use the `Scanner` class to take String array elements from the user.

### Example

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        String[] names = new String[3];

        System.out.println("Enter three names:");

        for (int i = 0; i < names.length; i++) {
            names[i] = sc.nextLine();
        }

        System.out.println("Entered names:");

        for (String name : names) {
            System.out.println(name);
        }

        sc.close();
    }
}
```

**Sample Input:**

```text
Ankita
Rahul
Priya
```

**Output:**

```text
Enter three names:
Entered names:
Ankita
Rahul
Priya
```

**Explanation:**

1. We create a Scanner object.
2. We create a String array of size `3`.
3. The first loop takes three inputs using `nextLine()`.
4. Each input is stored at the corresponding index.
5. The second loop displays all the names.

**Note:** `next()` reads only the next token, while `nextLine()` reads an entire line. Use `nextLine()` when names or other inputs may contain spaces.

## 10. Searching for an Element in a String Array

We can search for a particular String by traversing the array and comparing each element.

Use `equals()` to compare String contents.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String[] names = {"Ankita", "Rahul", "Priya", "Amit"};

        String target = "Priya";

        boolean found = false;

        for (int i = 0; i < names.length; i++) {

            if (names[i].equals(target)) {
                found = true;
                System.out.println("Found at index: " + i);
                break;
            }
        }

        if (!found) {
            System.out.println("Name not found");
        }
    }
}
```

**Output:**

```text
Found at index: 2
```

**Explanation:**

- The loop checks each array element.
- `equals()` compares the current String with the target.
- When a match is found, the index is displayed.
- `break` stops the loop after finding the element.

## 11. Finding the Longest String in an Array

We can find the longest String by comparing the lengths of all elements.

### Example

```java
public class Main {
    public static void main(String[] args) {

        String[] words = {"Java", "Programming", "Python", "Code"};

        String longest = words[0];

        for (int i = 1; i < words.length; i++) {

            if (words[i].length() > longest.length()) {
                longest = words[i];
            }
        }

        System.out.println("Longest String: " + longest);
    }
}
```

**Output:**

```text
Longest String: Programming
```

**Explanation:**

1. Initially, the first String is considered the longest.
2. The loop compares the length of every remaining String.
3. If a longer String is found, `longest` is updated.
4. Finally, the longest String is displayed.

This example assumes that the array contains at least one non-null String.

## 12. Sorting a String Array

Java provides the `Arrays.sort()` method to sort String arrays in natural lexicographical order.

We need to import the `Arrays` class.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        String[] names = {"Priya", "Ankita", "Rahul", "Amit"};

        Arrays.sort(names);

        System.out.println(Arrays.toString(names));
    }
}
```

**Output:**

```text
[Amit, Ankita, Priya, Rahul]
```

**Explanation:**

- `Arrays.sort()` sorts the array.
- For Strings, the natural ordering is based on lexicographical comparison.
- `Arrays.toString()` displays the array in a readable format.

**Note:** Natural String ordering is case-sensitive. For case-insensitive sorting, a comparator such as `String.CASE_INSENSITIVE_ORDER` can be used.

## 13. Copying a String Array

We can copy a String array using the `Arrays.copyOf()` method.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        String[] original = {"Java", "Python", "C++"};

        String[] copy = Arrays.copyOf(original, original.length);

        System.out.println(Arrays.toString(original));
        System.out.println(Arrays.toString(copy));
    }
}
```

**Output:**

```text
[Java, Python, C++]
[Java, Python, C++]
```

**Explanation:**

- `Arrays.copyOf()` creates a new array.
- The original array remains unchanged.
- The copied array contains the same String references.

Because Strings are immutable, sharing their references is generally safe.

## 14. Common Mistakes

### Mistake 1: Using the Wrong Index

```java
String[] names = {"Ankita", "Rahul", "Priya"};

System.out.println(names[3]);
```

This causes an `ArrayIndexOutOfBoundsException` because the valid indexes are `0`, `1`, and `2`.

### Mistake 2: Using == for String Content Comparison

```java
if (names[i] == "Ankita") {
    System.out.println("Found");
}
```

Use `equals()` when comparing String contents:

```java
if (names[i].equals("Ankita")) {
    System.out.println("Found");
}
```

### Mistake 3: Confusing Array Length and String Length

```java
names.length
```

This gives the number of elements in the array.

```java
names[0].length()
```

This gives the number of characters in the first String, assuming it is not `null`.

### Mistake 4: Forgetting to Initialize Array Elements

```java
String[] names = new String[3];

System.out.println(names[0]);
```

The output is:

```text
null
```

String array elements initially contain `null` until values are assigned.

## 15. Important Points to Remember

1. A String array stores multiple String references.
2. String arrays can be declared using `String[]`.
3. Array indexing starts from `0`.
4. `arrayName.length` returns the number of elements.
5. `arrayName[index]` accesses an individual element.
6. String array elements can be updated.
7. A `for` loop can traverse a String array using indexes.
8. An enhanced `for` loop can traverse every element directly.
9. Use `equals()` to compare String contents.
10. `Arrays.sort()` sorts String arrays.
11. `Arrays.toString()` displays array elements.
12. `Arrays.copyOf()` creates a copy of an array.
13. Uninitialized String array elements contain `null`.

## 16. Conclusion

String arrays are useful when we need to store and manage multiple Strings in a single variable.

They can be traversed, searched, sorted, updated, and copied using loops and built-in Java methods.

Understanding String arrays is important for solving programming problems involving lists of names, words, and other text data.

## Previous Topic

[13 - String Palindrome](13-String-Palindrome.md)

## Next Topic

[15 - StringBuilder](15-StringBuilder.md)
