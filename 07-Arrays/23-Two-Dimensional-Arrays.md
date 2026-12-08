# Two-Dimensional Arrays in Java

## 1. Introduction

A two-dimensional array in Java is an array of arrays. It is commonly used to store data in rows and columns, similar to a table or matrix.

For example, we can use a two-dimensional array to store the marks of students in different subjects.

```java
int[][] marks = {
    {85, 90, 78},
    {88, 76, 92},
    {95, 89, 84}
};
```

This array contains:
- 3 rows representing 3 students.
- 3 columns representing 3 subjects.
- 9 total elements.

## 2. Understanding Rows and Columns

Consider this matrix:

```java
int[][] matrix = {
    {10, 20, 30},
    {40, 50, 60},
    {70, 80, 90}
};
```

Its structure is:

| Index | Column 0 | Column 1 | Column 2 |
|---|---:|---:|---:|
| Row 0 | 10 | 20 | 30 |
| Row 1 | 40 | 50 | 60 |
| Row 2 | 70 | 80 | 90 |

To access an element, we use:

```java
matrix[rowIndex][columnIndex];
```

Examples:

```java
matrix[0][0]; // 10
matrix[1][1]; // 50
matrix[2][0]; // 70
```

Remember:
- The first index selects the row.
- The second index selects the column.
- Array indexing starts from `0`.

## 3. Declaring and Creating a Two-Dimensional Array

### Declaration

```java
int[][] matrix;
```

### Creation

```java
matrix = new int[3][4];
```

### Declaration and Creation Together

```java
int[][] matrix = new int[3][4];
```

Here:
- `3` represents the number of rows.
- `4` represents the number of columns.
- All integer elements are initially `0`.

## 4. Initializing a Two-Dimensional Array

We can initialize the array directly using curly braces.

```java
int[][] matrix = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
```

We can also create the array first and assign values later:

```java
int[][] matrix = new int[2][2];

matrix[0][0] = 10;
matrix[0][1] = 20;
matrix[1][0] = 30;
matrix[1][1] = 40;
```

Both approaches are valid.

## 5. Accessing and Updating Elements

We can access or modify any element using its row and column indices.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] matrix = {
            {10, 20, 30},
            {40, 50, 60}
        };

        System.out.println("Before: " + matrix[0][1]);

        matrix[0][1] = 100;

        System.out.println("After: " + matrix[0][1]);
    }
}
```

### Output

```text
Before: 20
After: 100
```

The statement `matrix[0][1] = 100` updates the element in the first row and second column.

## 6. Finding the Number of Rows and Columns

Java provides the `length` field to find the size of an array.

For a two-dimensional array:

```java
matrix.length
```

gives the number of rows.

To find the number of elements in a particular row:

```java
matrix[rowIndex].length
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] matrix = {
            {10, 20, 30},
            {40, 50, 60}
        };

        System.out.println("Rows: " + matrix.length);
        System.out.println("Columns: " + matrix[0].length);
    }
}
```

### Output

```text
Rows: 2
Columns: 3
```

For a regular rectangular array, every row has the same number of columns.

## 7. Traversing a Two-Dimensional Array

We use nested loops to visit every element.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] matrix = {
            {1, 2, 3},
            {4, 5, 6},
            {7, 8, 9}
        };

        for (int i = 0; i < matrix.length; i++) {

            for (int j = 0; j < matrix[i].length; j++) {

                System.out.print(matrix[i][j] + " ");
            }

            System.out.println();
        }
    }
}
```

### Output

```text
1 2 3
4 5 6
7 8 9
```

### How It Works

- The outer loop controls the rows.
- The inner loop controls the columns.
- The inner loop completes one row before the outer loop moves to the next row.

## 8. Taking User Input in a Two-Dimensional Array

We can use the `Scanner` class to read matrix elements from the user.

### Example

```java
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int[][] matrix = new int[2][3];

        System.out.println("Enter 6 elements:");

        for (int i = 0; i < matrix.length; i++) {

            for (int j = 0; j < matrix[i].length; j++) {

                matrix[i][j] = sc.nextInt();
            }
        }

        System.out.println("Matrix:");

        for (int i = 0; i < matrix.length; i++) {

            for (int j = 0; j < matrix[i].length; j++) {

                System.out.print(matrix[i][j] + " ");
            }

            System.out.println();
        }

        sc.close();
    }
}
```

### Sample Input

```text
10 20 30
40 50 60
```

### Output

```text
Enter 6 elements:
Matrix:
10 20 30
40 50 60
```

## 9. Calculating the Sum of Each Row

We can calculate the sum of every row separately.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] matrix = {
            {10, 20, 30},
            {40, 50, 60},
            {70, 80, 90}
        };

        for (int i = 0; i < matrix.length; i++) {

            int sum = 0;

            for (int j = 0; j < matrix[i].length; j++) {

                sum += matrix[i][j];
            }

            System.out.println("Row " + i + " Sum = " + sum);
        }
    }
}
```

### Output

```text
Row 0 Sum = 60
Row 1 Sum = 150
Row 2 Sum = 240
```

Notice that `sum` is initialized inside the outer loop. This ensures that each row has its own sum.

## 10. Calculating the Sum of Each Column

We can also calculate the sum of every column.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] matrix = {
            {10, 20, 30},
            {40, 50, 60},
            {70, 80, 90}
        };

        for (int j = 0; j < matrix[0].length; j++) {

            int sum = 0;

            for (int i = 0; i < matrix.length; i++) {

                sum += matrix[i][j];
            }

            System.out.println("Column " + j + " Sum = " + sum);
        }
    }
}
```

