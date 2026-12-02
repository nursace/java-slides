# Introduction to Programming with Java

**Lab 06 — Inheritance, Abstract Classes, and Interfaces**  
*Aligned with Lectures 07–08 (`07-inheritance-and-polymorphism.tex`, `08-abstract-classes-and-interfaces.tex`). Code-writing practice. One lab session covering inheritance, abstract classes, and interfaces.*
---

## Instructions

- Complete **all ten** exercises. Each names the types to create; put a small `main` (same class or a `*Demo` class) that shows the behaviour.
- Prefer **private** fields + constructors/getters. Mark overrides and interface methods with `@Override`.
- Inheritance = clear **is-a**. Interfaces = **can-do** capabilities. A class may `extends` one superclass and `implements` several interfaces.
- You may use arrays and `ArrayList` when useful (especially Exercises 8 and 10).
- Compile and run. Match sample **labels and line breaks** where given.
- Light hints only — **no full solutions**.

**Allowed reminders**

- `public class Duck implements Flyable, Swimmable { ... }`
- Abstract class: `public abstract class GameCharacter { ... }` — cannot `new` it
- Abstract method: no body; concrete subclasses must implement it
- Interface methods are `public` (and abstract by default at this course level)
- Polymorphism: variable type superclass/interface; object type concrete class

---

## Exercises

### Exercise 1 — `Flyable` and `Swimmable`

Create interfaces:

```java
public interface Flyable {
    void fly();
}

public interface Swimmable {
    void swim();
}
```

Create `Duck` that **implements both** `Flyable` and `Swimmable`. Create `Eagle` that implements **only** `Flyable`.

In a demo `main`: construct one duck and one eagle; call every method each class supports. Print short lines so you can see which actions run.

**Sample shape:**

```text
Duck flying
Duck swimming
Eagle flying
```

**Hint:** `Eagle` must not claim `Swimmable` unless it really implements `swim()`.

---

### Exercise 2 — `Readable` and `Writable`

Create interfaces `Readable` (e.g. `String read()`) and `Writable` (e.g. `void write(String text)`).

- `FileDocument` implements **both** — store text in a private field; `write` replaces/updates it; `read` returns the current text
- `ReadOnlyDocument` implements **only** `Readable` — set content via the constructor; no write API

In `main`, write then read a `FileDocument`, and only read a `ReadOnlyDocument`.

**Sample shape:**

```text
file: hello
readonly: syllabus week 6
```

**Hint:** If a type should not be modified after construction, do not implement `Writable`.

---

### Exercise 3 — Abstract `GameCharacter`

Create abstract class `GameCharacter` with:

- Private fields: `String name`, `int health`
- Constructor setting both (clamp `health` to at least `0` if you like)
- Getters for name and health
- `public abstract void attack()`

Implement concrete subclasses `Warrior`, `Mage`, and `Archer`. Each `attack()` prints a different one-line style (e.g. warrior melee, mage spell, archer shot) and may optionally reduce a hard-coded target’s HP in the message.

In `main`, create one of each and call `attack()` through `GameCharacter` variables or a list.

**Sample shape:**

```text
Warrior Ada swings a sword
Mage Lin casts a firebolt
Archer Sam looses an arrow
```

**Hint:** You cannot `new GameCharacter(...)` — only the concrete subclasses.

---

### Exercise 4 — Abstract `LibraryItem` with loan rules

Create abstract class `LibraryItem` with:

- Private fields: `String title`, `String id`
- Constructor + getters
- `public abstract int loanDays()` — normal loan length
- Optional: `public void printLoanPolicy()` that prints title, id, and `loanDays()`

Implement `Book`, `Magazine`, and `DVD` (or `Dvd`), each with its **own** loan days (e.g. book `21`, magazine `7`, DVD `3`).

In `main`, create one of each and print their loan policies.

**Sample shape:**

```text
Dune (B001): 21 days
Nature (M010): 7 days
Arrival (D003): 3 days
```

**Hint:** Shared fields/printing in the abstract class; only the loan rule differs.

---

### Exercise 5 — `Authentication` strategies

Create interface:

```java
public interface Authentication {
    boolean login(String credential);
}
```

Implement:

- `PasswordAuthentication` — succeeds when credential equals a stored password
- `PinAuthentication` — succeeds when credential equals a stored PIN string (e.g. `"1234"`)
- `BiometricAuthentication` — succeed on a simple rule you define (e.g. credential equals `"fingerprint-ok"`), and document it in a one-line comment

In `main`, try a correct and an incorrect credential for at least two of the strategies; print `login ok` / `login failed`.

**Sample shape:**

```text
password: login ok
password: login failed
pin: login ok
biometric: login ok
```

**Hint:** Same interface method; different classes, different rules — strategy-style polymorphism.

---

### Exercise 6 — `Notification` channels

