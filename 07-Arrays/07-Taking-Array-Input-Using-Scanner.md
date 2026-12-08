# Taking Array Input Using Scanner in Java

## 1. Introduction

In Java, we can take input from the user and store it in an array.

For this purpose, we commonly use the `Scanner` class.

The `Scanner` class allows us to read different types of input, such as:

- Integers
- Decimal numbers
- Characters (using `next().charAt(0)`)
- Strings

When working with arrays, we generally follow these steps:

1. Import the `Scanner` class.
2. Create a `Scanner` object.
3. Ask the user for the number of elements.
4. Create an array of that size.
5. Use a loop to take input for each element.
6. Display or process the array.

## 2. Importing the Scanner Class

Before using `Scanner`, we need to import it from the `java.util` package.

### Syntax

```java
import java.util.Scanner;
```

This statement makes the `Scanner` class available in our program.

## 3. Creating a Scanner Object

After importing the class, we create a Scanner object to read input.

```java
Scanner sc = new Scanner(System.in);
```

Here:

- `Scanner` is the class name.
- `sc` is the object name.
- `System.in` represents standard input, usually the keyboard.

## 4. Taking the Size of an Array from the User

Before taking array elements as input, we need to know how many elements the user wants to store.

We can take the size using `nextInt()`.

### Example

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter array size: ");
        int size = sc.nextInt();

        int[] numbers = new int[size];

        System.out.println("Array created successfully.");
        System.out.println("Array length: " + numbers.length);

        sc.close();
    }
}
```

**Sample Output:**

```text
Enter array size: 5
Array created successfully.
Array length: 5
```

### Explanation

- `sc.nextInt()` reads an integer from the user.
- The entered value is stored in `size`.
- `new int[size]` creates an integer array with that many elements.
- `numbers.length` gives the total number of elements the array can store.

## 5. Taking Array Elements as Input

After creating the array, we can use a `for` loop to take input for every element.

### Example

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter array size: ");
        int size = sc.nextInt();

        int[] numbers = new int[size];

        System.out.println("Enter " + size + " elements:");

        for (int i = 0; i < numbers.length; i++) {
            numbers[i] = sc.nextInt();
        }

        System.out.println("Input completed.");

        sc.close();
    }
}
```

**Sample Input:**

```text
Enter array size: 5
Enter 5 elements:
10
20
30
40
50
```

**Output:**

```text
Input completed.
```

### Explanation

Consider this statement:

```java
numbers[i] = sc.nextInt();
```

It performs two operations:

1. Reads an integer entered by the user.
2. Stores that integer at the current array index.

For example:

| Input | Index | Stored Value |
|---|---:|---:|
| 10 | 0 | 10 |
| 20 | 1 | 20 |
| 30 | 2 | 30 |
| 40 | 3 | 40 |
| 50 | 4 | 50 |

## 6. Taking Input and Displaying the Array

We can combine array input and traversal to create a complete program.

### Example

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter array size: ");
        int size = sc.nextInt();

        int[] numbers = new int[size];

        System.out.println("Enter " + size + " elements:");

        // Taking array input
        for (int i = 0; i < numbers.length; i++) {
            numbers[i] = sc.nextInt();
        }

        // Displaying array elements
        System.out.println("Array elements are:");

        for (int i = 0; i < numbers.length; i++) {
            System.out.println(numbers[i]);
        }

        sc.close();
    }
}
```

**Sample Input:**

```text
Enter array size: 5
Enter 5 elements:
10
20
30
40
50
```

**Output:**

```text
Array elements are:
10
20
30
40
50
```

### Explanation

The program uses two separate loops:

- The first loop takes input and stores values in the array.
- The second loop traverses the array and displays its elements.

## 7. Taking Array Input in a Single Line

The user does not always need to enter each element on a separate line.

`Scanner.nextInt()` reads the next integer token, so multiple integers can be entered on the same line, separated by spaces.

### Example

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter array size: ");
        int size = sc.nextInt();

        int[] numbers = new int[size];

        System.out.println("Enter " + size + " elements in one line:");

        for (int i = 0; i < numbers.length; i++) {
            numbers[i] = sc.nextInt();
        }

        System.out.println("Array elements:");

        for (int number : numbers) {
            System.out.print(number + " ");
        }

        sc.close();
    }
}
```

