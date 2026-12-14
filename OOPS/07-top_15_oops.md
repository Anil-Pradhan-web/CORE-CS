### Q1. What is the difference between Procedural Programming and Object-Oriented Programming (OOP), and what problem does OOP solve?

Procedural Programming and Object-Oriented Programming are two different programming approaches.

**Procedural Programming** focuses on functions and step-by-step instructions. Data and functions are generally managed separately. For example, in C, we write functions to perform operations on data.

**Object-Oriented Programming (OOP)** organizes code around objects, which combine data and the methods that operate on that data. It is based on four main principles: Encapsulation, Inheritance, Polymorphism, and Abstraction.

The main problem OOP solves is managing complexity in large software applications. In procedural programming, as applications grow, code can become difficult to maintain, reuse, and modify.

OOP helps by keeping related data and functionality together, improving code reusability, modularity, and maintainability.

For example, in a banking application, we can create an `Account` class containing data like balance and methods like `deposit()` and `withdraw()`.

**In short, procedural programming focuses on functions, while OOP focuses on objects, making large applications easier to organize, extend, and maintain.**

---

### Q2. What are the four pillars of OOP?

The four pillars of Object-Oriented Programming are Encapsulation, Abstraction, Inheritance, and Polymorphism. They help make software more organized, reusable, secure, and maintainable.

1. **Encapsulation:** It means bundling data and methods into a single unit, usually a class, and restricting direct access to data using access modifiers. For example, keeping a bank account balance private and modifying it through methods.
2. **Abstraction:** It means hiding internal implementation details and exposing only essential functionality. For example, when we use an ATM, we interact with simple options without knowing its internal processing.
3. **Inheritance:** It allows one class to acquire properties and methods from another class, promoting code reusability. For example, a `Car` class can inherit common features from a `Vehicle` class.
4. **Polymorphism:** It means one interface or method can have different implementations. For example, a `draw()` method can behave differently for Circle and Rectangle objects.

**In short, Encapsulation protects data, Abstraction hides complexity, Inheritance promotes reusability, and Polymorphism provides flexibility.**

---

### Q3. What is the actual difference between Encapsulation and Data Abstraction?

Encapsulation and Abstraction are two important OOP concepts, but they solve different problems.

**Encapsulation** means bundling data and methods together inside a class and controlling access to that data. Its main purpose is data protection and controlled modification.

**Abstraction** means hiding internal implementation details and exposing only the essential functionality. Its main purpose is reducing complexity and showing the user only what they need.

For example, consider a Bank Account class:

- **Encapsulation:** The account balance is declared private, and users can modify it only through methods like `deposit()` and `withdraw()`.
- **Abstraction:** The user simply calls `withdraw()`. They don't need to understand the internal steps, such as balance validation and transaction processing.

So, the main difference is that **Encapsulation focuses on how data is protected, whereas Abstraction focuses on what functionality is exposed and how implementation complexity is hidden.**

---

### Q4. What is the difference between a Class and an Object, and how is memory allocated for each?

A **Class** is a blueprint or template that defines the properties and behaviours of objects, whereas an **Object** is an actual instance of a class.

For example, consider a `Student` class with properties like name, roll number, and methods like `study()`. When we create multiple students, each student is a separate object with its own instance data.

Regarding memory allocation:

- **Class:** In languages like Java, class metadata is stored in JVM method area, commonly implemented using Metaspace. Static fields are associated with the class.
- **Object:** Objects are generally allocated in Heap memory. Each object gets its own instance variables, while methods are shared through the class definition.

For example, if we create three Student objects, each object has its own name and roll number, but they share the same class-defined methods.

**In short, a class defines the structure, while objects occupy memory for their individual data.**

---

### Q5. What are Access Specifiers (`public`, `private`, `protected`), and how do they enforce data hiding?

Access specifiers are keywords in OOP that define the visibility and accessibility of class members, such as variables and methods. They help implement encapsulation and data hiding.

There are three commonly used access specifiers:

1. **Public:** Members can be accessed from anywhere in the program, provided the object or class is accessible.
2. **Private:** Members can be accessed only within the class where they are declared. They cannot be directly accessed from outside the class.
3. **Protected:** Members can be accessed within the same class and its subclasses. Exact accessibility rules can vary by programming language.

For example, in a Bank Account class, we can declare the `balance` variable as private and provide public methods like `deposit()` and `withdraw()` to modify it safely.

