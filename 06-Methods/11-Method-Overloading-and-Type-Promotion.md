# Method Overloading and Type Promotion in Java

## 1. Introduction

In Java, method overloading allows multiple methods to have the same name but different parameter lists.

Sometimes, the argument passed during a method call does not exactly match any available parameter type.

In such situations, Java may automatically convert the argument to another compatible type. This process is called **type promotion** or **primitive widening**.

Understanding type promotion helps us understand how Java selects overloaded methods.

## 2. What Is Type Promotion?

Type promotion is the automatic conversion of a value from a smaller compatible primitive data type to a larger primitive data type.

For example:

```java
int number = 10;
double result = number;
```

Here, the integer value `10` is automatically converted into a `double`.

**Output:**

```text
10.0
```

## 3. Primitive Widening Order

The commonly used primitive widening paths in Java are:

```text
byte → short → int → long → float → double
                 ↑
               char
```

Important points:

- `byte` can be promoted to `short`, `int`, `long`, `float`, or `double`.
- `short` can be promoted to `int`, `long`, `float`, or `double`.
- `char` can be promoted to `int`, `long`, `float`, or `double`.
- `int` can be promoted to `long`, `float`, or `double`.
- `long` can be promoted to `float` or `double`.
- `float` can be promoted to `double`.

**Note:** `boolean` cannot be converted to or from any numeric primitive type. Widening is not available in the reverse direction automatically.

## 4. Type Promotion in Method Overloading

Consider the following example:

```java
public class Main {

    static void display(double number) {
        System.out.println("Double: " + number);
    }

    public static void main(String[] args) {
        display(10);
    }
}
```

**Output:**

```text
Double: 10.0
```

**Explanation:**

1. The argument `10` is an integer.
2. The method expects a `double`.
3. Java automatically widens the integer to a double.
4. The `display(double number)` method is executed.

## 5. Exact Match Has Priority

When an exact matching overloaded method is available, Java generally selects it instead of widening the argument.

```java
public class Main {

    static void display(int number) {
        System.out.println("Integer method");
    }

    static void display(double number) {
        System.out.println("Double method");
    }

    public static void main(String[] args) {
        display(10);
    }
}
```

**Output:**

```text
Integer method
```

The argument is already an `int`, so Java selects the exact matching method.

## 6. Type Promotion When Multiple Methods Are Available

If an exact match is unavailable, Java can select a method using primitive widening.

```java
public class Main {

    static void display(long number) {
        System.out.println("Long method");
    }

    static void display(double number) {
        System.out.println("Double method");
    }

    public static void main(String[] args) {
        display(10);
    }
}
```

**Output:**

```text
Long method
```

**Explanation:**

- The argument `10` is an `int`.
- Both `long` and `double` can accept an `int` through widening.
- Widening from `int` to `long` is preferred over widening from `int` to `double`.
- Therefore, the `long` method is selected.

## 7. Type Promotion with char

A `char` can be promoted to an `int` or another wider numeric type.

```java
public class Main {

    static void display(int number) {
        System.out.println("Integer: " + number);
    }

    public static void main(String[] args) {
        char letter = 'A';

        display(letter);
    }
}
```

**Output:**

```text
Integer: 65
```

**Explanation:**

The character `'A'` has the numeric Unicode value `65`.

Java promotes the `char` argument to `int` and calls the integer method.

## 8. Method Overloading and Type Promotion Together

```java
public class Main {

    static void calculate(int a) {
        System.out.println("Integer: " + a);
    }

    static void calculate(long a) {
        System.out.println("Long: " + a);
    }

    static void calculate(double a) {
        System.out.println("Double: " + a);
    }

    public static void main(String[] args) {
        calculate(10);
        calculate(10L);
        calculate(10.5);
    }
}
```

**Output:**

```text
Integer: 10
Long: 10
Double: 10.5
```

**Explanation:**

- `10` is an `int`, so the integer method is selected.
- `10L` is a `long`, so the long method is selected.
- `10.5` is a `double` by default, so the double method is selected.

## 9. What Happens When Widening Is Not Possible?

Java does not automatically perform narrowing conversions to select an overloaded method.

For example:

```java
public class Main {

    static void display(byte number) {
        System.out.println(number);
    }

    public static void main(String[] args) {
        // display(10); // Compilation error
    }
}
```

The literal `10` is an `int` by default.

Java cannot automatically narrow an `int` to a `byte` during method invocation.

You can explicitly cast the value:

```java
display((byte) 10);
```

This is valid because the programmer explicitly requests the conversion. However, narrowing can lose information if the value is outside the target type's range.

## 10. Important Rules

1. Java prefers an exact matching method when one is available.
2. Primitive widening can be used when an exact match is unavailable.
3. Java does not automatically perform narrowing conversions during ordinary method invocation.
4. `char` can be promoted to `int`.
5. `boolean` cannot participate in numeric type promotion.
6. If multiple overloads are equally suitable, the compiler may report an ambiguous method call.
7. Method overloading is resolved at compile time.

## 11. Common Mistakes

### Mistake 1: Assuming narrowing happens automatically

Incorrect:

```java
static void display(byte number) {
    System.out.println(number);
}

public static void main(String[] args) {
    // display(10); // Compilation error
}
```

Correct:

```java
display((byte) 10);
```

### Mistake 2: Ignoring exact matches

When both `int` and `double` overloads exist, passing an integer selects the `int` overload rather than the `double` overload.

### Mistake 3: Assuming all conversions are allowed

Not every primitive type can be automatically converted into every other primitive type. Always check Java's widening rules.

## 12. Summary

Type promotion allows Java to automatically convert a primitive value to a compatible wider type.

During method overloading, Java first looks for an appropriate matching method and can use widening conversions when needed.

Understanding exact matches and primitive widening helps us predict which overloaded method Java will execute.

---

**Previous Topic:** [Method Overloading](10-Method-Overloading.md)

**Next Topic:** [Variable Scope](12-Variable-Scope.md)
