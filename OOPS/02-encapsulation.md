# Encapsulation

> **Simple Definition:**
> **Encapsulation** means wrapping **data (variables)** and **methods (functions)** together inside a single class, and protecting the data from direct, unsafe access (**Data Hiding**).

---

## 1. Real-World Example

Think of an **ATM Machine / Bank Account** (or a **Medicine Capsule**):
- In a medicine capsule, different powders are packed safely inside one outer shell.
- In a bank account, your `balance` is kept **locked inside** (`private`). You cannot just walk into the bank database and write `balance = -5000` or `balance = 9999999`.
- To check or change your balance, you must use safe buttons/doors like `deposit()`, `withdraw()`, and `getBalance()`, which check rules first (like preventing negative amounts or over-withdrawal).

---

## 2. How It Works (Key Points)

- **Data Hiding:** Mark class variables as `private` so outside classes cannot modify them directly.
- **Controlled Access:** Provide `public` **Getter** (read value) and **Setter** (update value with validation checks) methods.
- **Access Modifiers in Java:**
  - `private`: Accessible **only** inside the same class.
  - `default` (no keyword): Accessible inside the **same package**.
  - `protected`: Accessible in the **same package + child classes** (even in other packages).
  - `public`: Accessible **from anywhere**.
- **Why Use It:** Prevents invalid data (e.g., negative age or negative salary), improves security, and lets you change internal logic later without breaking outside code.

```text
  Outside Code ──X──▶ [ private double balance ]   (Blocked!)
       │
       └──────▶ public deposit() / getBalance() ──▶ Safe Check ──▶ balance
```

---

## 3. Code Example

```java
class BankAccount {
    // Hidden data (cannot be accessed directly from outside)
    private double balance;

    BankAccount(double initialBalance) {
        if (initialBalance >= 0) {
            this.balance = initialBalance;
        }
    }

    // Public Setter-style method with validation
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            System.out.println("Deposited: " + amount);
        } else {
            System.out.println("Invalid amount!");
        }
    }

    // Public Getter
    public double getBalance() {
        return balance;
    }
}

public class Main {
    public static void main(String[] args) {
        BankAccount acc = new BankAccount(1000);

        // acc.balance = -500;  // ERROR: balance is private!
        acc.deposit(500);       // Valid
        acc.deposit(-200);      // Blocked by validation

        System.out.println("Current Balance: " + acc.getBalance());
    }
}
```

**Output:**
```text
Deposited: 500.0
Invalid amount!
Current Balance: 1500.0
```

---

## 4. Quick Recap
- **Encapsulation = Data + Methods in one class + Data Hiding.**
- Make fields **`private`** and expose controlled **`public` getters/setters** with validation.
- Main benefit: **Data security and integrity** (no random invalid values).