**Sample Input:**

```text
Enter array size: 5
Enter 5 elements in one line:
10 20 30 40 50
```

**Output:**

```text
Array elements:
10 20 30 40 50
```

## 8. Taking Different Types of Array Input

We can also use `Scanner` to take input for arrays of different data types.

### Example 1: Integer Array

```java
int[] numbers = new int[3];

for (int i = 0; i < numbers.length; i++) {
    numbers[i] = sc.nextInt();
}
```

### Example 2: Double Array

```java
double[] prices = new double[3];

for (int i = 0; i < prices.length; i++) {
    prices[i] = sc.nextDouble();
}
```

### Example 3: String Array

```java
String[] names = new String[3];

for (int i = 0; i < names.length; i++) {
    names[i] = sc.next();
}
```

### Example 4: Character Array

```java
char[] letters = new char[3];

for (int i = 0; i < letters.length; i++) {
    letters[i] = sc.next().charAt(0);
}
```

**Note:** `next()` reads one token. For a full line containing spaces, use `nextLine()`.

## 9. Handling Invalid Array Size

The array size must be a non-negative integer.

A negative array size causes `NegativeArraySizeException` when we try to create the array.

We can check the size before creating it.

### Example

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter array size: ");
        int size = sc.nextInt();

        if (size < 0) {
            System.out.println("Array size cannot be negative.");
        } else {

            int[] numbers = new int[size];

            System.out.println("Array created successfully.");
            System.out.println("Array length: " + numbers.length);
        }

        sc.close();
    }
}
```

**Sample Output 1:**

```text
Enter array size: 4
Array created successfully.
Array length: 4
```

**Sample Output 2:**

```text
Enter array size: -2
Array size cannot be negative.
```

A size of `0` is valid and creates an empty array.

## 10. Common Mistakes

### Mistake 1: Forgetting to import Scanner

Incorrect:

```java
Scanner sc = new Scanner(System.in);
```

If the import is missing, Java may not recognize `Scanner`.

Correct:

```java
import java.util.Scanner;
```

### Mistake 2: Creating the array before taking its size

Incorrect:

```java
int[] numbers = new int[size];

int size = sc.nextInt();
```

The variable `size` is used before it is declared and initialized.

Correct:

```java
int size = sc.nextInt();

int[] numbers = new int[size];
```

### Mistake 3: Using an invalid loop condition

Incorrect:

```java
for (int i = 0; i <= numbers.length; i++) {
    numbers[i] = sc.nextInt();
}
```

This attempts to access an index outside the array.

Correct:

```java
for (int i = 0; i < numbers.length; i++) {
    numbers[i] = sc.nextInt();
}
```

### Mistake 4: Using the wrong Scanner method

If the array is an integer array, use:

```java
numbers[i] = sc.nextInt();
```

For a double array, use:

```java
prices[i] = sc.nextDouble();
```

For a String array, use:

```java
names[i] = sc.next();
```

The input method should match the array's data type.

## 11. Important Points to Remember

1. Import `Scanner` using `import java.util.Scanner;`.
2. Create a Scanner object using `new Scanner(System.in)`.
3. Take the array size before creating the array.
4. Use `new int[size]` to create an integer array.
5. Use a loop to take input for every element.
6. Use `sc.nextInt()` for integer input.
7. Use `sc.nextDouble()` for decimal input.
8. Use `sc.next()` for a single String token.
9. A negative array size causes `NegativeArraySizeException`.
10. Close the Scanner when it is no longer needed and appropriate to do so.

## 12. Summary

The `Scanner` class makes it easy to take array input from the user.

The general process is:

1. Import Scanner.
2. Create a Scanner object.
3. Read the array size.
4. Create the array.
5. Use a loop to read each element.
6. Traverse the array to display or process its elements.

This approach is commonly used in Java programming problems where array values are provided by the user.

---

## Navigation

- Previous: [06 - Traversing Arrays](06-Traversing-Arrays.md)
- Next: [08 - Printing Arrays](08-Printing-Arrays.md)

[Back to Arrays README](README.md)
