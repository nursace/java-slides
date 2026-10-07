# Introduction to Programming with Java

**Lab 04 — Encapsulation**  
*Aligned with Lecture 05 (`05-encapsulation-and-static.tex`). Code-writing practice.*

## Instructions

- Write a **model class** and a **demo** with `main` (two files), unless an exercise says otherwise.
- Fields that hold object state must be **`private`**. Outside code talks to the object only through methods.
- Use getters / setters / action methods as specified. Prefer **validation inside** the class, not in `main`.
- You may use `this` when parameter names match fields. `static` only where an exercise asks for it.
- Compile and run. Match sample **labels and line breaks** where given.
- Light hints only — **no full solutions**.

**Allowed reminders**

- Private field: `private Type name;`
- Getter: `public Type getName() { return name; }`
- Setter: validate, then assign (or refuse invalid values)
- Invariant: a rule that must stay true for every object (e.g. balance ≥ 0)

---

## Exercises

### Exercise 1 — Private fields and getters

Create `Person.java` with:

- Private fields: `String name`, `int age`
- Constructor `Person(String name, int age)` that sets both (no validation yet)
- `public String getName()`
- `public int getAge()`

Create `PersonDemo.java`. In `main`, construct at least two persons and print each with getters only — **do not** read fields directly from `main`.

**Sample:**

```text
Ada, age 21
Alan, age 19
```

**Hint:** After fields are `private`, `p.name` from another class will not compile.

---

### Exercise 2 — Setter with a rule

Extend `Person` (or a fresh copy) with:

```java
public void setAge(int age)
```

- If `age < 0` or `age > 150`, leave the field unchanged and print one line: `invalid age`.
- Otherwise update `age`.

In `main`: create a person, print age, call `setAge(25)`, print again, call `setAge(-3)`, print again.

**Sample:**

```text
age: 21
age: 25
invalid age
age: 25
```

**Hint:** Check the rule *before* assigning.

---

### Exercise 3 — Encapsulated `Temperature`

Create `Temperature.java` that stores degrees **Celsius** only:

- Private field: `double celsius`
- Constructor `Temperature(double celsius)` — if the value is below absolute zero in Celsius (`-273.15`), store `-273.15` instead
- `public double getCelsius()`
- `public double getFahrenheit()` — returns `celsius * 9.0 / 5.0 + 32.0`
- `public void setCelsius(double celsius)` — same absolute-zero clamp as the constructor

In `TemperatureDemo.main`, create one temperature at `20`, print Celsius and Fahrenheit, then `setCelsius(-300)` and print Celsius again.

**Sample shape:**

```text
C: 20.0
F: 68.0
C: -273.15
```

**Hint:** Keep the clamp in one private helper if you want to avoid duplicating the rule.

---

### Exercise 4 — `BankAccount` with invariants

Create `BankAccount.java` with:

- Private field: `double balance`
- Constructor `BankAccount(double start)` — if `start < 0`, store `0`
- `public double getBalance()` — **no** public setter for balance
- `public void deposit(double amount)` — add only if `amount > 0`; otherwise print `invalid deposit`
- `public boolean withdraw(double amount)` — if `amount > 0` and `amount <= balance`, subtract and return `true`; otherwise leave balance unchanged, print `withdraw refused`, return `false`

In `BankDemo.main`: start at `100`, deposit `40`, withdraw `30`, attempt withdraw `200`, attempt deposit `-5`, print final balance.

**Sample:**

```text
after deposit: 140.0
withdraw 30: true
withdraw refused
withdraw 200: false
invalid deposit
balance: 110.0
```

**Hint:** Balance changes only through `deposit` / `withdraw` so the invariant “balance ≥ 0” stays under the class’s control.

---

### Exercise 5 — Read-only vs mutable API

Create `Product.java` with:

- Private fields: `String id`, `String name`, `double price`
- Constructor sets all three. If `price < 0`, store `0`.
- Getters for all three fields
- `public void setPrice(double price)` — reject negatives (`invalid price`, leave unchanged); allow `0` and above
- **No** setters for `id` or `name` (they are fixed after construction)

In `ProductDemo.main`, create a product, try to change the price to a valid and an invalid value, and show that `id` / `name` are only readable.

**Sample shape:**

```text
P001 - Notebook @ 4.5
price: 5.0
invalid price
price: 5.0
```

**Hint:** Omitting a setter is a design choice — not every field needs one.

---

### Exercise 6 — Invariant: non-empty name

Create `Course.java` with:

- Private fields: `String code`, `String title`
- Constructor `Course(String code, String title)`
  - If `code` is `null` or blank after `trim()`, store `"UNKNOWN"`
  - If `title` is `null` or blank after `trim()`, store `"Untitled"`
  - Otherwise store the trimmed strings
- Getters for both
- `public void setTitle(String title)` — same blank rule as the constructor (keep previous title if invalid)
- `public String label()` returns `code + ": " + title`

In `CourseDemo.main`, construct with good data, with blank title, then call `setTitle("   ")` and print `label()` after each step.

**Sample:**

```text
CS101: Intro Java
CS102: Untitled
CS102: Untitled
```

**Hint:** Treat `null` and `""` / whitespace the same for this lab.

---

### Exercise 7 — Action methods, not raw field edits

Create `LightBulb.java` with:

- Private field: `boolean on` (start `false` in a no-arg constructor)
- `public boolean isOn()`
- `public void turnOn()`
- `public void turnOff()`
- `public void toggle()`
- **No** `setOn(boolean)`

In `LightDemo.main`, call the action methods in a short sequence and print `isOn()` after each change.

**Sample:**

```text
false
true
false
true
```

**Hint:** Callers describe *what happened* (`turnOn`), not *how the bit is stored*.

---

### Exercise 8 — Mini program: `Player` with capped health

Create `Player.java` with:

- Private fields: `String name`, `int health`, `int maxHealth`
- Constructor `Player(String name, int maxHealth)`
  - Store trimmed `name` (if blank, use `"Player"`)
  - If `maxHealth < 1`, use `1`
  - Set `health` equal to `maxHealth`
- `public String getName()`, `public int getHealth()`, `public int getMaxHealth()`
- `public void heal(int amount)` — add only if `amount > 0`; never exceed `maxHealth`
- `public void takeDamage(int amount)` — subtract only if `amount > 0`; never go below `0`
- `public boolean isAlive()` — `health > 0`
- `public void printStatus()` — one line: `<name> HP <health>/<maxHealth>`

In `GameDemo.main`: create a player with max 100, damage 30, heal 10, damage 90, print status and `isAlive()` along the way.

**Sample shape:**

```text
Hero HP 100/100
Hero HP 70/100
Hero HP 80/100
Hero HP 0/100
alive: false
```

**Hint:** Cap logic belongs in `heal` / `takeDamage`, not in `main`.

---

### Exercise 9 — Stretch (optional): `static` counter of instances

Add to `Player` (or a small class `TrackedItem`):

- A **private static** field `int created` counting how many objects were constructed
- Increment it in every constructor
- `public static int getCreatedCount()`

In `main`, create three objects and print the count (should be `3`). In a short comment: why is `created` `static` instead of an instance field?

---

## Mapping to Lecture 05

| Lab focus | Lecture topic |
|-----------|----------------|
| Ex 1–2 | `private` fields; getters/setters |
| Ex 3–4 | Controlled API; invariants |
| Ex 5–6 | What to expose vs hide; validation |
| Ex 7–8 | Action methods; realistic encapsulated state |
| Ex 9 | `static` vs instance (optional) |
