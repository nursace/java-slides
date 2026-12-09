# Laboratory Work 8: Generics in Java

**Course:** Java Development

**Topic:** Generic classes, generic methods, bounded types, wildcards, type erasure

**Duration:** 2 academic hours

**Tools:** JDK 17+, IntelliJ IDEA

## Objectives

By the end of this lab you will be able to:

- write generic classes and interfaces with one or more type parameters;
- write generic methods and call them with type inference;
- restrict type parameters with bounds (`<T extends ...>`);
- choose the right wildcard (`?`, `? extends T`, `? super T`) using the PECS rule;
- explain what type erasure means and what it forbids.

## General requirements

1. Create a project `GenericsLab` with a package `lab.generics`.
2. Put each task in its own class (`Task1`, `Task2`, ...) with a `main` method that demonstrates it.
3. **Do not use raw types** (`List list = new ArrayList();`) and do not use `@SuppressWarnings("unchecked")` unless the task says so.
4. Code must compile without warnings.
5. Prepare to answer the control questions at the end when you defend the lab.

---

## Task 1. Generic `Box<T>` (warm-up)

Write a class `Box<T>` that stores one value.

Requirements:

- constructor `Box(T value)`;
- methods `T get()`, `void set(T value)`, `boolean isEmpty()` (true when the value is `null`);
- method `toString()` that returns `Box[<value>]`.

Demonstrate it in `main`:

```java
Box<String> name = new Box<>("Alice");
Box<Integer> age = new Box<>(20);
Box<Double> empty = new Box<>(null);

System.out.println(name);          // Box[Alice]
System.out.println(age.get() + 1); // 21
System.out.println(empty.isEmpty()); // true
```

Then try to write `age.set("twenty");`. What does the compiler say? Write the answer as a comment in your code.

---

## Task 2. `Pair<K, V>` with two type parameters

Write an immutable class `Pair<K, V>`:

- `final` fields `first` and `second`;
- getters `getFirst()`, `getSecond()`;
- a method `Pair<V, K> swap()` that returns a new pair with the values swapped;
- `equals`, `hashCode` and `toString` (`(first, second)`).

Example:

```java
Pair<String, Integer> p = new Pair<>("Bishkek", 1_100_000);
System.out.println(p);         // (Bishkek, 1100000)
System.out.println(p.swap());  // (1100000, Bishkek)
```

**Extra:** add a static factory method `static <A, B> Pair<A, B> of(A a, B b)` and use it: `var q = Pair.of("x", 3.14);`

---

## Task 3. Generic stack

Write a class `MyStack<T>` **without using** `java.util.Stack`. Inside, use an `ArrayList<T>`.

| Method | Description |
|---|---|
| `void push(T item)` | add on top |
| `T pop()` | remove and return the top; throw `IllegalStateException` if empty |
| `T peek()` | return the top without removing it |
| `boolean isEmpty()` | check if empty |
| `int size()` | number of elements |

Use the stack to **check brackets** in a string. Write a method
`static boolean isBalanced(String s)` that returns `true` for `"(a[b]{c})"` and `false` for `"(]"` or `"(()"`.

> Hint: this is the same idea as the parenthesis check in our calculator app.

---

## Task 4. Generic methods

Create a class `ArrayUtils` with **static generic methods**:

1. `<T> void swap(T[] arr, int i, int j)` swaps two elements.
2. `<T> void reverse(T[] arr)` reverses the array in place (use `swap`).
3. `<T> int count(T[] arr, T value)` counts elements equal to `value` (use `equals`, handle `null`).
4. `<T> List<T> repeat(T value, int n)` returns a list with `value` repeated `n` times.

Test:

```java
Integer[] nums = {1, 2, 3, 2, 2};
ArrayUtils.reverse(nums);
System.out.println(Arrays.toString(nums));        // [2, 2, 3, 2, 1]
System.out.println(ArrayUtils.count(nums, 2));    // 3
System.out.println(ArrayUtils.repeat("ab", 3));   // [ab, ab, ab]
```

Question: why can't we call `ArrayUtils.reverse(new int[]{1, 2, 3})`?

---

## Task 5. Bounded types

In a class `Stats` write:

1. `static <T extends Comparable<T>> T max(List<T> list)` returns the largest element, throws `IllegalArgumentException` for an empty list.
2. `static <T extends Comparable<T>> T min(List<T> list)`.
3. `static <T extends Comparable<T>> int countGreater(List<T> list, T x)`.
4. `static <T extends Number> double average(List<T> list)`.

Test with `Integer`, `Double` and `String` (where possible):

```java
System.out.println(Stats.max(List.of(4, 9, 1)));                 // 9
System.out.println(Stats.min(List.of("pear", "apple", "kiwi")));  // apple
System.out.println(Stats.countGreater(List.of(1, 5, 7, 3), 3));   // 2
System.out.println(Stats.average(List.of(2, 4, 6)));              // 4.0
```

Then write a class `Student implements Comparable<Student>` (fields `name`, `gpa`), compare by `gpa`, and find the best student in a list with `Stats.max`.

Explain in a comment why `Stats.average(List.of("a", "b"))` does not compile.

---

## Task 6. Wildcards and PECS

Write a class `Collections2` with these methods. Choose the parameter types yourself using **PECS** (Producer Extends, Consumer Super):