This prevents external code from directly changing the balance and allows the class to validate every transaction.

**In short, access specifiers control visibility, and private and protected members help achieve data hiding by restricting direct access to internal data.**

---

### Q6. What is the difference between Compile-time Polymorphism and Runtime Polymorphism?

Polymorphism means one name or interface can represent different behaviours. It is mainly achieved through two approaches: compile-time polymorphism and runtime polymorphism.

**1. Compile-time Polymorphism:**

It is achieved through method overloading and, in languages like C++, operator overloading. The compiler determines which method to call based on the method signature, such as the number or types of parameters.

For example, an `add()` method can accept two integers or two floating-point numbers.

**2. Runtime Polymorphism:**

It is achieved through method overriding, where a child class provides its own implementation of a method inherited from the parent class. The method to execute is determined at runtime based on the actual object.

For example, a parent class `Animal` can have a `sound()` method, while `Dog` and `Cat` override it with their own implementations.

The main difference is that compile-time polymorphism uses static binding, whereas runtime polymorphism uses dynamic binding.

**In short, overloading is resolved at compile time, while overriding enables runtime method selection.**

---

### Q7. How does Runtime Polymorphism work under the hood (Virtual Functions, `vtable`, and `vptr` / Dynamic Dispatch)?

Runtime polymorphism in C++ is implemented using **virtual functions, vtables, and vptrs**. It allows the program to decide which method to execute at runtime based on the actual object type.

Here's how it works:

1. **Virtual Function:** When we declare a function as `virtual` in a base class, derived classes can override it.
2. **Vtable (Virtual Table):** The compiler typically creates a virtual table for each class containing virtual functions. It stores pointers to the appropriate function implementations.
3. **Vptr (Virtual Pointer):** Each polymorphic object typically contains a hidden pointer called a vptr, which points to its class's vtable.
4. **Dynamic Dispatch:** When we call a virtual function through a base-class pointer or reference, the program uses the vptr to access the vtable and selects the correct overridden function at runtime.

For example, if a base-class pointer points to a `Dog` object and we call `sound()`, the overridden `Dog::sound()` method executes instead of the base-class version.

**In short, vtable and vptr enable dynamic dispatch, allowing the correct overridden method to be selected at runtime.**

---

### Q8. What is the difference between an Abstract Class and an Interface, and when would you choose one over the other?

Both an **Abstract Class** and an **Interface** are used to achieve abstraction, meaning they define rules for child classes without giving full details everywhere. However, they differ in how much implementation and structure they provide.

1. **Abstract Class:** Can have both abstract methods (without body) and normal methods (with body). It can also have constructors and instance variables. A class can extend only **one** abstract class.
2. **Interface:** Acts like a pure contract that defines *what* a class must do. Its methods are abstract by default (though Java 8+ allows `default` and `static` methods), it cannot have constructors, and a class can implement **multiple** interfaces.

**When to choose which:**

- **Choose an Abstract Class** when classes are closely related (`is-a`) and want to share common code or fields. For example, a `Vehicle` abstract class can hold a `speed` variable and a common `fuelCheck()` method for `Car` and `Bike`, while leaving `start()` abstract.
- **Choose an Interface** when unrelated classes need to share a common capability or when you need multiple inheritance. For example, both `Bird` and `Airplane` can implement a `Flyable` interface with a `fly()` method, even though they have nothing else in common.

**In short, use an abstract class to share common code among related classes, and use an interface to define a common contract across any classes.**

---

### Q9. What is the Diamond Problem in Multiple Inheritance, and how do languages like C++, Java, or Python resolve it?

The **Diamond Problem** happens in multiple inheritance when a class inherits from two parent classes that both inherit from the same grandparent class, forming a diamond shape.

Suppose class `A` has a `show()` method, and both `B` and `C` inherit from `A` and define their own `show()`. When class `D` inherits from both `B` and `C`, calling `show()` on a `D` object creates ambiguity because the compiler doesn't know whether to use `B`'s version or `C`'s version (and in C++, `D` would even get two duplicate copies of `A`).

Different languages handle this differently:

1. **C++:** Solves it using **`virtual` inheritance** (`class B : virtual public A` and `class C : virtual public A`), which ensures `D` gets only one shared copy of `A`. If `B` and `C` both override `show()`, `D` must override it or specify `B::show()` explicitly.
2. **Java:** Avoids the problem for classes by **not allowing multiple inheritance of classes**. A class can only implement multiple interfaces, and if two interfaces have the same `default` method, Java forces the implementing class to override it and resolve the conflict (using `InterfaceName.super.method()` if needed).
3. **Python:** Resolves it automatically using **MRO (Method Resolution Order)** powered by the C3 Linearization algorithm. It creates a strict left-to-right lookup order (`D -> B -> C -> A`), so `B`'s method is picked first when `class D(B, C)` is declared.

