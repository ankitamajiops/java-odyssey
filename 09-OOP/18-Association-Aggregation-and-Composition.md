# Association, Aggregation and Composition in Java

## 1. Introduction

In Object-Oriented Programming, objects often interact with and depend on other objects.

These relationships help us represent real-world situations in Java programs.

Three important object relationships are:

1. Association
2. Aggregation
3. Composition

All three describe relationships between classes and their objects, but they differ in how strongly the objects depend on each other.

---

## 2. Association

**Association is a relationship between two separate classes whose objects interact with each other.**

It represents a general connection between objects.

### Real-World Example

Consider a teacher and a student.

- A teacher teaches students.
- A student learns from teachers.
- Both can exist independently.

This is an example of association.

### Example

```java
class Teacher {

    String name;

    Teacher(String name) {
        this.name = name;
    }

    void teach(Student student) {
        System.out.println(name + " teaches " + student.name);
    }
}

class Student {

    String name;

    Student(String name) {
        this.name = name;
    }
}

public class Main {

    public static void main(String[] args) {

        Teacher teacher = new Teacher("Mr. Sharma");
        Student student = new Student("Rahul");

        teacher.teach(student);
    }
}
```

**Output:**

```text
Mr. Sharma teaches Rahul
```

### Explanation

- `Teacher` and `Student` are separate classes.
- Their objects can exist independently.
- The `teach()` method connects the two objects during an interaction.
- The teacher object receives a student object as an argument.

This demonstrates association.

---

## 3. Types of Association

Association can be classified according to how many objects participate in the relationship.

### 3.1 One-to-One Association

One object is associated with one other object.

**Example:** A person has one passport in a simplified model.

### 3.2 One-to-Many Association

One object is associated with multiple objects.

**Example:** One teacher teaches multiple students.

### 3.3 Many-to-One Association

Multiple objects are associated with one object.

**Example:** Multiple students study in one classroom.

### 3.4 Many-to-Many Association

Multiple objects are associated with multiple other objects.

**Example:** Students can enroll in multiple courses, and each course can have multiple students.

---

## 4. Aggregation

**Aggregation is a specialized form of association that represents a weak whole-part relationship.**

In aggregation, one object contains or refers to another object, but the contained object can exist independently of the containing object.

### Real-World Example

Consider a department and its teachers.

- A department has teachers.
- Teachers can exist independently of a particular department.
- A teacher may move to another department.

This represents aggregation.

### Example

```java
class Teacher {

    String name;

    Teacher(String name) {
        this.name = name;
    }
}

class Department {

    String departmentName;
    Teacher teacher;

    Department(String departmentName, Teacher teacher) {
        this.departmentName = departmentName;
        this.teacher = teacher;
    }

    void display() {
        System.out.println("Department: " + departmentName);
        System.out.println("Teacher: " + teacher.name);
    }
}

public class Main {

    public static void main(String[] args) {

        Teacher t = new Teacher("Mr. Sharma");

        Department d = new Department("Computer Science", t);

        d.display();
    }
}
```

**Output:**

```text
Department: Computer Science
Teacher: Mr. Sharma
```

### Explanation

- `Teacher` is an independent class.
- The `Department` class stores a reference to a `Teacher` object.
- The teacher object is created separately.
- The teacher can exist even if the department object is no longer used.

This demonstrates aggregation.

**Important:** Java does not have a special aggregation keyword. Aggregation is represented through object references and the design of the classes.

---

## 5. Composition

**Composition is a strong form of association in which one object owns another object's lifecycle as part of the whole.**

The contained object is considered a part of the containing object.

### Real-World Example

Consider a house and its rooms in a simplified model.

- A house contains rooms.
- The rooms are modeled as parts of that particular house.
- Their lifecycle is managed as part of the house.

This represents composition.

### Example

