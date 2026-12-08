# Pass-by-Value in Java

## 1. Introduction

In Java, arguments are always passed to methods using a mechanism called **pass-by-value**.

Pass-by-value means that a copy of the argument's value is passed to the method.

The method works with that copied value rather than directly receiving the original variable.

Understanding this concept is important when working with primitive variables, objects, and methods.

## 2. What Is Pass-by-Value?

When we call a method and pass an argument, Java copies the argument's value into the corresponding parameter.

The method can use and modify its parameter without automatically changing the original variable.

### Example

```java
public class Main {

    static void change(int number) {
        number = 50;
    }

    public static void main(String[] args) {

        int value = 10;

        change(value);

        System.out.println("Value = " + value);
    }
}
```

**Output:**

```text
Value = 10
```

**Explanation:**

1. The variable `value` contains `10`.
2. The method `change()` is called with `value`.
3. A copy of `10` is passed into the parameter `number`.
4. The method changes its local parameter to `50`.
5. The original variable `value` remains `10`.

## 3. Pass-by-Value with Primitive Data Types

Primitive data types include:

- `byte`
- `short`
- `int`
- `long`
- `float`
- `double`
- `char`
- `boolean`

When primitive values are passed to a method, a copy of the actual value is passed.

### Example

```java
public class Main {

    static void update(int number) {
        number = 100;
        System.out.println("Inside method: " + number);
    }

    public static void main(String[] args) {

        int value = 25;

        update(value);

        System.out.println("Outside method: " + value);
    }
}
```

**Output:**

```text
Inside method: 100
Outside method: 25
```

The method modifies only its local copy of the primitive value.

## 4. Pass-by-Value with Objects

This is an important concept.

Java is still pass-by-value when objects are passed to methods.

However, when an object is passed, the value being copied is the object's reference.

This means the method receives a copy of the reference that points to the same object.

### Example: Modifying Object Data

```java
class Student {

    int marks = 80;
}

public class Main {

    static void updateMarks(Student s) {
        s.marks = 95;
    }

    public static void main(String[] args) {

        Student student = new Student();

        System.out.println("Before: " + student.marks);

        updateMarks(student);

        System.out.println("After: " + student.marks);
    }
}
```

**Output:**

```text
Before: 80
After: 95
```

**Explanation:**

1. A `Student` object is created.
2. The variable `student` stores a reference to that object.
3. When `student` is passed to `updateMarks()`, a copy of the reference is passed.
4. Both references point to the same object.
5. The method changes the object's `marks` field.
6. The change is visible through the original reference.

## 5. Reassigning an Object Reference Inside a Method

Although a method can modify an object's data, assigning a different object to the copied reference does not change the caller's reference.

### Example

```java
class Student {

    int marks;

    Student(int marks) {
        this.marks = marks;
    }
}

public class Main {

    static void changeStudent(Student s) {
        s = new Student(95);
    }

    public static void main(String[] args) {

        Student student = new Student(80);

        changeStudent(student);

        System.out.println(student.marks);
    }
}
```

**Output:**

```text
80
```

**Explanation:**

1. The original `student` reference points to an object whose marks are `80`.
2. A copy of that reference is passed to `changeStudent()`.
3. The local parameter `s` is reassigned to a new object.
4. The original `student` reference still points to the first object.
5. Therefore, the output remains `80`.

## 6. Difference Between Primitive and Object Arguments

| Primitive Argument | Object Argument |
|---|---|
| A copy of the primitive value is passed | A copy of the object reference is passed |
| Changes to the parameter do not change the original variable | Changes to the referenced object's mutable data can be visible to the caller |
| Reassigning the parameter does not affect the original variable | Reassigning the copied reference does not affect the caller's reference |

**Important:** Java does not use pass-by-reference. Even when objects are passed, the mechanism is pass-by-value.

## 7. Visual Understanding

### Primitive Value

```text
Original variable          Method parameter
      value                      number
       10  -------------------->   10

                         number = 50

      value                      number
       10                         50
```

The method changes its own copy.

### Object Reference

```text
Original reference          Copied reference
     student                     s
        \                         /
         \                       /
          ----> Same Object <----
                 marks = 80
```

Both references initially point to the same object.

Changing the object's data through either reference can be visible through the other.

## 8. Important Rules

1. Java always uses pass-by-value.
2. A copy of an argument's value is passed to a method.
3. Primitive arguments are passed as copies of their values.
4. Object arguments are passed as copies of their references.
5. A method can modify mutable object data through the copied reference.
6. Reassigning the copied reference does not change the caller's reference.
7. Passing an object does not mean Java uses pass-by-reference.

## 9. Common Mistakes

### Mistake 1: Thinking Java uses pass-by-reference for objects

Incorrect understanding:

"When an object is passed to a method, Java passes the original reference directly."

Correct understanding:

"Java copies the reference value and passes that copy to the method."

### Mistake 2: Thinking primitive values can be changed directly by a method

```java
static void update(int number) {
    number = 100;
}
```

This changes only the method's local parameter, not the original variable.

### Mistake 3: Confusing object modification with reference reassignment

These are different operations:

- `s.marks = 95;` modifies the object.
- `s = new Student(95);` changes only the local reference.

## 10. Summary

Java always follows pass-by-value.

For primitive variables, a copy of the value is passed to the method.

For objects, a copy of the reference is passed. This allows a method to modify the object's data, but reassigning the copied reference does not change the original reference held by the caller.

---

**Previous Topic:** [Variable Scope](12-Variable-Scope.md)

**Next Topic:** [Recursion](14-Recursion.md)
