# Inheritance

> **Simple Definition:**
> **Inheritance** allows a new class (**Child / Subclass**) to reuse the properties and methods of an existing class (**Parent / Superclass**), creating an **`IS-A` relationship**.

---

## 1. Real-World Example

Think of **Vehicles (Car & Bike)**:
- Every `Vehicle` has common things: a `brand` name and an ability to `startEngine()`.
- A `Car` **IS-A** `Vehicle`, and a `Bike` **IS-A** `Vehicle`.
- Instead of writing `brand` and `startEngine()` separately inside `Car` and `Bike`, we put them in `Vehicle` once. `Car` inherits them automatically and only adds what is special to a car (like `openSunroof()`).

---

## 2. How It Works (Key Points)

- Uses the **`extends`** keyword (`class Car extends Vehicle`).
- **`super` Keyword:** Used inside a child class to access the **parent class** (call parent constructor `super()` or parent method `super.startEngine()`).
- **Types of Inheritance:**
  1. **Single:** One Parent → One Child (`Vehicle → Car`).
  2. **Multilevel:** Chain (`Vehicle → Car → ElectricCar`).
  3. **Hierarchical:** One Parent → Multiple Children (`Vehicle → Car`, `Vehicle → Bike`).
  4. **Multiple:** Two Parents → One Child (`A, B → C`).
     - **Not supported with classes in Java** (supported only using **Interfaces**).
  5. **Hybrid:** Mix of two or more types above.
- **The Diamond Problem (Why Java blocks Multiple Inheritance with classes):**
  - If `B` and `C` both inherit from `A` and have different versions of `show()`, and `D` extends both `B` and `C`, Java gets confused about which `show()` `D` should use.

```text
   Single:         Multilevel:         Hierarchical:       Diamond Problem:
     [A]               [A]                 [A]                   [A]
      │                 │                 ┌─┴─┐                 ┌─┴─┐
      ▼                 ▼                 ▼   ▼                [B] [C]
     [B]               [B]               [B] [C]                └─┬─┘
                        │                                        [D] <-- Confusion!
                        ▼
                       [C]
```

---

## 3. Code Example

```java
// Parent Class
class Vehicle {
    String brand;

    Vehicle(String brand) {
        this.brand = brand;
    }

    void startEngine() {
        System.out.println(brand + " engine started.");
    }
}

// Child Class (Car IS-A Vehicle)
class Car extends Vehicle {
    int doors;

    Car(String brand, int doors) {
        super(brand); // Calls Parent (Vehicle) constructor
        this.doors = doors;
    }

    void openSunroof() {
        System.out.println(brand + " (" + doors + " doors): Sunroof opened.");
    }
}

public class Main {
    public static void main(String[] args) {
        Car myCar = new Car("Honda", 4);
        myCar.startEngine(); // Inherited from Vehicle
        myCar.openSunroof(); // Car's own method
    }
}
```

**Output:**
```text
Honda engine started.
Honda (4 doors): Sunroof opened.
```

---

## 4. Quick Recap
- **Inheritance = Code Reusability** using an **`IS-A`** relationship (`extends`).
- **`super`** lets a child class call its parent's constructor or methods.
- Java does **not** allow multiple inheritance with classes to avoid the **Diamond Problem** (use **interfaces** instead).