```java
class Room {

    String roomName;

    Room(String roomName) {
        this.roomName = roomName;
    }

    void display() {
        System.out.println("Room: " + roomName);
    }
}

class House {

    private final Room room;

    House() {
        room = new Room("Bedroom");
    }

    void displayHouse() {
        System.out.println("House contains:");
        room.display();
    }
}

public class Main {

    public static void main(String[] args) {

        House house = new House();

        house.displayHouse();
    }
}
```

**Output:**

```text
House contains:
Room: Bedroom
```

### Explanation

- `House` creates and owns its `Room` object.
- The room is created inside the house constructor.
- The room reference is private, so outside code cannot directly replace it.
- The design treats the room as a part of the house.

This demonstrates a simple composition-style design.

**Important:** Java does not enforce composition automatically. It is a design relationship established through object creation, ownership, and lifecycle management.

---

## 6. Difference Between Association, Aggregation and Composition

| Feature | Association | Aggregation | Composition |
|---|---|---|---|
| Relationship | General connection | Weak whole-part relationship | Strong whole-part relationship |
| Ownership | Not necessarily present | Weak ownership | Strong ownership |
| Object independence | Objects are independent | Part can exist independently | Part's lifecycle is managed by the whole |
| Relationship strength | General | Weak | Strong |
| Example | Teacher and student | Department and teacher | House and room |

### Easy Way to Remember

- **Association:** Objects are connected.
- **Aggregation:** One object has another object, but both can exist independently.
- **Composition:** One object owns another object's lifecycle as part of itself.

---

## 7. UML Representation

UML (Unified Modeling Language) uses different symbols to represent these relationships.

<escape>
Association:      Class A -------- Class B

Aggregation:     Class A ◇------ Class B

Composition:     Class A ◆------ Class B
</escape>

### Explanation

- A plain line represents association.
- A hollow diamond represents aggregation.
- A filled diamond represents composition.

The diamond is placed near the whole or owner class.

---

## 8. Important Points to Remember

1. Association represents a general relationship between objects.
2. Aggregation is a specialized form of association.
3. Composition is a stronger whole-part relationship.
4. Association does not necessarily imply ownership.
5. Aggregated objects can exist independently of the containing object.
6. In composition, the whole manages the lifecycle of its parts.
7. Java does not provide special keywords for association, aggregation, or composition.
8. These relationships are represented through object references and class design.

---

## 9. Common Mistakes

### Mistake 1: Treating All Three Relationships as the Same

They represent different strengths and forms of relationships.

- Association: General connection.
- Aggregation: Weak whole-part relationship.
- Composition: Strong whole-part relationship.

### Mistake 2: Assuming Aggregation Requires a Special Java Keyword

There is no `aggregation` keyword in Java.

It is represented through object references and object design.

### Mistake 3: Assuming Composition Is Automatically Enforced

Java does not automatically destroy one object when another object is no longer referenced.

Composition is a design concept involving ownership and lifecycle management.

### Mistake 4: Confusing Inheritance with Association

Inheritance represents an IS-A relationship.

Association represents a HAS-A or uses relationship.

For example:

- `Dog extends Animal`: IS-A relationship.
- `Car has an Engine`: HAS-A relationship.

---

## 10. Best Practices

- Use association when two objects need to interact.
- Use aggregation when objects are related but can exist independently.
- Use composition when one object owns and manages the lifecycle of its parts.
- Keep object responsibilities clear.
- Avoid unnecessary dependencies between classes.
- Use meaningful class and variable names.

---

## 11. Summary

- Association represents a general connection between objects.
- Aggregation represents a weak whole-part relationship.
- Composition represents a strong whole-part relationship.
- Aggregated objects can exist independently.
- Composition models ownership and lifecycle dependency.
- Java represents these relationships using object references and class design.

**Remember:** Association is a general relationship, aggregation is a weak HAS-A relationship, and composition is a strong HAS-A relationship.

---

## Navigation

- Previous: [Multiple Inheritance Using Interfaces](17-Multiple-Inheritance-Using-Interfaces.md)
- Next: [Object Class and Its Methods](19-Object-Class-and-Its-Methods.md)
- [Back to OOP README](README.md)
