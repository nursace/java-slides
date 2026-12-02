# Introduction to Programming with Java

**Lab 07 — Exceptions**  
*Aligned with Lecture 09 (`09-exceptions.tex`). Code-writing practice.*

---

## Instructions

- Complete **all six** exercises. Prefer specific catch types and clear messages (`e.getMessage()` where useful).
- Use `try` / `catch` (and `finally` only if you need cleanup). Do not leave empty catch blocks.
- Exercise 6 needs network access and Java 11+ (`java.net.http.HttpClient`). If offline in class, still write the handlers and show what you can.
- Compile and run. Light hints only — **no full solutions**.

**Allowed reminders**

- `try { ... } catch (SomeException e) { ... }`
- `throw new IllegalArgumentException("reason");` (or a custom exception)
- Checked exceptions (e.g. `IOException`, `InterruptedException`) must be caught or declared with `throws`

---

## Exercises

### Exercise 1 — Division by zero

Write a small program that reads (or hard-codes) two integers and divides the first by the second.

- Put the division inside `try`
- `catch (ArithmeticException e)` when the divisor is `0` and print a clear message (e.g. `Cannot divide by zero`)
- On success, print the quotient

**Sample shape:**

```text
10 / 2 = 5
Cannot divide by zero
```

**Hint:** Integer division by zero throws `ArithmeticException` in Java (unlike floating-point infinity).

---

### Exercise 2 — `Scanner` and `InputMismatchException`

Using `java.util.Scanner`, ask the user to enter an integer.

- Read with `nextInt()` (or equivalent) inside `try`
- If the token is not a valid integer, catch `InputMismatchException` and print a clear message
- After a mismatch, clear the bad token (e.g. `scanner.next()`) if you loop; a single attempt is enough for this exercise

**Sample shape:**

```text
Enter an integer: abc
Not a valid integer
```

**Hint:** Import `java.util.InputMismatchException`. Mismatch does not consume the bad token by itself.

---

### Exercise 3 — Array index from the user

Create an array of **five** elements (any type/values). Ask the user for an index and print `array[index]`.

- Catch `ArrayIndexOutOfBoundsException` when the index is outside `0 .. 4`
- Print a clear message such as `Index out of range`

**Sample shape:**

```text
Enter index: 2
value: 30
Enter index: 9
Index out of range
```

**Hint:** Valid indices are `0` through `length - 1`.

---

### Exercise 4 — Read a text file

Write a program that reads text from a file (e.g. `data.txt` via `FileReader` / `Scanner` / `Files.readString`).

- Catch `FileNotFoundException` (or the broader `IOException` if your API throws that) and print a **clear** message that the file was not found / could not be opened
- On success, print the file contents (or the first few lines)

Demonstrate both: a path that exists, and a path that does not (or temporarily rename the file).

**Sample shape:**

```text
File not found: missing.txt
```

**Hint:** `FileNotFoundException` is checked — you must catch it or declare `throws` on `main`.

---

### Exercise 5 — `calculateSquareRoot` that throws

Implement:

```java
public static double calculateSquareRoot(int number)
```

- If `number < 0`, **throw** an exception (e.g. `IllegalArgumentException` with message `negative number: ` + number, or a small custom unchecked exception)
- Otherwise return `Math.sqrt(number)`

In `main`, call the method for a valid value and a negative value; catch the exception and print a clear message.

**Sample shape:**

```text
sqrt(9) = 3.0
Cannot compute square root: negative number: -4
```

**Hint:** `throw` exits the method immediately; handle the failure in `main`, not by returning a magic value.

---

### Exercise 6 — HTTP request with `HttpClient`

Using `java.net.http.HttpClient` and `HttpRequest` / `HttpResponse`, send a **GET** to a public API, for example:

- Weather: Open-Meteo (no key) — `https://api.open-meteo.com/v1/forecast?latitude=42.87&longitude=74.59&current_weather=true`
- Country: `https://restcountries.com/v3.1/name/kyrgyzstan`
- Random user: `https://randomuser.me/api/`

Handle at least these failure modes with clear messages:

1. **Invalid URL** — e.g. catch `IllegalArgumentException` / `URISyntaxException` when building the URI
2. **No internet / connection failure** — catch `IOException` (often wrapping `ConnectException`)
3. **Timeout** — configure `HttpClient` or request timeout (e.g. `HttpClient.newBuilder().connectTimeout(...)` and/or `HttpRequest` timeout); catch `HttpTimeoutException` or `IOException`
4. **Non-successful HTTP response** — if status code is not in the 2xx range, print the status code and do not pretend the body is OK

On success, print the status code and a short part of the body (first line or first ~200 characters is enough).

**Sample shape (success):**

```text
status: 200
body: {"latitude":42.87,...
```

**Sample shape (failure):**

```text
Request failed: connection error
```

or

```text
HTTP error: 404
```

**Hint:** Start from the official `HttpClient` examples. Declare `throws` or catch `IOException` and `InterruptedException`. Test one failure mode at a time (bad URL string, absurdly short timeout, path that returns 404).

---

## Done checklist

- [ ] Exercise 1: division catches `ArithmeticException` on divisor `0`
- [ ] Exercise 2: `Scanner` + `InputMismatchException`
- [ ] Exercise 3: five-element array + out-of-bounds index handled
- [ ] Exercise 4: file read + clear `FileNotFoundException` message
- [ ] Exercise 5: `calculateSquareRoot` throws on negative; handled in `main`
- [ ] Exercise 6: `HttpClient` GET with URL / network / timeout / non-2xx handling

---
