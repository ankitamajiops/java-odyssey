# Multidimensional Arrays in Java

## 1. Introduction

In Java, a multidimensional array is an array that contains other arrays as its elements.

So far, we have learned about one-dimensional arrays, which store elements in a single sequence.

For example:

```java
int[] numbers = {10, 20, 30, 40};
```

A multidimensional array allows us to organize data in multiple dimensions.

For example, we can represent data in rows and columns, just like a table.

Some real-world examples include:

- Student marks in different subjects.
- Monthly sales records.
- Seating arrangements.
- Matrices in mathematics.
- Game boards.

Java supports multidimensional arrays, including two-dimensional and three-dimensional arrays.

## 2. Understanding a Two-Dimensional Array

A two-dimensional array stores data in rows and columns.

Consider the following array:

```java
int[][] numbers = {
    {10, 20, 30},
    {40, 50, 60},
    {70, 80, 90}
};
```

We can visualize it as:

| Row | Column 0 | Column 1 | Column 2 |
|---|---:|---:|---:|
| 0 | 10 | 20 | 30 |
| 1 | 40 | 50 | 60 |
| 2 | 70 | 80 | 90 |

Here:
- The array contains 3 rows.
- Each row contains 3 elements.
- The first index represents the row.
- The second index represents the column.

For example:

```java
numbers[0][0] // 10
numbers[0][1] // 20
numbers[1][2] // 60
numbers[2][2] // 90
```

## 3. Declaration of a Multidimensional Array

We can declare a two-dimensional array using the following syntax:

```java
dataType[][] arrayName;
```

Example:

```java
int[][] matrix;
```

We can also declare arrays with more dimensions:

```java
int[][] matrix2D;
int[][][] matrix3D;
```

Here:
- `int[][]` represents a two-dimensional integer array.
- `int[][][]` represents a three-dimensional integer array.

The number of pairs of square brackets indicates the number of dimensions.

## 4. Creating a Two-Dimensional Array

We can create a two-dimensional array using the `new` keyword.

### Syntax

```java
dataType[][] arrayName = new dataType[rows][columns];
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] numbers = new int[3][4];

        System.out.println("Rows: " + numbers.length);
        System.out.println("Columns: " + numbers[0].length);
    }
}
```

### Output

```text
Rows: 3
Columns: 4
```

### Explanation

```java
int[][] numbers = new int[3][4];
```

- `3` represents the number of rows.
- `4` represents the number of columns.
- Each element is initially set to `0` because the array stores integers.

The expression `numbers.length` gives the number of rows.

The expression `numbers[0].length` gives the number of elements in the first row.

## 5. Initializing a Two-Dimensional Array

We can initialize a two-dimensional array directly using curly braces.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] matrix = {
            {1, 2, 3},
            {4, 5, 6},
            {7, 8, 9}
        };

        System.out.println(matrix[0][0]);
        System.out.println(matrix[1][1]);
        System.out.println(matrix[2][2]);
    }
}
```

### Output

```text
1
5
9
```

### Explanation

- `matrix[0][0]` accesses the first row's first element.
- `matrix[1][1]` accesses the second row's second element.
- `matrix[2][2]` accesses the third row's third element.

Remember that array indexing starts from `0`.

## 6. Accessing Elements of a Two-Dimensional Array

To access an element, we use two indices.

### Syntax

```java
arrayName[rowIndex][columnIndex];
```

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] numbers = {
            {10, 20, 30},
            {40, 50, 60}
        };

        System.out.println(numbers[0][1]);
        System.out.println(numbers[1][2]);
    }
}
```

### Output

```text
20
60
```

The first index selects the row, and the second index selects the element within that row.

## 7. Updating Elements of a Two-Dimensional Array

We can update an element by specifying its row and column indices.

### Example

```java
import java.util.Arrays;

public class Main {
    public static void main(String[] args) {

        int[][] numbers = {
            {10, 20, 30},
            {40, 50, 60}
        };

        numbers[0][1] = 100;
        numbers[1][2] = 200;

        for (int[] row : numbers) {
            System.out.println(Arrays.toString(row));
        }
    }
}
```

### Output

```text
[10, 100, 30]
[40, 50, 200]
```

### Explanation

- `numbers[0][1] = 100` updates the element in the first row and second column.
- `numbers[1][2] = 200` updates the element in the second row and third column.

## 8. Traversing a Two-Dimensional Array Using Nested Loops

We can use nested `for` loops to access every element.

