# Jagged Arrays in Java

## 1. Introduction

A jagged array is a multidimensional array in which each row can have a different number of elements.

In Java, a two-dimensional array is actually an array of arrays. Therefore, every row can have a different length.

For example:

```java
int[][] numbers = {
    {10, 20, 30},
    {40, 50},
    {60, 70, 80, 90}
};
```

Here:
- The first row contains 3 elements.
- The second row contains 2 elements.
- The third row contains 4 elements.

Unlike a regular rectangular array, a jagged array does not have the same number of columns in every row.

## 2. Understanding the Structure

Consider the following jagged array:

```java
int[][] arr = {
    {1, 2, 3},
    {4, 5},
    {6, 7, 8, 9}
};
```

Its structure looks like this:

| Row Index | Elements | Row Length |
|---|---|---:|
| 0 | 1, 2, 3 | 3 |
| 1 | 4, 5 | 2 |
| 2 | 6, 7, 8, 9 | 4 |

Notice that each row has a different length.

## 3. Declaring and Creating a Jagged Array

We can declare and create a jagged array in two steps.

### Step 1: Declare and Create the Rows

```java
int[][] arr = new int[3][];
```

This creates an outer array containing 3 row references.

Initially, each row reference is `null`.

### Step 2: Create Each Row Separately

```java
arr[0] = new int[3];
arr[1] = new int[2];
arr[2] = new int[4];
```

Now:
- Row 0 can store 3 elements.
- Row 1 can store 2 elements.
- Row 2 can store 4 elements.

The complete example:

```java
public class Main {
    public static void main(String[] args) {

        int[][] arr = new int[3][];

        arr[0] = new int[3];
        arr[1] = new int[2];
        arr[2] = new int[4];

        System.out.println("Rows: " + arr.length);

        for (int i = 0; i < arr.length; i++) {
            System.out.println("Row " + i +
                               " Length: " + arr[i].length);
        }
    }
}
```

### Output

```text
Rows: 3
Row 0 Length: 3
Row 1 Length: 2
Row 2 Length: 4
```

## 4. Initializing a Jagged Array Directly

We can also initialize a jagged array directly using curly braces.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] arr = {
            {10, 20, 30},
            {40, 50},
            {60, 70, 80, 90}
        };

        for (int i = 0; i < arr.length; i++) {

            for (int j = 0; j < arr[i].length; j++) {

                System.out.print(arr[i][j] + " ");
            }

            System.out.println();
        }
    }
}
```

### Output

```text
10 20 30
40 50
60 70 80 90
```

### Explanation

- The outer array contains three rows.
- Each row is initialized with a different number of elements.
- The nested loops print all elements.
- `arr[i].length` determines how many elements are present in the current row.

## 5. Accessing Elements in a Jagged Array

We access elements using two indices:

```java
arr[rowIndex][columnIndex];
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] arr = {
            {10, 20, 30},
            {40, 50},
            {60, 70, 80, 90}
        };

        System.out.println(arr[0][2]);
        System.out.println(arr[1][1]);
        System.out.println(arr[2][3]);
    }
}
```

### Output

```text
30
50
90
```

Remember that the column index must be valid for the selected row.

For example, `arr[1][2]` is invalid because row 1 contains only two elements.

## 6. Updating Elements in a Jagged Array

We can update elements using their row and column indices.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[][] arr = {
            {10, 20, 30},
            {40, 50},
            {60, 70, 80, 90}
        };

        arr[0][1] = 100;
        arr[1][0] = 200;
        arr[2][3] = 300;

        for (int[] row : arr) {
            System.out.println(Arrays.toString(row));
        }
    }
}
```

### Output

```text
[10, 100, 30]
[200, 50]
[60, 70, 80, 300]
```

## 7. Traversing a Jagged Array Using Nested Loops

The most important rule when traversing a jagged array is to use the length of the current row.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] arr = {
            {1, 2, 3},
            {4, 5},
            {6, 7, 8, 9}
        };

        for (int i = 0; i < arr.length; i++) {

            for (int j = 0; j < arr[i].length; j++) {

                System.out.print(arr[i][j] + " ");
            }

            System.out.println();
        }
    }
}
```

### Output

```text
1 2 3
4 5
6 7 8 9
```

### Explanation

The outer loop:

```java
for (int i = 0; i < arr.length; i++)
```

Visits every row.

The inner loop:

```java
for (int j = 0; j < arr[i].length; j++)
```

Visits every element in the current row.

We use `arr[i].length` instead of a fixed column count because different rows have different lengths.

## 8. Taking User Input in a Jagged Array

We can take the number of elements in each row from the user.

### Example

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of rows: ");
        int rows = sc.nextInt();

        int[][] arr = new int[rows][];

        for (int i = 0; i < rows; i++) {

            System.out.print("Enter number of elements in row " +
                             i + ": ");

            int columns = sc.nextInt();

            arr[i] = new int[columns];

            System.out.println("Enter elements:");

            for (int j = 0; j < columns; j++) {
                arr[i][j] = sc.nextInt();
            }
        }

        System.out.println("Jagged Array:");

        for (int i = 0; i < arr.length; i++) {

            for (int j = 0; j < arr[i].length; j++) {

                System.out.print(arr[i][j] + " ");
            }

            System.out.println();
        }

        sc.close();
    }
}
```