Create interface `Notification` with `void sendMessage(String message)`.

Implement `EmailNotification`, `SMSNotification`, and `PushNotification`. Each `sendMessage` prints a labelled line (e.g. `EMAIL: ...`, `SMS: ...`, `PUSH: ...`).

In `main`, put all three in an `ArrayList<Notification>` (or an array) and send the same message through each.

**Sample shape:**

```text
EMAIL: Lab due Friday
SMS: Lab due Friday
PUSH: Lab due Friday
```

**Hint:** Loop on the interface type; each implementation formats the channel differently.

---

### Exercise 7 — Abstract `Transport`

Create abstract class `Transport` with:

- `public abstract void move()`
- `public abstract double getSpeed()` — km/h or any consistent unit

Implement `Bicycle`, `Bus`, and `Train`. `move()` prints how that transport moves; `getSpeed()` returns a sensible constant or field for that type.

In `main`, create one of each, call `move()`, and print speeds.

**Sample shape:**

```text
Bicycle pedals along the path
speed: 20.0
Bus drives the campus loop
speed: 40.0
Train runs the city line
speed: 120.0
```

**Hint:** Both methods are abstract — every concrete transport must supply both.

---

### Exercise 8 — `Sortable` for arrays and string lists

Create interface `Sortable` with a method that sorts data (choose a clear signature, e.g. `void sort()` on an object that wraps the data, **or** document a static-style design carefully).

Implement it in two ways:

1. For an **integer array** (e.g. class `IntArraySortable`) — sort ascending (bubble/selection/insertion is fine; or `Arrays.sort` if the lecturer allows)
2. For a **list of strings** (e.g. `StringListSortable` holding `ArrayList<String>`) — sort alphabetically

In `main`, show data before and after sorting for both implementations.

**Sample shape:**

```text
ints before: 3 1 2
ints after: 1 2 3
strings before: pear apple fig
strings after: apple fig pear
```

**Hint:** The interface is the contract; each implementation knows its own data structure.

---

### Exercise 9 — Abstract `Product` with price rules

Create abstract class `Product` with:

- Private fields: `String name`, `double price`
- Constructor + getters (reject negative `price` by storing `0` or throwing — pick one and stay consistent)
- `public abstract double calculateFinalPrice()`

Implement:

- `FoodProduct` — e.g. final price = price with a small discount (document the % in a comment)
- `ElectronicProduct` — e.g. price plus a tax percentage
- `ClothingProduct` — e.g. seasonal discount different from food

In `main`, create one of each and print name + final price.

**Sample shape** (numbers depend on your rules):

```text
Bread: 0.9
Laptop: 1150.0
Jacket: 40.0
```

**Hint:** Base `price` stays in `Product`; only `calculateFinalPrice()` encodes discount/tax.

---

### Exercise 10 — Mini school system (polymorphism)

Build a small school model:

1. Abstract class `User` with at least `String name` (and any shared fields you need) + an abstract `String role()` (or similar)
2. Subclasses `Student`, `Teacher`, and `Administrator` — each returns a distinct role string and may add one simple field/method (e.g. student id, teacher department)
3. Interfaces:
   - `Loggable` with e.g. `void log(String event)`
   - `Notifiable` with e.g. `void notify(String message)`
4. Make each concrete user implement **both** interfaces (printing labelled lines is enough)
5. In `main`, create an `ArrayList<User>` with at least one student, one teacher, and one administrator. Loop and:
   - print each `role()` / name
   - call `log` / `notify` through the interface types (cast, separate lists, or have `User` implement the interfaces)

**Sample shape:**

```text
Ada (Student)
log: Ada checked grades
notify: Ada: exam tomorrow
Lin (Teacher)
log: Lin submitted marks
notify: Lin: meeting at 15:00
Sam (Administrator)
log: Sam updated roster
notify: Sam: system maintenance
```

**Hint:** This exercise ties abstract classes, interfaces, and a polymorphic collection together — the point of Lectures 07–08 in one sketch.

---

## Done checklist

- [ ] Exercise 1: `Duck` implements both fly/swim; `Eagle` only fly
- [ ] Exercise 2: `FileDocument` read+write; `ReadOnlyDocument` read-only
- [ ] Exercise 3: abstract `GameCharacter`; Warrior, Mage, Archer
- [ ] Exercise 4: abstract `LibraryItem`; Book, Magazine, DVD loan rules
- [ ] Exercise 5: `Authentication` with password, PIN, biometric
- [ ] Exercise 6: `Notification` email / SMS / push via a collection
- [ ] Exercise 7: abstract `Transport`; Bicycle, Bus, Train
- [ ] Exercise 8: `Sortable` for int array and string list
- [ ] Exercise 9: abstract `Product` with three final-price rules
- [ ] Exercise 10: school `User` hierarchy + `Loggable` / `Notifiable` + polymorphic list

---
