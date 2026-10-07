# Introduction to Programming with Java

**Lab 05 — Arrays and ArrayList**  
*Aligned with Lecture 06 (`06-arraylist-and-oop-practice.tex`); also revisits plain arrays from Lecture 02. Code-writing practice.*

**Allowed reminders**

- Array: `int[] a = new int[5];` or `int[] a = {1, 2, 3};`
- Valid indices: `0 .. a.length - 1` — going past that throws
- `ArrayList<String> list = new ArrayList<>();` then `list.add("x");`
- `list.size()` grows/shrinks; `a.length` does not

---

## Exercises

### Exercise 1 — Create and print an array

Write a class `ArrayBasics`.

In `main`:

1. Create an `int[]` of length `5` with `new int[5]`
2. Fill it with `10, 20, 30, 40, 50` using a loop or direct assignments
3. Print every element on its own line, each prefixed with its index like `0: 10`

**Sample:**

```text
0: 10
1: 20
2: 30
3: 40
4: 50
```

**Hint:** After `new int[5]`, every slot starts at `0` until you assign.

---

### Exercise 2 — Read with a loop; find min and max

Write a class `MinMax`.

Hard-code an `int[]` such as `{4, -2, 9, 0, 7}`. Implement (as `static` methods or inline in `main`):

- Print the length
- Find and print the minimum
- Find and print the maximum

Do **not** assume the first element is positive. Use a loop; do not call `Arrays.sort` for this exercise.

**Sample:**

```text
length: 5
min: -2
max: 9
```

**Hint:** Initialise min/max to `values[0]`, then scan from index `1`.

---

### Exercise 3 — Index pitfalls (write + explain)

Write a class `IndexTrap`.

1. Create `String[] names = {"Ada", "Alan", "Grace"};`
2. Write a loop that prints all names safely.
3. Then deliberately attempt `System.out.println(names[3]);` inside a comment block — do **not** leave a crashing line active. Instead, in that comment (4–6 sentences), answer:
   - What exception would `names[3]` throw?
   - Why is `names.length` equal to `3` while the last valid index is `2`?
   - What goes wrong if a loop uses `i <= names.length` instead of `i < names.length`?

**Expected (from the safe loop only):**

```text
Ada
Alan
Grace
```

**Hint:** Length is a count; indices are zero-based positions.

---

### Exercise 4 — Copy vs alias for arrays

Write a class `ArrayAlias`.

In `main`:

```java
int[] a = {1, 2, 3};
int[] b = a;
b[0] = 99;
System.out.println(a[0]);
System.out.println(b[0]);
```

1. Run and confirm both print `99`.
2. Then create a **true copy**: a new array `c` of the same length, loop to copy each element from `a` into `c`, change `c[0]`, and show that `a[0]` no longer has to match.
3. In a short comment: why did `b = a` not copy the elements?

**Sample shape** (after the copy demo):

```text
alias a[0]: 99
alias b[0]: 99
after copy, a[0]: 99
after copy, c[0]: 1
```

(Adjust the last line if you set `c[0]` to something other than `1`.)

**Hint:** Array variables hold references, like objects.

---

### Exercise 5 — ArrayList basics: add, get, size

Write a class `ListBasics`.

In `main`:

1. Create `ArrayList<String> cities = new ArrayList<>();`
2. `add` at least four city names
3. Print `size()`
4. Print every city with a `for` loop using `get(i)` and `size()`

**Sample** (if you added Paris, Tokyo, Cairo, Lima):

```text
size: 4
0: Paris
1: Tokyo
2: Cairo
3: Lima
```

**Hint:** `get` uses the same zero-based indices as arrays.

---

### Exercise 6 — remove, set, and shifting indices

Write a class `ListEdit`.

Start with an `ArrayList<String>` containing `"A", "B", "C", "D", "E"`.

1. Print the list (all elements on one line, space-separated is fine)
2. `remove(2)` (removes `"C"`)
3. Print again and print `size()`
4. `set(1, "X")` (replace whatever is now at index `1`)
5. Print again
6. In a comment (3–5 sentences): after removing index `2`, what sits at index `2`, and why?