### Sample Input

```text
3
3
10 20 30
2
40 50
4
60 70 80 90
```

### Output

```text
Enter number of rows: 3
Enter number of elements in row 0: 3
Enter elements:
Enter number of elements in row 1: 2
Enter elements:
Enter number of elements in row 2: 4
Enter elements:
Jagged Array:
10 20 30
40 50
60 70 80 90
```

### Explanation

1. We take the number of rows.
2. We create the outer array.
3. For each row, we take its required length.
4. We create that row using `new int[columns]`.
5. We take input for each element.
6. Finally, we print the complete jagged array.

## 9. Calculating the Sum of Each Row

We can calculate the sum of every row independently.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] arr = {
            {10, 20, 30},
            {40, 50},
            {60, 70, 80, 90}
        };

        for (int i = 0; i < arr.length; i++) {

            int sum = 0;

            for (int j = 0; j < arr[i].length; j++) {
                sum += arr[i][j];
            }

            System.out.println("Row " + i + " Sum = " + sum);
        }
    }
}
```

### Output

```text
Row 0 Sum = 60
Row 1 Sum = 90
Row 2 Sum = 300
```

## 10. Jagged Array vs Rectangular Array

| Rectangular Array | Jagged Array |
|---|---|
| Every row has the same length | Rows can have different lengths |
| Forms a regular table | Forms an irregular structure |
| Example: `new int[3][4]` | Example: `new int[3][]` followed by separate row creation |
| Useful for fixed-size matrices | Useful when each row needs a different number of elements |

## 11. Real-World Applications

Jagged arrays are useful when different groups contain different amounts of data.

Examples:

1. **Student marks:** Different students may take different numbers of subjects.
2. **Class schedules:** Different days may have different numbers of classes.
3. **Seating arrangements:** Different rows may contain different numbers of seats.
4. **Monthly records:** Different categories may contain different numbers of entries.

## 12. Important Rules

1. A jagged array is an array of arrays.
2. Each row can have a different length.
3. We can create each row separately.
4. `arr.length` gives the number of rows.
5. `arr[i].length` gives the length of row `i`.
6. Use nested loops to traverse all elements.
7. Always check the current row's length before accessing an element.
8. A row that has not been initialized may still be `null`.

## 13. Common Mistakes

### Mistake 1: Using a Fixed Column Length

Incorrect:

```java
for (int i = 0; i < arr.length; i++) {

    for (int j = 0; j < 3; j++) {
        System.out.print(arr[i][j] + " ");
    }
}
```

This may cause an `ArrayIndexOutOfBoundsException` if a row contains fewer than three elements.

Correct:

```java
for (int i = 0; i < arr.length; i++) {

    for (int j = 0; j < arr[i].length; j++) {
        System.out.print(arr[i][j] + " ");
    }
}
```

### Mistake 2: Accessing an Uninitialized Row

```java
int[][] arr = new int[3][];

System.out.println(arr[0].length);
```

This causes a `NullPointerException` because `arr[0]` has not been initialized.

Correct:

```java
int[][] arr = new int[3][];

arr[0] = new int[2];

System.out.println(arr[0].length);
```

### Mistake 3: Confusing the Outer Array Length with Row Length

```java
arr.length
```

Returns the number of rows, not the number of elements in a particular row.

Use:

```java
arr[i].length
```

to get the length of row `i`.

## 14. Summary

- A jagged array is a multidimensional array with rows of different lengths.
- Java supports jagged arrays because multidimensional arrays are arrays of arrays.
- Each row can be created separately.
- We use `arr.length` to find the number of rows.
- We use `arr[i].length` to find the length of a particular row.
- Nested loops are useful for traversing jagged arrays.
- Always check whether a row has been initialized before accessing it.

## 15. Previous and Next Topics

**Previous:** [Two-Dimensional Arrays](23-Two-Dimensional-Arrays.md)

**Next:** [Arrays Class](25-Arrays-Class.md)
