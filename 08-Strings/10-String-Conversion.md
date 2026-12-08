# String Conversion in Java

## 1. Introduction

String conversion means converting values from one data type to another or converting different types of values into Strings.

Java provides several ways to perform String conversion.

For example:

- Converting an integer into a String.
- Converting a double into a String.
- Converting a String into an integer.
- Converting a String into a double.
- Converting characters into a String.

String conversion is useful when working with user input, displaying data, performing calculations, and processing text.

## 2. Converting Primitive Data Types into Strings

Java provides two commonly used approaches:

1. `String.valueOf()`
2. `toString()`

### A. Using String.valueOf()

The `String.valueOf()` method converts different types of values into their String representation.

**Syntax:**

```java
String.valueOf(value);
```

**Example:**

```java
public class Main {
    public static void main(String[] args) {

        int number = 100;
        double price = 99.50;
        boolean result = true;

        String str1 = String.valueOf(number);
        String str2 = String.valueOf(price);
        String str3 = String.valueOf(result);

        System.out.println(str1);
        System.out.println(str2);
        System.out.println(str3);
    }
}
```

**Output:**

```text
100
99.5
true
```

**Explanation:**

- `String.valueOf(number)` converts the integer into a String.
- `String.valueOf(price)` converts the double into a String.
- `String.valueOf(result)` converts the boolean into a String.

### B. Using toString()

The `toString()` method can convert wrapper objects into Strings.

Primitive values cannot directly call `toString()`.

**Example:**

```java
public class Main {
    public static void main(String[] args) {

        Integer number = 100;
        Double price = 99.50;

        String str1 = number.toString();
        String str2 = price.toString();

        System.out.println(str1);
        System.out.println(str2);
    }
}
```

**Output:**

```text
100
99.5
```

**Important:** `Integer` and `Double` are wrapper classes. They represent primitive values as objects.

## 3. Converting String into int

Java provides the `Integer.parseInt()` method to convert a String containing a valid integer into an `int`.

**Syntax:**

```java
Integer.parseInt(string);
```

**Example:**

```java
public class Main {
    public static void main(String[] args) {

        String str = "250";

        int number = Integer.parseInt(str);

        System.out.println(number + 50);
    }
}
```

**Output:**

```text
300
```

**Explanation:**

- The String `"250"` is converted into the integer `250`.
- Now Java can perform arithmetic operations on it.
- Therefore, `250 + 50` gives `300`.

**Important:** If the String does not contain a valid integer, Java throws a `NumberFormatException`.

## 4. Converting String into double

The `Double.parseDouble()` method converts a String into a primitive `double`.

**Syntax:**

```java
Double.parseDouble(string);
```

**Example:**

```java
public class Main {
    public static void main(String[] args) {

        String str = "45.75";

        double number = Double.parseDouble(str);

        System.out.println(number + 10.25);
    }
}
```

**Output:**

```text
56.0
```

**Explanation:**

The String `"45.75"` is converted into the double value `45.75`.

Java then performs the addition.

## 5. Converting String into Other Primitive Types

Java provides different parsing methods for different primitive data types.

| Method | Conversion |
|---|---|
| `Integer.parseInt()` | String to `int` |
| `Double.parseDouble()` | String to `double` |
| `Float.parseFloat()` | String to `float` |
| `Long.parseLong()` | String to `long` |
| `Short.parseShort()` | String to `short` |
| `Byte.parseByte()` | String to `byte` |
| `Boolean.parseBoolean()` | String to `boolean` |

### Example

```java
public class Main {
    public static void main(String[] args) {

        String a = "100";
        String b = "25.5";
        String c = "true";

        int number = Integer.parseInt(a);
        double price = Double.parseDouble(b);
        boolean status = Boolean.parseBoolean(c);

        System.out.println(number);
        System.out.println(price);
        System.out.println(status);
    }
}
```

**Output:**

```text
100
25.5
true
```

**Note:** `Boolean.parseBoolean()` returns `true` only when the String equals `"true"` ignoring case. Other values produce `false`.

## 6. Using Integer.valueOf() and Double.valueOf()

Java also provides wrapper class methods that convert Strings into wrapper objects.