A nested loop means one loop is written inside another loop.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] numbers = {
            {10, 20, 30},
            {40, 50, 60},
            {70, 80, 90}
        };

        for (int i = 0; i < numbers.length; i++) {

            for (int j = 0; j < numbers[i].length; j++) {

                System.out.print(numbers[i][j] + " ");
            }

            System.out.println();
        }
    }
}
```

### Output

```text
10 20 30
40 50 60
70 80 90
```

### Explanation

The outer loop:

```java
for (int i = 0; i < numbers.length; i++)
```

Controls the rows.

The inner loop:

```java
for (int j = 0; j < numbers[i].length; j++)
```

Controls the columns in the current row.

The statement:

```java
System.out.println();
```

Moves to the next line after printing one complete row.

## 9. Traversing Using Enhanced for Loops

We can also use nested enhanced `for` loops.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] numbers = {
            {10, 20, 30},
            {40, 50, 60},
            {70, 80, 90}
        };

        for (int[] row : numbers) {

            for (int num : row) {

                System.out.print(num + " ");
            }

            System.out.println();
        }
    }
}
```

### Output

```text
10 20 30
40 50 60
70 80 90
```

### Explanation

- The outer enhanced `for` loop visits each row.
- The inner enhanced `for` loop visits every element in that row.
- Each row is printed on a separate line.

## 10. Taking Input in a Two-Dimensional Array

We can use the `Scanner` class to take values from the user.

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
1 2 3 4 5 6
```

### Output

```text
Enter 6 elements:
Matrix:
1 2 3
4 5 6
```

### Explanation

1. We create a `Scanner` object.
2. We create a matrix with 2 rows and 3 columns.
3. Nested loops take input for every position.
4. Another pair of nested loops prints the matrix.

## 11. Finding the Sum of All Elements

We can calculate the sum of all elements in a two-dimensional array using nested loops.

### Example

```java
public class Main {
    public static void main(String[] args) {

        int[][] numbers = {
            {10, 20, 30},
            {40, 50, 60}
        };

        int sum = 0;

        for (int i = 0; i < numbers.length; i++) {

            for (int j = 0; j < numbers[i].length; j++) {

                sum += numbers[i][j];
            }
        }

        System.out.println("Sum = " + sum);
    }
}
```

### Output

```text
Sum = 210
```

### Explanation

The nested loops visit every element and add it to the `sum` variable.

The final result is the total of all elements in the matrix.

## 12. Important Rules

1. A multidimensional array is an array containing other arrays.
2. A two-dimensional array uses two pairs of square brackets: `int[][]`.
3. The first index represents the row.
4. The second index represents the column.
5. Array indexing starts from `0`.
6. `array.length` gives the number of rows in a two-dimensional array.
7. `array[row].length` gives the number of elements in that row.
8. Nested loops are commonly used to traverse multidimensional arrays.
9. Java multidimensional arrays are arrays of arrays, so different rows can have different lengths.

## 13. Common Mistakes

### Mistake 1: Using Only One Index

Incorrect when accessing an element of a two-dimensional array:

```java
System.out.println(matrix[1]);
```

This returns the entire row array, not one individual element.

To access a specific element:

```java
System.out.println(matrix[1][2]);
```

### Mistake 2: Confusing Rows and Columns

For:

```java
int[][] matrix = new int[3][4];
```

- `matrix.length` is `3`.
- `matrix[0].length` is `4`.

### Mistake 3: Accessing an Invalid Index

```java
int[][] matrix = new int[2][3];

System.out.println(matrix[2][0]);
```

This causes an `ArrayIndexOutOfBoundsException` because valid row indices are `0` and `1`.

### Mistake 4: Using the Wrong Loop Condition

For rows that may have different lengths, prefer:

```java
for (int i = 0; i < matrix.length; i++) {

    for (int j = 0; j < matrix[i].length; j++) {

        System.out.print(matrix[i][j] + " ");
    }
}
```

Using `matrix[i].length` ensures that the inner loop follows the length of the current row.

## 14. Summary

- Multidimensional arrays store data in multiple dimensions.
- A two-dimensional array organizes data into rows and columns.
- We use `int[][]` to declare an integer two-dimensional array.
- The first index represents the row, and the second represents the column.
- Nested loops are commonly used to traverse a two-dimensional array.
- We can take user input using `Scanner`.
- Java multidimensional arrays are arrays of arrays.

## 15. Previous and Next Topics

**Previous:** [Anonymous Arrays](21-Anonymous-Arrays.md)

**Next:** [Two-Dimensional Arrays](23-Two-Dimensional-Arrays.md)