For example, if `Printer` and `Scanner` both inherit from `Device`, an `AllInOne` machine inheriting from both would face the Diamond Problem when calling `Device`'s `powerOn()` method unless the language resolves the path.

**In short, the Diamond Problem is ambiguity caused by multiple inheritance from a shared ancestor, resolved via `virtual` inheritance in C++, interface overrides in Java, and MRO in Python.**

---

### Q10. What is the difference between Composition (`has-a`) and Inheritance (`is-a`), and why is Composition often preferred over Inheritance?

**Inheritance (`is-a`)** and **Composition (`has-a`)** are two ways to reuse code and connect classes.

1. **Inheritance (`is-a`):** One class extends another and inherits its properties and methods. For example, a `Car` **is a** `Vehicle`.
2. **Composition (`has-a`):** One class contains an object of another class as a field and uses its functionality. For example, a `Car` **has an** `Engine`.

**Why Composition is often preferred over Inheritance:**

- **Loose Coupling and Flexibility:** With composition, you can easily swap out parts (even at runtime), such as changing a `PetrolEngine` to an `ElectricEngine` inside `Car` without rewriting the `Car` class.
- **No Fragile Parent Dependency:** In inheritance, changing a method in the parent class can accidentally break child classes, and the child inherits everything even if it doesn't need all of it.
- **Avoids Single-Inheritance Limits:** Most languages like Java only allow extending one parent class, whereas with composition a class can hold as many helper objects as it needs.

For example, instead of making `Robot` inherit from `Walkable`, `Talkable`, and `Flyable` classes, it is much cleaner if `Robot` **has** a `MovementModule` and a `SpeechModule`.

**In short, Inheritance models a strict `is-a` hierarchy, while Composition models a flexible `has-a` relationship that keeps classes modular and loosely coupled.**

---

### Q11. What are Constructors and Destructors, and what are the different types of Constructors (Default, Parameterized, Copy)?

**Constructors** and **Destructors** are special methods that handle the creation and cleanup of objects.

**Constructor:** It is a special method called automatically when an object is created. It has the **same name as the class** and **no return type** (not even `void`). Its main job is to initialize the object's data.

There are three common types of constructors:

1. **Default Constructor:** Takes no arguments and sets default values for the object. If you don't write any constructor, languages like Java and C++ provide a basic one automatically.
2. **Parameterized Constructor:** Accepts parameters so you can pass custom values when creating the object.
3. **Copy Constructor:** Takes another object of the same class and creates a new object by copying its values. (C++ provides a default copy constructor, whereas in Java you write it manually.)

**Destructor:** It is a special method called automatically when an object is destroyed or goes out of scope, used to free resources like memory, files, or database connections. In C++, it looks like `~ClassName()`. In Java, there is no destructor because the **Garbage Collector (GC)** handles memory cleanup automatically.

For example, in a `Student` class, `Student()` sets `"Unknown"`, `Student("Aman", 101)` sets custom values, `Student(s1)` copies `s1`'s data into a new object, and in C++ `~Student()` cleans up when the object is no longer needed.

**In short, constructors initialize objects when they are created, while destructors (or garbage collection) clean up resources when objects are destroyed.**

---

### Q12. What is the difference between a Shallow Copy and a Deep Copy?

Shallow Copy and Deep Copy describe two ways of duplicating an object, especially when that object contains references to other objects or arrays.

1. **Shallow Copy:** Copies the object's top-level values, but for nested objects or arrays it only copies the **memory reference (address)**. This means the original and copied objects still share the **same** nested object in memory.
2. **Deep Copy:** Creates a completely independent duplicate by copying the object **and** creating brand-new copies of all nested objects inside it. Nothing is shared in memory.

For example, suppose a `Student` object has a `name` and an `Address` object (`city = "Delhi"`).

- In a **Shallow Copy**, `s2` gets its own `name`, but `s1` and `s2` point to the **same** `Address` object. If you change `s2`'s city to `"Mumbai"`, `s1`'s city also changes to `"Mumbai"`.
- In a **Deep Copy**, `s2` gets its own separate `Address` object. Changing `s2`'s city to `"Mumbai"` leaves `s1`'s city untouched as `"Delhi"`.

