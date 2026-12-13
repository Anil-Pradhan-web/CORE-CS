# Important Keywords & Key Differences

> **Simple Definition:**
> Core keywords like **`static`**, **`final`**, and object relationships (**`IS-A` vs `HAS-A`**) control how memory, rules, and connections work across classes, while comparison tables keep confusing OOP pairs crystal clear.

---

## 1. `static` Keyword (Shared by Everyone)

**Real-World Example:**
Think of **Student ID Cards** in one college. Each student has their own `name` and `rollNo`, so those belong to each object. However, `collegeName` is the **same for all 1,000 students** — storing it 1,000 times wastes memory, so we make `collegeName` `static` (one shared copy).

- **Belongs to the Class, Not the Object:** Only **one copy** is created in memory and shared by all objects.
- **No Object Needed:** You can access it directly via `ClassName.variable` or `ClassName.method()`.
- **Rule:** A `static` method **cannot** use `this` or directly access non-static variables.

---

## 2. `final` Keyword (Cannot Be Changed)

**Real-World Example:**
Think of **Mathematical `PI = 3.14`** or a **Sealed Rulebook** — once set, no one is allowed to change or rewrite it.

- **`final` Variable:** Becomes a **constant** — value cannot be changed once assigned.
- **`final` Method:** **Cannot be overridden** by a child class.
- **`final` Class:** **Cannot be inherited** (extended) by any other class (example: Java's `String` class).

### Quick Code Example (`static` + `final`)
```java
class Student {
    static String college = "ABC Tech"; // Shared by all students
    final int rollNo;                   // Cannot change after set
    String name;

    Student(int rollNo, String name) {
        this.rollNo = rollNo;
        this.name = name;
    }

    static void showCollege() {
        System.out.println("College: " + college);
    }

    void showStudent() {
        System.out.println(rollNo + " - " + name + " (" + college + ")");
    }
}

public class Main {
    public static void main(String[] args) {
        Student.showCollege(); // Called without creating an object

        Student s1 = new Student(101, "Aman");
        Student s2 = new Student(102, "Riya");
        s1.showStudent();
        s2.showStudent();
    }
}
```

**Output:**
```text
College: ABC Tech
101 - Aman (ABC Tech)
102 - Riya (ABC Tech)
```

---

## 3. `IS-A` vs `HAS-A` Relationships

- **`IS-A` (Inheritance):** One class is a specific type of another class (`class Car extends Vehicle` → A Car **IS-A** Vehicle).
- **`HAS-A` (Association):** One class contains an object of another class (`Car` **HAS-A** `Engine`). It has two forms:
  - **Aggregation (Weak `HAS-A`):** **Library & Books** — if the library closes, books can still exist independently.
  - **Composition (Strong `HAS-A`):** **House & Rooms** (or **Car & Engine**) — if the house is destroyed, its rooms cannot exist alone.

```java
class Engine {
    void start() {
        System.out.println("Engine running...");
    }
}

class Car {
    private Engine engine = new Engine(); // Car HAS-A Engine

    void drive() {
        engine.start();
        System.out.println("Car is moving.");
    }
}
```

---

## 4. Must-Know Comparison Tables

### Class vs Object
| Feature | Class | Object |
|---|---|---|
| **What it is** | Blueprint / Template | Real instance of a class |
| **Memory** | Takes **no memory** when defined | Takes **memory** when created (`new`) |
| **Count** | Defined once | Can create many objects from one class |
| **Example** | `Car` design | Red Honda City, Blue Swift |

### Method Overloading vs Method Overriding
| Feature | Method Overloading | Method Overriding |
|---|---|---|
| **Polymorphism Type** | Compile-time (Static) | Runtime (Dynamic) |
| **Where it happens** | Inside the **same class** | Between **Parent & Child** classes |
| **Parameters** | Must be **different** | Must be **exact same** |
| **Return Type** | Can be same or different | Same (or covariant child type) |
| **`static`/`private`/`final`** | Can be overloaded | **Cannot** be overridden |

### Abstract Class vs Interface
| Feature | Abstract Class | Interface |
|---|---|---|
| **Keyword** | `extends` | `implements` |
| **Multiple Inheritance** | No (extend only **1** class) | Yes (implement **many** interfaces) |
| **Methods** | Abstract + normal methods | Abstract by default (`default`/`static` in Java 8+) |
| **Variables** | Normal, `static`, or `final` | Always `public static final` (constants) |
| **Constructor** | **Yes**, can have constructors | **No** constructors |

### Encapsulation vs Abstraction
| Feature | Encapsulation | Abstraction |
|---|---|---|
| **Main Goal** | **Data hiding / Security** | **Hiding complexity / Simplicity** |
| **Focuses on** | **How** data is protected safely | **What** the object does (not how) |
| **How achieved** | `private` variables + getters/setters | `abstract class` and `interface` |
| **Real-World Idea** | Bank account balance locked behind PIN | Pressing car brake without knowing hydraulics |

---

## 5. Quick Recap
- **`static`** = one shared copy for the whole class; **`final`** = locked (cannot change value, override method, or inherit class).
- **`IS-A`** = Inheritance (`extends`); **`HAS-A`** = using another object inside a class (Weak = Aggregation, Strong = Composition).
- Keep the **4 comparison tables** handy — they summarize the most common OOP distinctions in one glance.