**Sample:**

```text
before: A B C D E
after remove: A B D E
size: 4
after set: A X D E
```

**Hint:** Removing from an `ArrayList` shifts later elements left; array length never shrinks that way.

---

### Exercise 7 — Array vs ArrayList for a growing list

Write a class `GrowCompare`.

Simulate recording scores one by one when you **do not** know the final count in advance.

1. With **only a plain array**: create `int[] scores = new int[3];`, “add” three scores by filling indices `0..2`. Then pretend a fourth score arrives — show (with code + a comment) that you must allocate a **new** larger array and copy the old values before storing the fourth score. Print all four.
2. With an **`ArrayList<Integer>`**: `add` the same four scores without manual resizing. Print `size()` and each value.

**Sample shape:**

```text
array copy: 10 20 30 40
list size: 4
list: 10 20 30 40
```

**Hint:** This is the main practical reason to prefer `ArrayList` when the count grows.

---

### Exercise 8 — ArrayList of objects

Reuse encapsulation ideas from Lab 05. Create `Book.java` with:

- Private fields: `String title`, `int pages`
- Constructor + getters
- `public String label()` returning `"<title> (<pages>p)"`

Create `Shelf.java` (or `ShelfDemo.java`) with `main` that:

1. Creates `ArrayList<Book> shelf`
2. Adds at least three books
3. Prints every `label()`
4. Removes the book at index `1`
5. Prints remaining labels and `shelf.size()`

**Sample shape:**

```text
Dune (412p)
1984 (328p)
Sapiens (443p)
--- after remove ---
Dune (412p)
Sapiens (443p)
size: 2
```

**Hint:** `shelf.get(i)` returns a `Book`; call methods on that reference.

---

### Exercise 9 — Mini program: grade roster

Create `Student.java` with private `String name`, `int grade` (0–100), constructor, getters, and a setter for `grade` that rejects values outside `0..100` (`invalid grade`, leave unchanged).

Create `RosterDemo.java` that:

1. Builds an `ArrayList<Student>` with at least four students (hard-coded is fine)
2. Prints each student as `name: grade`
3. Computes and prints the average grade (use a loop over the list)
4. Prints the names of everyone strictly above the average
5. Removes every student with grade strictly below `50` (careful with indices — see hint), then prints the remaining roster

**Sample shape** (numbers depend on your data):

```text
Ada: 90
Alan: 45
Grace: 78
Lin: 62
average: 68.75
above average: Ada Grace
--- after cleanup ---
Ada: 90
Grace: 78
Lin: 62
```

**Hint:** When removing while looping forward, indices shift — a safe pattern is to loop **backwards** from `size() - 1` down to `0`, or collect removals then remove in a second pass.

---

### Exercise 10 — Stretch (optional): contains and index search

Write a class `SearchTools`.

Implement:

```java
public static int indexOf(ArrayList<String> list, String target)
public static boolean contains(ArrayList<String> list, String target)
```

- `indexOf` returns the first index where `list.get(i).equals(target)`, or `-1` if missing
- `contains` returns `true` when `indexOf` is not `-1` (reuse `indexOf`)

Demonstrate with a small list in `main`. Do not use `list.indexOf` / `list.contains` from the library for this exercise — write the loops yourself.

---

## Submission (lecturer may adapt)

Submit `.java` sources (zip or as required). Put your name in a comment at the top of each file.

---

## Mapping to Lecture 06 (and array review)

| Lab focus | Topic |
|-----------|--------|
| Ex 1–3 | Plain arrays: create, index, loops, bounds |
| Ex 4 | Array references / aliasing |
| Ex 5–6 | ArrayList add/get/set/remove/size |
| Ex 7 | When ArrayList beats a fixed array |
| Ex 8–9 | Lists of objects; small roster-style practice |
| Ex 10 | Manual search (optional) |