- `Integer.valueOf()` returns an `Integer` object.
- `Double.valueOf()` returns a `Double` object.

**Example:**

```java
public class Main {
    public static void main(String[] args) {

        String str1 = "500";
        String str2 = "45.5";

        Integer number = Integer.valueOf(str1);
        Double price = Double.valueOf(str2);

        System.out.println(number);
        System.out.println(price);
    }
}
```

**Output:**

```text
500
45.5
```

### Difference Between parseInt() and valueOf()

| Method | Returns |
|---|---|
| `Integer.parseInt()` | Primitive `int` |
| `Integer.valueOf()` | `Integer` object |
| `Double.parseDouble()` | Primitive `double` |
| `Double.valueOf()` | `Double` object |

Java can automatically unbox wrapper objects into their corresponding primitive values when needed.

## 7. Converting a Character into a String

A character can be converted into a String using `String.valueOf()`.

**Example:**

```java
public class Main {
    public static void main(String[] args) {

        char ch = 'A';

        String str = String.valueOf(ch);

        System.out.println(str);
    }
}
```

**Output:**

```text
A
```

## 8. Converting a String into a Character

To get a character from a String, use the `charAt()` method.

**Example:**

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java";

        char ch = str.charAt(0);

        System.out.println(ch);
    }
}
```

**Output:**

```text
J
```

**Explanation:**

- `charAt(0)` returns the character at index `0`.
- The first character of `"Java"` is `'J'`.

**Important:** `charAt()` returns a `char`, not a String.

## 9. Converting a String into a Character Array

The `toCharArray()` method converts a String into a character array.

**Syntax:**

```java
string.toCharArray();
```

**Example:**

```java
public class Main {
    public static void main(String[] args) {

        String str = "Java";

        char[] characters = str.toCharArray();

        for (char ch : characters) {
            System.out.println(ch);
        }
    }
}
```

**Output:**

```text
J
a
v
a
```

**Explanation:**

The String `"Java"` is converted into a character array containing four characters.

## 10. Converting a Character Array into a String

The `String` constructor can convert a character array into a String.

**Syntax:**

```java
new String(characterArray);
```

**Example:**

```java
public class Main {
    public static void main(String[] args) {

        char[] characters = {'J', 'a', 'v', 'a'};

        String str = new String(characters);

        System.out.println(str);
    }
}
```

**Output:**

```text
Java
```

## 11. Handling Invalid String Conversion

When converting a String into a number, the String must contain a valid numeric representation.

Otherwise, Java throws a `NumberFormatException`.

**Example:**

```java
public class Main {
    public static void main(String[] args) {

        String str = "Hello";

        try {
            int number = Integer.parseInt(str);
            System.out.println(number);
        } 
        catch (NumberFormatException e) {
            System.out.println("Invalid number format");
        }
    }
}
```

**Output:**

```text
Invalid number format
```

**Explanation:**

- `"Hello"` is not a valid integer.
- `Integer.parseInt()` cannot convert it.
- Java throws a `NumberFormatException`.
- The `catch` block handles the exception.

## 12. Important Points to Remember

1. `String.valueOf()` converts primitive values and other supported values into Strings.
2. `toString()` can convert objects into their String representation.
3. `Integer.parseInt()` converts a valid numeric String into an `int`.
4. `Double.parseDouble()` converts a valid numeric String into a `double`.
5. `Integer.valueOf()` returns an `Integer` object.
6. `Double.valueOf()` returns a `Double` object.
7. `charAt()` extracts a character from a String.
8. `toCharArray()` converts a String into a character array.
9. `new String(charArray)` converts a character array into a String.
10. Invalid numeric Strings can cause a `NumberFormatException`.

## 13. Conclusion

String conversion is an important concept in Java because programs often need to convert data between different types.

Methods such as `String.valueOf()`, `Integer.parseInt()`, `Double.parseDouble()`, and `toCharArray()` make these conversions easier.

Understanding these methods helps when working with user input, calculations, text processing, and data handling.

## Previous Topic

[09 - String Searching](09-String-Searching.md)

## Next Topic

[11 - String Traversal](11-String-Traversal.md)
