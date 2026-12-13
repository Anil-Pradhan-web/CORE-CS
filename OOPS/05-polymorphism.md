# Polymorphism

> **Simple Definition:**
> **Polymorphism** means **"many forms"** — the same method name performs different actions depending on the inputs passed or the object calling it.

---

## 1. Real-World Example

Think of a **Payment Button** in a shopping app (and a **Person's Roles**):
- In an app, you click the same **`pay()`** action — if you choose **UPI**, it opens a UPI PIN screen; if you choose **Card**, it checks card CVV and OTP. Same action name (`pay()`), different behavior!
- Similarly, **one person** behaves like a **Student** in college, an **Employee** in the office, and a **Friend** at home. One entity, many forms.

---

## 2. How It Works (Key Points)

Polymorphism has **2 main types**:

### 1. Compile-Time Polymorphism (Method Overloading)
- Happens inside the **same class**.
- **Same method name**, **different parameters** (different number, data type, or order of arguments).
- Decided by the compiler **before** the program runs (**Static Binding**).
- *Note: Changing only the return type is NOT overloading.*

### 2. Runtime Polymorphism (Method Overriding)
- Happens between **Parent and Child classes** (needs Inheritance).
- **Same method name AND exact same parameters**.
- Child class provides its own new version of the parent's method (`@Override`).
- Decided by the JVM **while** the program runs based on the **actual object** (**Dynamic Method Dispatch**).

```text
             [ Polymorphism ("Many Forms") ]
                 ┌────────────────────┴────────────────────┐
                 ▼                                         ▼
    Compile-Time (Overloading)                 Runtime (Overriding)
    - Same class                               - Parent & Child classes
    - Different parameters                     - Same parameters
    - Decided at compile time                  - Decided at runtime (actual object)
```

---

## 3. Code Example

```java
class Payment {
    // 1. Overloading (Compile-Time): same name, different parameters
    void makePayment(int amount) {
        System.out.println("Paid Rs." + amount + " using Cash.");
    }

    void makePayment(int amount, String coupon) {
        System.out.println("Paid Rs." + amount + " with coupon: " + coupon);
    }

    // Method to be overridden by child classes
    void pay() {
        System.out.println("Processing generic payment...");
    }
}

class UPIPayment extends Payment {
    // 2. Overriding (Runtime): same name & parameters, new behavior
    @Override
    void pay() {
        System.out.println("Paid via UPI.");
    }
}

class CardPayment extends Payment {
    @Override
    void pay() {
        System.out.println("Paid via Credit Card.");
    }
}

public class Main {
    public static void main(String[] args) {
        // Compile-Time Polymorphism (Overloading)
        Payment basic = new Payment();
        basic.makePayment(500);
        basic.makePayment(500, "SAVE50");

        // Runtime Polymorphism (Overriding)
        Payment p;
        p = new UPIPayment();
        p.pay(); // Calls UPIPayment's pay()

        p = new CardPayment();
        p.pay(); // Calls CardPayment's pay()
    }
}
```

**Output:**
```text
Paid Rs.500 using Cash.
Paid Rs.500 with coupon: SAVE50
Paid via UPI.
Paid via Credit Card.
```

---

## 4. Quick Recap
- **Polymorphism = One interface/name, many behaviors.**
- **Overloading (Compile-Time):** Same class, same name, **different parameters**.
- **Overriding (Runtime):** Parent-Child, same signature, **decided at runtime** by the actual object.