1. `printAll(...)` prints any list (`List<Integer>`, `List<String>`, ...).
2. `sum(...)` returns the sum of a list of any numbers as `double`.
3. `fillWithNumbers(..., int n)` adds integers `1..n` to a list that may be a `List<Integer>`, `List<Number>` or `List<Object>`.
4. `<T> void copy(... dest, ... src)` copies all elements from `src` into `dest`.

These calls must all compile:

```java
List<Integer> ints = new ArrayList<>(List.of(1, 2));
List<Double> doubles = List.of(1.5, 2.5);
List<Number> numbers = new ArrayList<>();
List<Object> objects = new ArrayList<>();

Collections2.printAll(ints);
Collections2.printAll(List.of("a", "b"));
System.out.println(Collections2.sum(ints) + Collections2.sum(doubles)); // 7.0
Collections2.fillWithNumbers(numbers, 3);
Collections2.fillWithNumbers(objects, 2);
Collections2.copy(numbers, doubles);   // Number <- Double
Collections2.copy(objects, ints);      // Object <- Integer
System.out.println(numbers);  // [1, 2, 3, 1.5, 2.5]
System.out.println(objects);  // [1, 2, 1, 2]
```

Fill in the table in your report:

| Method | Parameter type you chose | Producer or consumer? |
|---|---|---|
| `printAll` | | |
| `sum` | | |
| `fillWithNumbers` | | |
| `copy` (dest / src) | | |

---

## Task 7. Generic interface: repository

Define an interface:

```java
public interface Repository<T, ID> {
    void save(T item);
    Optional<T> findById(ID id);
    List<T> findAll();
    boolean delete(ID id);
}
```

1. Write an interface `Identifiable<ID>` with a method `ID getId()`.
2. Write a class `InMemoryRepository<T extends Identifiable<ID>, ID> implements Repository<T, ID>` that stores items in a `HashMap<ID, T>`.
3. Create two models: `Student implements Identifiable<Integer>` and `Course implements Identifiable<String>` (id like `"MAD-1"`).
4. In `main`, create a repository for each model, add 3 items, find one by id, delete one and print all.

Add a generic method to the repository:

```java
List<T> filter(Predicate<? super T> condition)
```

Use it to find students with `gpa > 3.0`. Why is the parameter `Predicate<? super T>` and not `Predicate<T>`?

---

## Task 8. Find and fix the errors

Each fragment contains at least one error, either at compile time or at runtime. Copy them into your project. For each one, explain the error and fix it.

```java
// (a)
List<int> numbers = new ArrayList<>();

// (b)
List<Object> objs = new ArrayList<String>();

// (c)
static void addOne(List<? extends Number> list) {
    list.add(1);
}

// (d)
class Factory<T> {
    T create() { return new T(); }
}

// (e)
class Counter<T> {
    static T last;
}

// (f)
List raw = new ArrayList();
raw.add("one");
raw.add(2);
List<String> strings = raw;
for (String s : strings) System.out.println(s.length());

// (g)
static <T> boolean isStringList(List<T> list) {
    return list instanceof List<String>;
}
```

---

## Task 9. What does this code print?

Answer **without running** the code first. Then run it and check.

```java
// (1)
List<String> a = new ArrayList<>();
List<Integer> b = new ArrayList<>();
System.out.println(a.getClass() == b.getClass());
```

```java
// (2)
static <T> T pick(T x, T y, boolean first) { return first ? x : y; }

System.out.println(pick("A", "B", false) + pick(1, 2, true));
```

```java
// (3)
Pair<String, Integer> p = new Pair<>("k", 4);
Pair<Integer, String> s = p.swap();
System.out.println(s.getFirst() * 2 + s.getSecond());
```

```java
// (4)
MyStack<Character> st = new MyStack<>();
for (char c : "generic".toCharArray()) st.push(c);
StringBuilder sb = new StringBuilder();
while (st.size() > 3) sb.append(st.pop());
System.out.println(sb + " " + st.peek());
```

---

## Task 10 (bonus). Generic cache with a limit

Write a class `LruCache<K, V>`:

- constructor `LruCache(int capacity)`;
- `V get(K key)` returns the value or `null`, and marks the key as recently used;
- `void put(K key, V value)` adds the value. When the cache is full, it removes the **least recently used** entry.

> Hint: extend `LinkedHashMap<K, V>` with `accessOrder = true` and override `removeEldestEntry`, or build it yourself with a `HashMap` and a list.

Test:

```java
LruCache<String, Integer> cache = new LruCache<>(2);
cache.put("a", 1);
cache.put("b", 2);
cache.get("a");
cache.put("c", 3);              // "b" is removed
System.out.println(cache.get("b")); // null
System.out.println(cache.get("a")); // 1
```

---
## Control questions

1. What problem did generics solve? Give an example of code that fails at runtime without them.
2. What is the diamond operator and since which Java version can we use it?
3. Where is the type parameter written in a generic method declaration?
4. What does `<T extends Comparable<T>>` mean? Why can't we just write `<T>` in `max`?
5. Why is `List<Integer>` not a subtype of `List<Number>`?
6. Explain the difference between `List<?>`, `List<? extends Number>` and `List<? super Integer>`. What can you read from and write to each one?
7. Explain the PECS rule with an example from the JDK.
8. What is type erasure? What does `T` become after compilation, and what does `T extends Number` become?
9. List four things you cannot do because of type erasure.
10. What is a raw type, and why should we avoid it?