### Output

```text
Column 0 Sum = 120
Column 1 Sum = 150
Column 2 Sum = 180
```

Here:
- The outer loop selects a column.
- The inner loop visits every row in that column.

This example assumes that the array has at least one row and that all rows have the same length.

## 11. Finding the Largest Element in a Matrix

We can find the largest element using nested loops.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] matrix = {
            {10, 45, 30},
            {25, 60, 15},
            {70, 20, 50}
        };

        int max = matrix[0][0];

        for (int i = 0; i < matrix.length; i++) {

            for (int j = 0; j < matrix[i].length; j++) {

                if (matrix[i][j] > max) {
                    max = matrix[i][j];
                }
            }
        }

        System.out.println("Maximum = " + max);
    }
}
```

### Output

```text
Maximum = 70
```

The variable `max` stores the largest element found so far. Each element is compared with it.

## 12. Matrix Addition

We can add two matrices of the same dimensions.

Each element in the first matrix is added to the corresponding element in the second matrix.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] a = {
            {1, 2},
            {3, 4}
        };

        int[][] b = {
            {5, 6},
            {7, 8}
        };

        int[][] sum = new int[2][2];

        for (int i = 0; i < a.length; i++) {

            for (int j = 0; j < a[i].length; j++) {

                sum[i][j] = a[i][j] + b[i][j];
            }
        }

        System.out.println("Sum Matrix:");

        for (int i = 0; i < sum.length; i++) {

            for (int j = 0; j < sum[i].length; j++) {

                System.out.print(sum[i][j] + " ");
            }

            System.out.println();
        }
    }
}
```

### Output

```text
Sum Matrix:
6 8
10 12
```

**Important:** Matrix addition requires both matrices to have the same number of rows and columns.

## 13. Matrix Transpose

The transpose of a matrix is obtained by converting its rows into columns and its columns into rows.

For example:

Original matrix:

```text
1 2 3
4 5 6
```

Transpose:

```text
1 4
2 5
3 6
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] matrix = {
            {1, 2, 3},
            {4, 5, 6}
        };

        int rows = matrix.length;
        int columns = matrix[0].length;

        int[][] transpose = new int[columns][rows];

        for (int i = 0; i < rows; i++) {

            for (int j = 0; j < columns; j++) {

                transpose[j][i] = matrix[i][j];
            }
        }

        for (int i = 0; i < transpose.length; i++) {

            for (int j = 0; j < transpose[i].length; j++) {

                System.out.print(transpose[i][j] + " ");
            }

            System.out.println();
        }
    }
}
```

### Output

```text
1 4
2 5
3 6
```

The important statement is:

```java
transpose[j][i] = matrix[i][j];
```

It swaps the row and column positions when storing each element.

## 14. Important Rules

1. A two-dimensional array uses two pairs of square brackets.
2. The first index represents the row.
3. The second index represents the column.
4. `matrix.length` gives the number of rows.
5. `matrix[i].length` gives the length of row `i`.
6. Nested loops are commonly used to process all elements.
7. Matrix addition requires matching dimensions.
8. A matrix transpose exchanges row and column positions.
9. A two-dimensional array can contain rows of different lengths.

## 15. Common Mistakes

### Mistake 1: Using the Wrong Index

Incorrect:

```java
matrix[3][0];
```

If the matrix has only three rows, valid row indices are `0`, `1`, and `2`.

### Mistake 2: Confusing Row and Column Length

For:

```java
int[][] matrix = new int[3][4];
```

- `matrix.length` is `3`.
- `matrix[0].length` is `4`.

### Mistake 3: Resetting the Sum in the Wrong Place

For calculating row sums, initialize `sum` inside the outer loop.

```java
for (int i = 0; i < matrix.length; i++) {

    int sum = 0;

    for (int j = 0; j < matrix[i].length; j++) {
        sum += matrix[i][j];
    }
}
```

### Mistake 4: Assuming Every Row Has the Same Length

Java allows rows of different lengths. Always use `matrix[i].length` when traversing a potentially irregular array.

## 16. Summary

- A two-dimensional array stores data in rows and columns.
- Elements are accessed using `matrix[row][column]`.
- Nested loops are used to traverse the matrix.
- We can calculate row sums, column sums, and maximum values.
- Matrix addition requires matching dimensions.
- Transpose exchanges rows and columns.
- Java two-dimensional arrays can have rows of different lengths.

## 17. Previous and Next Topics

**Previous:** [Multidimensional Arrays](22-Multidimensional-Arrays.md)

**Next:** [Jagged Arrays](24-Jagged-Arrays.md)
