# OOP Basics, Class, Object & Constructors

> **Simple Definition:**
> **OOP (Object-Oriented Programming)** is a style of coding where we organize programs around **objects** (real things with data and actions) instead of just writing loose functions.

---

## 1. Real-World Example

Think of a **House Blueprint** and the **Real Houses** built from it:
- A builder draws **one blueprint** on paper. The blueprint says every house will have a `color` and a number of `rooms`, and a way to `showDetails()`.
- That blueprint itself is **not** a house you can live in — it is just a design (**Class**).
- Using that single blueprint, the builder constructs **3 real houses**: a small white house, a big blue house, and a copy of the blue house. Each real house is an **Object** with its own values.
- The setup work done the moment a house is built (like painting the default walls or setting the rooms) is the **Constructor**.

---

## 2. How It Works (Key Points)

### Procedural Programming vs OOP
| Feature | Procedural (e.g., C) | OOP (e.g., Java, C++) |
|---|---|---|
| **Main Focus** | Functions and step-by-step logic | Objects (data + methods together) |
| **Data Security** | Data is mostly open/global | Data can be hidden safely inside objects |
| **Code Reuse** | Limited (copy/call functions) | High (Inheritance, Classes) |
| **Best For** | Small scripts and simple tasks | Large, real-world software |

### Core Building Blocks
- **Class (Blueprint):** A template or design that defines what **attributes** (variables/data) and **methods** (functions/actions) an object will have. It takes no memory until an object is created.
- **Object (Real Instance):** A real entity created from a class using `new`. Each object gets its own copy of data in memory.
- **`this` Keyword:** Refers to the **current object**. It removes confusion when a parameter has the same name as the class variable (`this.color = color`).
- **Constructor:** A special method that runs **automatically** when you create an object.
  - Same name as the class and **no return type** (not even `void`).
  - **Default Constructor:** Takes no arguments; sets default values.
  - **Parameterized Constructor:** Takes inputs to set custom values.
  - **Copy Constructor:** Takes another object of the same class and copies its values (in Java, you write this yourself; C++ provides a default one).
- **Destructor / Garbage Collection:**
  - Cleans up memory when an object is no longer needed.
  - In **C++**, you write a **Destructor** (`~ClassName()`).
  - In **Java**, there is **no destructor** — the **Garbage Collector (GC)** automatically deletes unused objects in the background.

```text
  [ Class: House (Blueprint) ]
       ├── color, rooms
       └── showDetails()
              │
     ┌────────┴────────┐
     ▼                 ▼
[ Object: h1 ]    [ Object: h2 ]
  White, 2          Blue, 4
```

---

## 3. Code Example

```java
class House {
    String color;
    int rooms;

    // 1. Default Constructor (no parameters)
    House() {
        this.color = "White";
        this.rooms = 2;
    }

    // 2. Parameterized Constructor (custom values)
    House(String color, int rooms) {
        this.color = color; // 'this.color' = object variable, 'color' = parameter
        this.rooms = rooms;
    }

    // 3. Copy Constructor (copies values from another House object)
    House(House other) {
        this.color = other.color;
        this.rooms = other.rooms;
    }

    void showDetails() {
        System.out.println("Color: " + color + ", Rooms: " + rooms);
    }
}

public class Main {
    public static void main(String[] args) {
        House h1 = new House();          // Default Constructor
        House h2 = new House("Blue", 4); // Parameterized Constructor
        House h3 = new House(h2);        // Copy Constructor

        h1.showDetails();
        h2.showDetails();
        h3.showDetails();
    }
}
```

**Output:**
```text
Color: White, Rooms: 2
Color: Blue, Rooms: 4
Color: Blue, Rooms: 4
```

---

## 4. Quick Recap
- **Class = Blueprint (design)**, **Object = Real thing in memory** created using `new`.
- **Constructors** initialize objects automatically at creation (Default, Parameterized, Copy) and have no return type.
- **`this`** points to the current object; Java cleans unused objects automatically via **Garbage Collection** (no manual destructor).