**In short, a shallow copy shares references to nested objects, whereas a deep copy creates completely independent copies of everything.**

---

### Q13. What is the difference between `static` variables/methods and instance variables/methods?

The difference comes down to whether a variable or method belongs to **each individual object** or is **shared across the entire class**.

1. **Instance Variables and Methods:**
   - Belong to a **specific object**. Every object gets its own separate copy of instance variables in heap memory.
   - Instance methods require an object to be called (`s1.showDetails()`) and can access both instance and `static` members.

2. **`static` Variables and Methods:**
   - Belong to the **class itself**, not to any single object. Only **one shared copy** of a `static` variable exists in memory for all objects.
   - `static` methods can be called directly using the class name (`Student.getCollege()`) without creating an object.
   - A `static` method cannot use `this` or directly access non-static (instance) variables because it doesn't belong to any specific object.

For example, in a `Student` class, `name` and `rollNo` are **instance variables** because every student has different values, whereas `collegeName` should be **`static`** because all students share the same college name.

**In short, instance members belong to individual objects, while `static` members belong to the class and are shared by all objects.**

---

### Q14. What are `this`, `super`, and `final` (or `friend` functions in C++), and why are they used?

These keywords control object references, inheritance behavior, immutability, and special access in OOP languages.

1. **`this`:** Refers to the **current object**. It is mainly used to clear up confusion when a parameter has the same name as an instance variable (like `this.name = name`), or to call another constructor in the same class.
2. **`super`:** Refers to the **immediate parent class** (in Java). It is used in a child class to call the parent's constructor (`super()`) or access a parent method/variable that was overridden by the child.
3. **`final`:** Restricts changes (in Java). A `final` variable becomes a constant whose value cannot change, a `final` method cannot be overridden by subclasses, and a `final` class (like `String`) cannot be inherited.
4. **`friend` function (C++):** A non-member function declared with the `friend` keyword inside a C++ class so it is allowed to access that class's `private` and `protected` members. It is commonly used in operator overloading or utility functions that compare two different classes.

For example, in a `Car` class extending `Vehicle`, `Car` uses `super(brand)` to initialize the parent's brand, `this.speed = speed` to set its own field, `final int MAX_SPEED = 200` so the limit never changes, and in C++ a `friend` function like `auditBalance(BankAccount)` can inspect a private balance without being a class member.

**In short, `this` points to the current object, `super` points to the parent class, `final` prevents modification, and C++ `friend` grants trusted external functions access to private data.**

---

### Q15. What are the SOLID principles, and how do they improve object-oriented design?

**SOLID** is a set of five object-oriented design principles that help developers write clean, flexible, and easy-to-maintain code as software grows.

1. **S — Single Responsibility Principle (SRP):** A class should have only **one job** and one reason to change. For example, instead of one `Invoice` class handling bill calculation, PDF printing, and database saving, split them into `Invoice`, `InvoicePrinter`, and `InvoiceRepository`.
2. **O — Open/Closed Principle (OCP):** Classes should be **open for extension, but closed for modification**. For example, to add `UPIPayment` alongside `CardPayment`, you create a new class implementing `Payment` instead of editing existing `if-else` payment code.
3. **L — Liskov Substitution Principle (LSP):** A child class should be able to replace its parent class safely without breaking the program. For example, if `Bird` has a `fly()` method, making `Penguin` inherit from `Bird` causes trouble because penguins cannot fly; separating flying birds prevents this bug.
4. **I — Interface Segregation Principle (ISP):** Don't force a class to implement methods it doesn't use — keep interfaces small and specific. For example, instead of one giant `Machine` interface with `print()`, `scan()`, and `fax()`, create separate `Printer` and `Scanner` interfaces so a basic printer isn't forced to implement `scan()`.
5. **D — Dependency Inversion Principle (DIP):** High-level classes should depend on **abstractions (interfaces)** rather than concrete low-level classes. For example, a `NotificationService` should depend on a `MessageSender` interface instead of hardcoding `EmailSender`, making it easy to switch to `SMSSender` later.

Together, these principles reduce tight coupling, stop small changes from breaking unrelated code, make unit testing easier, and keep large codebases organized.

**In short, the SOLID principles guide you to build modular, loosely coupled classes that are easy to understand, test, and extend without breaking existing code.**
