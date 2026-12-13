# Abstraction

> **Simple Definition:**
> **Abstraction** means hiding complex internal details and showing **only the essential features** to the user (**what** something does, not **how** it does it).

---

## 1. Real-World Example

Think of **Driving a Car**:
- As a driver, you only use simple controls: the **steering wheel, accelerator, and brake pedal**.
- When you press the brake, the car stops. You do **not** need to know how brake fluid pressure, pipes, and brake pads work inside the wheels.
- The car hides all the messy engineering underneath and gives you a simple, clean set of actions to use.

---

## 2. How It Works (Key Points)

In Java, Abstraction is achieved in two ways:
- **`abstract class` (Partial to Full Abstraction: 0%–100%):**
  - Declared with the `abstract` keyword; **cannot create an object** of it directly.
  - Can contain **abstract methods** (no body, child class *must* implement them) AND **normal methods** (with body), plus constructors and variables.
  - A child class uses `extends` (only **1** abstract class can be extended).
- **`interface` (100% Abstraction Contract):**
  - Acts like a rulebook/contract of what a class must do.
  - Methods are `public abstract` by default (since Java 8, interfaces can also have `default` and `static` methods).
  - A class uses `implements` (a class can implement **multiple** interfaces).
- **Encapsulation vs Abstraction (Quick Hint):**
  - **Encapsulation** hides *data* for **security** (`private` + getters/setters).
  - **Abstraction** hides *implementation complexity* for **simplicity** (`abstract class` / `interface`).

```text
   User ──▶ pressBrake() [Simple Interface]
                │
                ▼ (Hidden Inside)
   [ Hydraulic pipes -> Caliper -> Brake pads -> Friction ]
```

---

## 3. Code Example

```java
// Interface: pure contract (100% abstraction)
interface MusicPlayer {
    void playMusic();
}

// Abstract class: mix of abstract rule + common method
abstract class Car {
    abstract void pressBrake(); // Only "what", no "how"

    void turnOnAC() {
        System.out.println("AC turned ON.");
    }
}

class Sedan extends Car implements MusicPlayer {
    // Providing the hidden "how"
    void pressBrake() {
        System.out.println("Hydraulic brakes applied -> Car stopped.");
    }

    public void playMusic() {
        System.out.println("Playing music via Bluetooth.");
    }
}

public class Main {
    public static void main(String[] args) {
        Car myCar = new Sedan();          // User only sees Car features
        myCar.turnOnAC();
        myCar.pressBrake();

        MusicPlayer player = new Sedan(); // User only sees MusicPlayer feature
        player.playMusic();
    }
}
```

**Output:**
```text
AC turned ON.
Hydraulic brakes applied -> Car stopped.
Playing music via Bluetooth.
```

---

## 4. Quick Recap
- **Abstraction** shows *what* an object can do and hides *how* it works internally.
- Achieved using **`abstract class`** (`extends`, single) and **`interface`** (`implements`, multiple).
- You **cannot instantiate** (`new`) an abstract class or an interface directly.
