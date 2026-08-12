# Core Java Interview and Technical Assessment Handbook

## Purpose of this handbook

This standalone guide prepares candidates for Core Java interviews, online assessments, live coding rounds, backend interviews, and detailed JVM discussions. It progresses from beginner fundamentals to advanced language, runtime, concurrency, and design topics.

It covers:

- Java syntax, types, operators, control flow, and method behavior.
- Object-oriented programming and practical object design.
- Strings, wrappers, equality, immutability, and records.
- Collections, generics, iterators, and complexity.
- Exceptions, resources, annotations, reflection, and serialization.
- Lambdas, functional interfaces, streams, and `Optional`.
- Threads, synchronization, executors, atomics, and concurrent collections.
- JVM architecture, bytecode, class loading, memory areas, and garbage collection.
- Modern Java features and API design.
- Interview questions, scenario-based problems, coding exercises, and solutions.

Examples generally target modern Java. When behavior depends on a Java release, JVM implementation, or library, that dependency is stated explicitly. Java language guarantees should not be confused with HotSpot implementation details.

---

# 1. How Core Java Interviews Are Evaluated

Interviewers usually evaluate six areas:

1. **Language correctness:** Do you understand what Java guarantees?
2. **API knowledge:** Can you select appropriate collections, concurrency tools, and standard-library features?
3. **Runtime reasoning:** Can you explain memory, class loading, garbage collection, and thread behavior?
4. **Edge-case awareness:** Do you handle `null`, equality, overflow, mutation, exceptions, and concurrency?
5. **Design judgment:** Can you build cohesive, testable, maintainable classes?
6. **Communication:** Can you state assumptions and explain trade-offs rather than reciting definitions?

## 1.1 A reliable answer pattern

For a conceptual question:

1. Define the concept in one sentence.
2. Explain the problem it solves.
3. Give a small example.
4. Compare it with the nearest alternative.
5. Mention an edge case or trade-off.

For a coding question:

1. Clarify inputs, outputs, constraints, mutation, and error behavior.
2. Describe the straightforward approach.
3. Improve it using an appropriate data structure or algorithm.
4. Write clear, compilable code.
5. Test normal and boundary cases.
6. State time and auxiliary-space complexity.

## 1.2 Questions to clarify in assessments

- Which Java version is available?
- May the input be `null` or empty?
- Are duplicates allowed?
- Must input order be preserved?
- Is the method called concurrently?
- Should invalid input throw, return a sentinel, or be ignored?
- Are external libraries allowed?
- Are memory constraints important?
- Is the expected result mutable or immutable?

---

# 2. Java Platform Overview

## 2.1 JDK, JVM, and runtime libraries

- **JVM:** Executes Java bytecode and provides runtime services such as memory management, verification, and threading.
- **JDK:** Development kit containing the compiler, launcher, debugger, documentation tools, and runtime components.
- **Java standard library:** APIs such as collections, I/O, networking, concurrency, time, and reflection.

Historically, the term **JRE** described a separately distributed runtime environment. Modern JDK distributions and modular runtime images have changed packaging, but the conceptual distinction between development tools and runtime remains useful.

## 2.2 Compilation and execution

```text
Source (.java)
    ↓ javac
Bytecode (.class)
    ↓ class loading and verification
JVM execution
    ↓ interpretation and JIT compilation
Native machine instructions
```

Java is neither simply “compiled” nor simply “interpreted.” Source is compiled to platform-neutral bytecode. The JVM may interpret bytecode initially and compile frequently executed paths to optimized native code using a just-in-time compiler.

## 2.3 Platform independence

Compiled bytecode can run on compatible JVM implementations across operating systems. The JVM itself is platform-specific. Native libraries, filesystem semantics, character encodings, and environment dependencies can still affect portability.

## 2.4 Main method

```java
public static void main(String[] args) {
    System.out.println("Hello, Java");
}
```

- `public`: accessible to the launcher.
- `static`: callable without constructing the class.
- `void`: returns no value to the launcher.
- `String[] args`: command-line arguments.

Some modern launch modes and preview features may simplify source-file execution, but the traditional signature remains central in interviews.

## 2.5 Java characteristics

Java is statically typed, class-based, garbage-collected, supports multithreading, and emphasizes portability and runtime safety. Java is not purely object-oriented because primitives are not objects and the language includes static members and procedural control flow.

---

# 3. Variables, Types, and Operators

## 3.1 Primitive types

| Type | Typical size | Purpose |
|---|---:|---|
| `byte` | 8 bits | Small signed integer |
| `short` | 16 bits | Signed integer |
| `int` | 32 bits | Default integer arithmetic |
| `long` | 64 bits | Large signed integer |
| `float` | 32 bits | IEEE 754 floating point |
| `double` | 64 bits | Default floating point |
| `char` | 16 bits | UTF-16 code unit |
| `boolean` | JVM-dependent storage | Logical true/false |

The Java Language Specification defines value ranges and behavior, not necessarily the in-memory field size of every primitive in every layout.

## 3.2 Reference types

Classes, interfaces, arrays, enums, records, and annotations are reference types. A reference variable can hold a reference to an object or `null`. The reference and the object are distinct.

```java
String first = new String("java");
String second = first;
```

Both variables refer to the same object. Reassigning `second` does not change `first`; mutating a shared mutable object through one reference is visible through the other.

## 3.3 Default values and local variables

Fields receive default values such as zero, `false`, or `null`. Local variables do not receive automatic defaults and must be definitely assigned before use.

```java
class Counter {
    int total;               // defaults to 0

    void print() {
        int local;
        // System.out.println(local); // compile-time error
    }
}
```

## 3.4 Widening and narrowing conversions

Widening primitive conversions generally need no explicit cast:

```java
int count = 42;
long expanded = count;
```

Narrowing may lose information and requires a cast:

```java
long large = 3_000_000_000L;
int narrowed = (int) large;
```

The cast does not validate range; it discards high-order bits according to Java's conversion rules.

## 3.5 Numeric promotion

Arithmetic on `byte`, `short`, and `char` usually promotes operands to `int`:

```java
byte a = 10;
byte b = 20;
// byte c = a + b; // compile-time error: result is int
int c = a + b;
```

Compound assignment includes an implicit cast:

```java
byte value = 10;
value += 5; // compiles
```

## 3.6 Integer overflow

Integer overflow wraps using two's-complement arithmetic; it does not throw automatically.

```java
int result = Integer.MAX_VALUE + 1; // Integer.MIN_VALUE
```

Use `Math.addExact`, `subtractExact`, or `multiplyExact` when overflow must be detected.

## 3.7 Floating point and money

Binary floating point cannot exactly represent many decimal fractions:

```java
System.out.println(0.1 + 0.2); // not exactly 0.3
```

Use `BigDecimal` with a defined scale and rounding policy for exact decimal financial arithmetic. Construct it from a string or use `BigDecimal.valueOf(double)` rather than `new BigDecimal(0.1)` when decimal intent matters.

## 3.8 `final`

- A final variable can be assigned once.
- A final reference cannot point to another object after assignment.
- The referenced object can still be mutable.
- A final method cannot be overridden.
- A final class cannot be subclassed.

```java
final List<String> names = new ArrayList<>();
names.add("Asha"); // legal
// names = new ArrayList<>(); // illegal
```

## 3.9 `var`

Local variable type inference lets the compiler infer a static type:

```java
var names = new ArrayList<String>();
```

`var` is not dynamic typing, cannot normally be used for fields or method parameters, and should not obscure important types.

---

# 4. Control Flow, Arrays, and Methods

## 4.1 Control flow

Java provides `if`, `switch`, `for`, enhanced `for`, `while`, `do-while`, `break`, `continue`, and `return`.

Modern switch expressions can return values:

```java
String category = switch (status) {
    case 200, 201, 204 -> "success";
    case 400, 404 -> "client-error";
    case 500, 503 -> "server-error";
    default -> "other";
};
```

Arrow-style labels avoid accidental fall-through. Traditional switch statements may fall through unless terminated.

## 4.2 Arrays

Arrays are fixed-length objects with runtime component-type information.

```java
int[] values = {3, 1, 2};
Arrays.sort(values);
```

- Length is accessed through `array.length`, not a method.
- Indexes range from zero to `length - 1`.
- Arrays of objects initialize elements to `null`.
- Arrays are covariant, which can produce a runtime `ArrayStoreException`.

```java
Object[] objects = new String[1];
objects[0] = 42; // ArrayStoreException
```

Generics are invariant and usually catch the analogous problem at compile time.

## 4.3 Method signature

A method signature consists of its name and parameter types. Return type alone cannot distinguish overloaded methods.

```java
int parse(String value) { ... }
// long parse(String value) { ... } // illegal duplicate signature
```

## 4.4 Overloading resolution

The compiler chooses the most specific applicable overload using rules involving exact matches, primitive widening, reference widening, boxing/unboxing, and varargs. Avoid overload sets that become ambiguous with `null` or unrelated reference types.

## 4.5 Varargs

```java
static int sum(int... values) {
    return Arrays.stream(values).sum();
}
```

A varargs parameter is an array inside the method and must be last. Calling it may allocate an array. Generic varargs can create heap-pollution warnings.

## 4.6 Java is pass-by-value

Java always passes arguments by value. For an object, the copied value is a reference.

```java
static void change(StringBuilder builder) {
    builder.append("!");          // mutates shared object
    builder = new StringBuilder(); // only reassigns local copy
}
```

This is often incorrectly called pass-by-reference. A method cannot make the caller's variable refer to a new object merely by reassigning its parameter.

## 4.7 Recursion

Each recursive call consumes a stack frame. Java does not guarantee tail-call elimination, so deep recursion can cause `StackOverflowError`. Use iteration for unbounded depth.

---

# 5. Classes, Objects, and Constructors

## 5.1 Class anatomy

```java
public final class BankAccount {
    private final String accountNumber;
    private BigDecimal balance;

    public BankAccount(String accountNumber, BigDecimal openingBalance) {
        this.accountNumber = Objects.requireNonNull(accountNumber);
        if (openingBalance.signum() < 0) {
            throw new IllegalArgumentException("Negative opening balance");
        }
        this.balance = openingBalance;
    }

    public void deposit(BigDecimal amount) {
        requirePositive(amount);
        balance = balance.add(amount);
    }

    public BigDecimal balance() {
        return balance;
    }

    private static void requirePositive(BigDecimal amount) {
        Objects.requireNonNull(amount);
        if (amount.signum() <= 0) {
            throw new IllegalArgumentException("Amount must be positive");
        }
    }
}
```

The class protects its invariant rather than exposing a public balance setter.

## 5.2 Constructors

- Constructors initialize new objects.
- They have no return type.
- If no constructor is declared, the compiler may provide a no-argument constructor.
- Declaring any constructor prevents that implicit constructor.
- `this(...)` calls another constructor in the same class.
- `super(...)` calls a superclass constructor.
- Either constructor call must be first under traditional constructor rules.

## 5.3 Initialization order

At a high level:

1. Class initialization occurs when required, with static fields/blocks in textual order after superclass initialization.
2. Memory for the object receives default values.
3. Superclass construction runs.
4. Instance field initializers and initialization blocks run in textual order.
5. The constructor body runs.

Do not call overridable methods from constructors. The subclass portion may not yet be initialized, so dynamic dispatch can observe incomplete state.

## 5.4 `this` and `super`

- `this` refers to the current object.
- `super` accesses superclass constructor or accessible members.
- Neither is available in a static context.

## 5.5 Static members

Static members belong to a class rather than a particular instance. Static methods cannot directly access instance state because there is no current object. Mutable static state behaves like global state and requires concurrency and testing discipline.

## 5.6 Access modifiers

| Modifier | Same class | Same package | Subclass outside package | Everywhere |
|---|---:|---:|---:|---:|
| `private` | Yes | No | No | No |
| package-private | Yes | Yes | No | No |
| `protected` | Yes | Yes | Restricted inherited access | No |
| `public` | Yes | Yes | Yes | Yes |

Protected access outside a package has subtleties: access must occur through the appropriate subclass relationship, not through any arbitrary superclass instance.

---

# 6. OOP in Java

## 6.1 Encapsulation

Encapsulation groups state and behavior while protecting invariants. Private fields plus unrestricted setters are not necessarily well encapsulated.

## 6.2 Abstraction

Abstraction exposes essential contracts while hiding implementation details. Interfaces, abstract classes, and well-designed public methods provide abstraction.

## 6.3 Inheritance

Inheritance models an “is-a” relationship. Java supports single class inheritance and multiple interface implementation. Every class ultimately extends `Object`, except `Object` itself.

Use inheritance when:

- The subtype truly satisfies the parent's behavioral contract.
- The hierarchy is stable and conceptually meaningful.
- Shared implementation belongs naturally in the base.

Prefer composition when behavior varies independently or inheritance exists merely for reuse.

## 6.4 Polymorphism and dynamic dispatch

```java
Shape shape = new Circle(2.0);
double area = shape.area();
```

The compiler validates against the declared type `Shape`; the overridden implementation is selected using the actual runtime class `Circle`.

Fields and static methods are not dynamically dispatched like instance methods. Static methods may be hidden, and field access depends on the reference's declared type.

## 6.5 Overriding rules

An overriding method:

- Uses the same signature.
- Cannot reduce accessibility.
- Can return a covariant subtype.
- Cannot add broader checked exceptions than the parent contract.
- Should use `@Override` to catch mistakes.

Private methods are not inherited and therefore not overridden. Final methods cannot be overridden.

## 6.6 Abstract classes vs interfaces

### Abstract class

- Can contain instance state, constructors, concrete methods, and abstract methods.
- Useful for a closely related family with shared implementation/lifecycle.
- A class can extend only one class.

### Interface

- Defines a capability or contract.
- May contain abstract, default, static, and private helper methods under modern Java rules.
- Fields are implicitly `public static final`.
- A class can implement multiple interfaces.

Default methods allow interface evolution but can create conflicts. A concrete class method wins over an interface default; otherwise the implementing class may need to resolve ambiguity explicitly.

## 6.7 Composition over inheritance

```java
interface DiscountPolicy {
    BigDecimal discountFor(Order order);
}

final class CheckoutService {
    private final DiscountPolicy policy;

    CheckoutService(DiscountPolicy policy) {
        this.policy = policy;
    }
}
```

Composition enables runtime substitution and avoids coupling a class to superclass internals.

## 6.8 SOLID in Java

- **Single Responsibility:** one cohesive reason to change.
- **Open/Closed:** stable logic can be extended through contracts.
- **Liskov Substitution:** subtype preserves parent expectations.
- **Interface Segregation:** focused client-specific interfaces.
- **Dependency Inversion:** policy depends on abstractions rather than concrete infrastructure.

SOLID principles are heuristics. Creating an interface for every class or a factory for every constructor is not automatically good design.

---

# 7. `Object`, Equality, Hashing, and Cloning

## 7.1 Important `Object` methods

- `equals(Object)` — logical equality contract.
- `hashCode()` — hash-based collection contract.
- `toString()` — diagnostic representation.
- `getClass()` — runtime class.
- `clone()` — protected shallow-copy mechanism with significant design limitations.
- `wait`, `notify`, `notifyAll` — monitor coordination methods.
- `finalize()` — deprecated/removed from recommended use; finalization is unsafe and unpredictable.

## 7.2 `==` vs `equals`

- For primitives, `==` compares values.
- For references, `==` compares object identity.
- `equals` may compare logical content when overridden.

```java
String a = new String("java");
String b = new String("java");

System.out.println(a == b);      // false
System.out.println(a.equals(b)); // true
```

## 7.3 `equals` contract

For non-null references, equality should be:

- Reflexive.
- Symmetric.
- Transitive.
- Consistent while relevant state is unchanged.
- False when compared with `null`.

Inheritance can make value equality difficult. A base and subtype may disagree about which fields define equality. Immutable value types are often final or use a carefully defined type policy.

## 7.4 `hashCode` contract

Equal objects must have equal hash codes. Unequal objects may share a hash code. Fields used in `equals` should also participate in `hashCode`.

Never mutate equality/hash fields while an object is a key in `HashMap` or member of `HashSet`; lookup may fail because the object belongs in a different bucket according to its new hash.

```java
@Override
public boolean equals(Object other) {
    if (this == other) return true;
    if (!(other instanceof User user)) return false;
    return id == user.id && Objects.equals(email, user.email);
}

@Override
public int hashCode() {
    return Objects.hash(id, email);
}
```

## 7.5 `toString`

Use `toString` for concise diagnostic representation. Do not include passwords, tokens, or sensitive personal data. It is not a stable serialization contract unless explicitly designed as one.

## 7.6 Cloning and copying

`Object.clone` creates a field-by-field shallow copy and requires `Cloneable` to avoid `CloneNotSupportedException`. Its constructor bypass and checked-exception design make it awkward.

Prefer:

- Copy constructors.
- Static copy factories.
- Immutable values.
- Explicit mapping when ownership semantics matter.

Distinguish shallow copies, which share nested objects, from deep copies, which recursively duplicate owned mutable state.

---

# 8. Strings, Wrappers, and Immutability

## 8.1 Why `String` is immutable

Immutability provides:

- Safe sharing and string pooling.
- Stable hashing.
- Easier thread safety.
- Security for class names, paths, URLs, and credentials.
- Simpler reasoning.

Operations such as concatenation return new strings.

## 8.2 String pool

String literals are interned:

```java
String a = "java";
String b = "java";
System.out.println(a == b); // generally true for the same interned literal
```

Do not use identity comparison for content. `new String("java")` deliberately creates another object. `intern()` returns the canonical pooled representation but should not be used casually as an application cache.

## 8.3 Concatenation

Compilers optimize many simple concatenations. Repeated concatenation in a loop can create many intermediate values; use `StringBuilder` for single-threaded incremental construction.

```java
StringBuilder result = new StringBuilder();
for (String part : parts) {
    result.append(part);
}
return result.toString();
```

`StringBuffer` synchronizes its methods and is rarely needed in new code. Sharing a builder among threads is usually the wrong design even if synchronized.

## 8.4 Wrapper classes

Wrappers include `Integer`, `Long`, `Double`, `Boolean`, and others. They enable primitives in generic collections and provide parsing/conversion utilities.

### Autoboxing and unboxing

```java
Integer boxed = 42; // boxing
int raw = boxed;    // unboxing
```

Unboxing `null` throws `NullPointerException`. Boxing in hot loops may allocate or add overhead, though the JVM can optimize some cases.

## 8.5 Wrapper caching

Some wrapper values are cached. `Integer` must cache at least `-128` to `127` for applicable boxing operations, so identity comparisons can appear inconsistent:

```java
Integer a = 100;
Integer b = 100;
Integer c = 1000;
Integer d = 1000;

System.out.println(a == b); // typically true
System.out.println(c == d); // typically false
```

Always use `equals` for wrapper value comparison, accounting for `null`.

## 8.6 Designing an immutable class

```java
public final class Schedule {
    private final String name;
    private final List<LocalDate> dates;

    public Schedule(String name, List<LocalDate> dates) {
        this.name = Objects.requireNonNull(name);
        this.dates = List.copyOf(dates);
    }

    public String name() {
        return name;
    }

    public List<LocalDate> dates() {
        return dates; // immutable copy
    }
}
```

Requirements:

- Prevent uncontrolled subclassing.
- Make fields private and final.
- Fully validate construction.
- Do not expose mutable internals.
- Defensively copy mutable inputs/outputs.
- Ensure referenced objects are themselves immutable or safely copied.

`Collections.unmodifiableList(input)` is a read-only view, not a defensive copy; changes to `input` remain visible. `List.copyOf` makes an unmodifiable shallow copy and rejects null elements.

## 8.7 Records

```java
public record Point(int x, int y) { }
```

Records are concise nominal data carriers with generated accessors, constructor, `equals`, `hashCode`, and `toString`. A record is shallowly immutable: its component references are final, but referenced objects may remain mutable.

Use a compact constructor for validation/copying:

```java
public record Team(String name, List<String> members) {
    public Team {
        Objects.requireNonNull(name);
        members = List.copyOf(members);
    }
}
```

---

# 9. Enums, Nested Types, and Sealed Types

## 9.1 Enums

Enums are type-safe classes with a fixed set of instances.

```java
enum OrderStatus {
    CREATED(false), PAID(false), SHIPPED(false), DELIVERED(true), CANCELLED(true);

    private final boolean terminal;

    OrderStatus(boolean terminal) {
        this.terminal = terminal;
    }

    boolean isTerminal() {
        return terminal;
    }
}
```

Use `==` safely for enum constants. Prefer `EnumSet` and `EnumMap` for enum keys because they are compact and efficient.

Do not persist enum ordinal values; reordering constants changes their meaning. Persist a stable explicit code or name with a controlled mapping.

## 9.2 Nested types

- Static nested class: no implicit outer-instance reference.
- Inner class: associated with an enclosing instance.
- Local class: declared within a block.
- Anonymous class: unnamed implementation/extension.

Prefer static nested classes when outer-instance access is unnecessary. Non-static inner instances can unintentionally retain the outer object.

## 9.3 Sealed classes and interfaces

Sealed hierarchies restrict which types may extend or implement a type:

```java
sealed interface PaymentResult permits Success, Declined, Failed { }

record Success(String reference) implements PaymentResult { }
record Declined(String reason) implements PaymentResult { }
record Failed(Throwable cause) implements PaymentResult { }
```

Permitted subtypes must follow `final`, `sealed`, or `non-sealed` rules. Sealed types improve exhaustive domain modeling and pattern matching.

---

# 10. Generics

## 10.1 Why generics exist

Generics provide compile-time type safety and reusable algorithms:

```java
List<String> names = new ArrayList<>();
names.add("Mira");
String name = names.get(0);
```

Without generics, callers would cast from `Object`, moving errors to runtime.

## 10.2 Generic classes and methods

```java
final class Box<T> {
    private final T value;

    Box(T value) { this.value = value; }
    T get() { return value; }
}

static <T> T first(List<T> values) {
    if (values.isEmpty()) {
        throw new NoSuchElementException();
    }
    return values.get(0);
}
```

## 10.3 Invariance

`List<Integer>` is not a subtype of `List<Number>`. If it were, code could insert a `Double` into a list that promises only integers.

## 10.4 Wildcards and PECS

**Producer Extends, Consumer Super:**

```java
static double sum(List<? extends Number> values) {
    double result = 0;
    for (Number value : values) {
        result += value.doubleValue();
    }
    return result;
}

static void addDefaults(List<? super Integer> destination) {
    destination.add(0);
    destination.add(1);
}
```

- `? extends Number` safely produces `Number`; you generally cannot add a non-null value because the exact subtype is unknown.
- `? super Integer` safely consumes `Integer`; values read have only the guaranteed type `Object`.

PECS is a useful guideline, not a replacement for understanding the API's direction of data flow.

## 10.5 Bounded type parameters

```java
static <T extends Comparable<? super T>> T max(List<T> values) {
    return Collections.max(values);
}
```

Multiple bounds place the class bound first:

```java
<T extends BaseClass & Runnable & AutoCloseable>
```

## 10.6 Type erasure

Most generic type information is erased from runtime representation. Consequences include:

- Cannot use `new T()` directly.
- Cannot create `new T[]` directly.
- Cannot use primitives as type arguments.
- Cannot overload only by generic arguments with the same erasure.
- Runtime `instanceof List<String>` is not allowed.

The compiler may generate casts and bridge methods to preserve polymorphism after erasure.

## 10.7 Raw types and heap pollution

Raw types bypass generic safety for legacy compatibility:

```java
List raw = new ArrayList<String>();
raw.add(42); // warning, corrupts generic assumption
```

Treat unchecked warnings as real risks. Do not suppress them broadly; isolate and justify a safe cast.

---

# 11. Collections Framework

## 11.1 Main interfaces

```text
Iterable
└── Collection
    ├── List
    ├── Set
    └── Queue / Deque

Map is separate from Collection.
```

Choose a collection from required semantics: ordering, uniqueness, lookup, concurrency, and operation complexity.

## 11.2 Complexity overview

| Collection | Get/search | Add | Remove | Important property |
|---|---:|---:|---:|---|
| `ArrayList` | O(1) index / O(n) search | amortized O(1) at end | O(n) middle | Excellent locality |
| `LinkedList` | O(n) | O(1) at known node/end | O(1) at known node/end | Node overhead, poor locality |
| `HashSet` | expected O(1) | expected O(1) | expected O(1) | Unique, unspecified order |
| `LinkedHashSet` | expected O(1) | expected O(1) | expected O(1) | Insertion/access-related order |
| `TreeSet` | O(log n) | O(log n) | O(log n) | Sorted unique elements |
| `HashMap` | expected O(1) | expected O(1) | expected O(1) | Key/value lookup |
| `TreeMap` | O(log n) | O(log n) | O(log n) | Sorted keys and range views |
| `ArrayDeque` | O(1) ends | amortized O(1) | O(1) ends | Stack/queue, no nulls |
| `PriorityQueue` | O(1) peek | O(log n) | O(log n) head | Heap order, not fully sorted |

Complexities are typical API-level expectations. Hash structures can degrade with collisions; implementation defenses and details vary.

## 11.3 `ArrayList` vs `LinkedList`

`ArrayList` is usually preferable because it has low overhead and strong cache locality. `LinkedList` does not provide fast insertion at an arbitrary index because reaching the index is O(n). It can be appropriate when frequent end operations or iterator-position insertions dominate, but `ArrayDeque` is generally better as a queue/deque.

## 11.4 `HashMap` internals

At a high level:

1. The key's hash code is transformed/spread.
2. The result selects a bucket.
3. Keys in the bucket are compared using equality.
4. Capacity grows when size exceeds a load threshold.

Modern common JDK implementations may treeify sufficiently large collision buckets under specific capacity conditions, but interview answers should distinguish implementation details from the `Map` contract.

`HashMap` permits one null key and null values. It is not thread-safe. Iteration order is unspecified and must not be relied upon.

## 11.5 `LinkedHashMap`

Maintains insertion order or optional access order. It supports simple LRU-like caches:

```java
class LruMap<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;

    LruMap(int capacity) {
        super(capacity, 0.75f, true);
        this.capacity = capacity;
    }

    @Override
    protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > capacity;
    }
}
```

This class is not thread-safe and is much simpler than a production cache with expiration, weight, statistics, and load coalescing.

## 11.6 `TreeMap` and `TreeSet`

Maintain sorted order using natural ordering or a comparator. The comparison must be consistent enough for map/set semantics. If comparison returns zero for two unequal objects, the sorted collection treats them as the same key/element.

They support navigation methods such as `floor`, `ceiling`, `lower`, `higher`, and range views.

## 11.7 `Comparable` vs `Comparator`

- `Comparable<T>` defines a type's natural order through `compareTo`.
- `Comparator<T>` defines an external or alternative order.

```java
Comparator<Employee> bySalaryThenId =
    Comparator.comparing(Employee::salary)
              .thenComparing(Employee::id);
```

Avoid subtraction in comparators because of overflow:

```java
// Bad: return a.age - b.age;
return Integer.compare(a.age(), b.age());
```

## 11.8 Iterators and fail-fast behavior

Enhanced `for` typically uses an iterator. Many general-purpose collection iterators are fail-fast on detected structural modification outside the iterator:

```java
Iterator<String> it = names.iterator();
while (it.hasNext()) {
    if (it.next().isBlank()) {
        it.remove();
    }
}
```

Fail-fast behavior is best-effort bug detection, not a concurrency guarantee. Concurrent collections provide weakly consistent or snapshot-style iteration semantics depending on type.

## 11.9 Immutable and unmodifiable collections

- `List.of(...)` creates an unmodifiable list and rejects nulls.
- `List.copyOf(...)` creates/reuses an unmodifiable representation.
- `Collections.unmodifiableList(list)` returns a view that reflects changes to the backing list.

Unmodifiable does not imply deep immutability: contained objects may remain mutable.

## 11.10 Collection selection scenarios

- Preserve insertion order and uniqueness: `LinkedHashSet`.
- Count values: `HashMap<T, Integer>`.
- Maintain sorted ranges: `TreeMap`/`NavigableMap`.
- Process tasks FIFO: `ArrayDeque` or a blocking queue.
- Repeatedly remove minimum: `PriorityQueue`.
- Enum flags: `EnumSet`.
- Concurrent high-read lookup: `ConcurrentHashMap`.

---

# 12. Exceptions and Resource Management

## 12.1 Exception hierarchy

```text
Throwable
├── Error
└── Exception
    ├── RuntimeException
    └── Checked exception types
```

- Checked exceptions must be caught or declared.
- Unchecked exceptions extend `RuntimeException`.
- `Error` represents serious runtime/environment conditions applications generally should not attempt to handle broadly.

## 12.2 Checked vs unchecked design

Use checked exceptions when callers can reasonably and explicitly recover as part of the API contract. Use unchecked exceptions for programming errors, invalid arguments, and conditions that most callers cannot locally recover from.

The distinction is debated. Consistency, abstraction boundaries, and useful recovery matter more than mechanically wrapping every checked exception.

## 12.3 Catching and rethrowing

Catch only when you can:

- Recover.
- Add meaningful context.
- Translate to the abstraction's exception.
- Perform required cleanup.

Preserve the cause:

```java
throw new OrderRepositoryException("Unable to load order " + id, cause);
```

Do not log and rethrow at every layer; that creates duplicate noisy logs. Log at the boundary that owns final handling.

## 12.4 `finally`

`finally` normally runs whether the try block succeeds or fails. Avoid returning from `finally`; it can suppress another return or exception.

## 12.5 Try-with-resources

```java
try (BufferedReader reader = Files.newBufferedReader(path)) {
    return reader.lines().toList();
}
```

Resources implementing `AutoCloseable` are closed in reverse declaration order. If both the body and `close` fail, the body exception is primary and close failures are suppressed, accessible through `getSuppressed()`.

## 12.6 Custom exceptions

Custom exception names should communicate the abstraction and failure. Include useful structured context through fields where appropriate, avoid secrets, and do not create dozens of types callers handle identically.

## 12.7 Assertions

Java assertions are disabled by default unless enabled. Use them for internal invariants during development, not for public input validation or security checks.

---

# 13. I/O, NIO, Files, and Serialization

## 13.1 Byte vs character streams

- `InputStream`/`OutputStream` handle bytes.
- `Reader`/`Writer` handle characters.
- An encoding bridges bytes and characters.

Always specify a charset when the format requires one:

```java
String text = Files.readString(path, StandardCharsets.UTF_8);
```

Do not assume the platform default encoding.

## 13.2 Buffering

Buffering reduces frequent underlying I/O calls. Modern `Files` APIs often provide concise operations, but reading an entire huge file into memory is inappropriate. Stream/process incrementally.

```java
try (Stream<String> lines = Files.lines(path, StandardCharsets.UTF_8)) {
    long errors = lines.filter(line -> line.contains("ERROR")).count();
}
```

The stream owns an open resource and must be closed.

## 13.3 NIO concepts

NIO introduced buffers, channels, selectors, and richer filesystem APIs. Selectors allow one thread to monitor many nonblocking channels. Modern asynchronous frameworks often build abstractions above these primitives.

## 13.4 Path and Files

`Path` represents a filesystem path; `Files` provides operations. Normalize and validate paths carefully when handling untrusted filenames. A textual prefix check can be insufficient; resolve against an allowed root and verify the normalized/resulting path remains within it, accounting for links and platform behavior where relevant.

## 13.5 Java object serialization

Native `Serializable` converts object graphs into a Java-specific binary form. It has important security, compatibility, and design risks:

- Deserializing untrusted data can be dangerous.
- Private implementation details become a persistence contract.
- Versioning requires care with `serialVersionUID`.
- Constructors may not run normally during deserialization.

Prefer explicit, schema-controlled formats such as JSON, Protocol Buffers, or other suitable formats for most service/data boundaries. If native serialization is unavoidable, use strict filtering and trusted data only.

## 13.6 `transient`

`transient` excludes a field from default Java serialization. It is not an encryption or security boundary and does not affect unrelated serializers unless they honor it.

---

# 14. Date and Time API

The `java.time` API uses mostly immutable, thread-safe types.

- `Instant`: a point on the UTC timeline.
- `LocalDate`: date without time or zone.
- `LocalTime`: time without date or zone.
- `LocalDateTime`: date/time without zone or unique instant.
- `ZonedDateTime`: date/time in a region-based zone.
- `OffsetDateTime`: date/time with a fixed UTC offset.
- `Duration`: time-based amount.
- `Period`: date-based amount.

## 14.1 Selecting the right type

- Audit/event timestamp: `Instant`.
- Birthday: `LocalDate`.
- Daily store opening time: `LocalTime` plus a zone/context.
- Recurring 9 AM meeting in India: local date/time and `ZoneId`.

## 14.2 Time-zone scenario

Adding 24 hours is not always the same as adding one local calendar day across daylight-saving changes.

```java
zonedDateTime.plusDays(1);
zonedDateTime.plus(Duration.ofHours(24));
```

Choose based on business meaning.

## 14.3 Formatting and parsing

`DateTimeFormatter` is immutable and thread-safe. Use explicit formats and resolver behavior. Do not use legacy mutable `SimpleDateFormat` as shared state.

---

# 15. Lambdas and Functional Interfaces

## 15.1 Functional interface

A functional interface has one abstract method, though it may inherit or declare default/static methods.

```java
@FunctionalInterface
interface Transformer<T, R> {
    R transform(T input);
}
```

Common interfaces:

- `Predicate<T>`: `T -> boolean`
- `Function<T, R>`: `T -> R`
- `Consumer<T>`: consumes `T`
- `Supplier<T>`: supplies `T`
- `UnaryOperator<T>`: `T -> T`
- `BinaryOperator<T>`: `(T, T) -> T`

Primitive specializations such as `IntPredicate` avoid boxing.

## 15.2 Lambda capture

Lambdas may capture local variables that are final or effectively final.

```java
int threshold = 10;
Predicate<Integer> large = value -> value > threshold;
```

The restriction avoids ambiguous mutable local capture. Captured object state can still be mutable, which creates concurrency and reasoning concerns.

## 15.3 Lambda vs anonymous class

- A lambda implements a functional interface concisely.
- `this` inside a lambda refers to the enclosing instance.
- `this` inside an anonymous class refers to the anonymous object.
- Anonymous classes can define state and additional members.

## 15.4 Method references

```java
names.stream()
     .map(String::trim)
     .filter(Predicate.not(String::isEmpty))
     .forEach(System.out::println);
```

Use method references when they improve clarity, not merely to shorten syntax.

---

# 16. Stream API

## 16.1 What a stream is

A stream is a single-use pipeline for processing elements. It is not a data structure and normally does not store elements itself.

```java
List<String> result = names.stream()
    .filter(name -> name.length() >= 3)
    .map(String::toUpperCase)
    .sorted()
    .toList();
```

Intermediate operations are lazy; a terminal operation triggers traversal.

## 16.2 Intermediate operations

`filter`, `map`, `flatMap`, `distinct`, `sorted`, `limit`, `skip`, `peek`, `takeWhile`, and `dropWhile`.

Stateful operations such as `sorted` and `distinct` may buffer data. `peek` is mainly for diagnostics; do not hide essential mutations in it.

## 16.3 Terminal operations

`collect`, `reduce`, `forEach`, `count`, `min`, `max`, `findFirst`, `findAny`, `anyMatch`, `allMatch`, and `noneMatch`.

Short-circuiting operations may stop traversal early.

## 16.4 `map` vs `flatMap`

`map` transforms one element into one result. `flatMap` transforms one element into zero or more results and flattens them.

```java
List<String> words = sentences.stream()
    .flatMap(sentence -> Arrays.stream(sentence.split("\\s+")))
    .toList();
```

## 16.5 Reduction

```java
int total = values.stream().reduce(0, Integer::sum);
```

A reduction should use an associative accumulator for safe parallel execution. The identity must truly be neutral. Avoid using mutable reduction incorrectly; use `collect` for mutable accumulation.

## 16.6 Collectors

```java
Map<String, List<Employee>> byDepartment = employees.stream()
    .collect(Collectors.groupingBy(Employee::department));
```

Useful collectors include:

- `toList`, `toSet`, `toMap`.
- `groupingBy`, `partitioningBy`.
- `joining`, `counting`, `mapping`.
- `summarizingInt` and related statistics.
- `collectingAndThen`.

`toMap` needs a merge function when duplicate keys are possible:

```java
Map<String, Employee> byEmail = employees.stream()
    .collect(Collectors.toMap(
        Employee::email,
        Function.identity(),
        (first, second) -> first
    ));
```

## 16.7 Side effects

Prefer non-interfering, stateless operations. Mutating a shared `ArrayList` from a parallel stream is unsafe. Streams do not automatically make mutable state thread-safe.

## 16.8 Parallel streams

Parallel streams use a shared common fork/join pool by default in common implementations. They may help when:

- Work is CPU-intensive and substantial per element.
- Data splits efficiently.
- Operations are associative and independent.
- The environment has spare cores.

They may hurt for small inputs, blocking I/O, ordered pipelines, shared mutable state, poor splitting, or server applications where shared-pool contention is undesirable. Measure representative workloads.

## 16.9 Stream vs loop

Use whichever is clearer. Streams are excellent for transformations and aggregation. Loops can be clearer for complex control flow, multiple mutable accumulators, checked exceptions, or performance-sensitive logic requiring precise allocation control.

---

# 17. `Optional`

`Optional<T>` represents an optional return value and makes absence explicit.

```java
Optional<User> findByEmail(String email) { ... }
```

## 17.1 Good usage

```java
String display = repository.findById(id)
    .map(User::displayName)
    .filter(name -> !name.isBlank())
    .orElse("Unknown");
```

## 17.2 Common mistakes

- Calling `get()` without checking.
- Using `Optional` for every field or parameter.
- Returning `null` instead of `Optional.empty()`.
- Wrapping collections: return an empty collection when absence and emptiness mean the same thing.
- Using `orElse(expensiveCall())` when the fallback should be lazy; use `orElseGet`.

```java
value.orElse(expensiveDefault());          // always evaluates fallback
value.orElseGet(this::expensiveDefault);   // evaluates only if empty
```

`Optional` is a value-based class; do not synchronize on its instances or rely on identity.

---

# 18. Annotations and Reflection

## 18.1 Annotations

Annotations attach metadata to program elements.

Important meta-annotations:

- `@Retention`: source, class, or runtime availability.
- `@Target`: permitted element types.
- `@Inherited`: limited inheritance behavior for class annotations.
- `@Repeatable`: permits repeated use.

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface Audited {
    String action();
}
```

An annotation alone does nothing; a compiler, processor, framework, or runtime logic must interpret it.

## 18.2 Reflection

Reflection inspects and invokes classes, fields, constructors, and methods at runtime. Frameworks use it for dependency injection, mapping, testing, and serialization.

Trade-offs:

- Reduced compile-time safety.
- Encapsulation concerns and module access restrictions.
- More complex errors.
- Potential performance overhead, though modern JVMs optimize many paths.
- Native-image/AOT configuration challenges.

Cache repeated metadata lookup when appropriate and validate reflective contracts early.

## 18.3 Annotation processing

Compile-time annotation processors can generate source or metadata without runtime reflection. This improves type safety and startup behavior but adds build complexity and generated-code debugging considerations.

---

# 19. Modules and Packaging

## 19.1 Packages

Packages organize types, establish namespaces, and participate in access control. Package names conventionally use reversed domain notation.

## 19.2 Java module system

A module declares dependencies and exported packages in `module-info.java`:

```java
module com.example.orders {
    requires java.sql;
    exports com.example.orders.api;
}
```

Modules provide reliable configuration and strong encapsulation. `exports` exposes a package to consumers; `opens` permits deep reflection. Migration from the classpath can require handling automatic modules, split packages, and reflective frameworks.

## 19.3 Classpath vs module path

The classpath is a flat lookup mechanism and can hide duplicate/version issues. The module path adds explicit module identity and readability rules. Many applications still use the classpath successfully; modules are not mandatory for every project.

---

# 20. Threads and the Java Memory Model

## 20.1 Process vs thread

A process has an isolated address space and resources. Threads within a process share heap/state but have separate stacks and execution state. Java threads are represented by `Thread`, although mapping to platform or virtual threads depends on thread type and runtime.

## 20.2 Creating work

Prefer separating the task from the execution mechanism:

```java
Runnable task = () -> processOrder(orderId);
Thread thread = new Thread(task);
thread.start();
```

Calling `run()` directly executes synchronously on the current thread; `start()` schedules a new thread and eventually invokes `run()`.

## 20.3 Thread lifecycle

Java thread states include `NEW`, `RUNNABLE`, `BLOCKED`, `WAITING`, `TIMED_WAITING`, and `TERMINATED`. `RUNNABLE` includes threads eligible to run and potentially executing native work; it does not mean a thread is continuously on a CPU.

## 20.4 Race conditions

```java
count++;
```

This commonly performs read, increment, and write steps. Concurrent executions can lose updates. Visibility alone does not make the compound operation atomic.

## 20.5 `synchronized`

`synchronized` provides mutual exclusion and memory visibility around a monitor.

```java
public synchronized void increment() {
    count++;
}
```

An instance synchronized method locks `this`; a static synchronized method locks the `Class` object. Synchronized blocks allow a private lock and smaller critical section.

Locks are reentrant: a thread holding a monitor can acquire it again. Exiting normally or by exception releases it.

## 20.6 `volatile`

A volatile variable provides visibility and ordering guarantees for reads/writes to that variable. It does not make compound operations atomic.

```java
private volatile boolean shutdown;
```

Good use: one thread publishes a simple independent flag. Bad use: check-then-act on multiple fields.

## 20.7 Happens-before

The Java Memory Model defines when one action's effects are guaranteed visible to another. Important happens-before relationships include:

- Unlocking a monitor before a later lock of the same monitor.
- A volatile write before a later read of that variable.
- Actions before `Thread.start()` visible to the started thread.
- Thread actions visible after successful `join()`.
- Proper final-field initialization under safe publication rules.

Without a happens-before relationship, code can have a data race and observe stale or reordered effects.

## 20.8 `wait`, `notify`, and `notifyAll`

These methods coordinate through an object's monitor. The caller must own that monitor.

```java
synchronized (queue) {
    while (queue.isEmpty()) {
        queue.wait();
    }
    return queue.remove();
}
```

Use a `while` loop because of spurious wakeups and competing consumers. `wait` releases the monitor while waiting; `sleep` does not release held monitors. Prefer higher-level concurrency utilities for most application code.

## 20.9 Interruption

Interruption is cooperative cancellation. Blocking methods may throw `InterruptedException` and clear the interrupt status. If a method cannot propagate it, restore the flag:

```java
try {
    queue.put(item);
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
    return;
}
```

Do not silently swallow interrupts. Interruption does not forcibly terminate arbitrary code.

## 20.10 Deadlock, starvation, and livelock

- **Deadlock:** threads wait cyclically and cannot proceed.
- **Starvation:** a thread repeatedly fails to obtain resources.
- **Livelock:** threads keep reacting but make no progress.

Prevent lock deadlock through global lock ordering, limited lock scope, higher-level constructs, and time-bounded acquisition where appropriate.

---

# 21. High-Level Concurrency Utilities

## 21.1 Executors

Executors separate task submission from thread management:

```java
ExecutorService pool = Executors.newFixedThreadPool(8);
try {
    Future<Result> future = pool.submit(() -> compute());
    Result result = future.get();
} finally {
    pool.shutdown();
}
```

In production, configure `ThreadPoolExecutor` deliberately: pool sizes, queue type/capacity, thread factory, rejection policy, and metrics. An unbounded queue can hide overload until memory/latency becomes severe.

## 21.2 Sizing thread pools

- CPU-bound workloads commonly use near the number of available cores.
- I/O-bound workloads may use more concurrency because tasks wait.

The correct size depends on blocking ratio, latency targets, downstream capacity, memory, and measurement. More threads cannot fix a saturated database.

## 21.3 `Callable` and `Future`

`Callable<V>` returns a value and may throw checked exceptions. `Future` represents pending completion, but blocking `get()` can cause thread starvation if composition is poorly designed.

## 21.4 `CompletableFuture`

```java
CompletableFuture<User> userFuture =
    CompletableFuture.supplyAsync(() -> loadUser(id), executor);

CompletableFuture<List<Order>> ordersFuture =
    CompletableFuture.supplyAsync(() -> loadOrders(id), executor);

CompletableFuture<Profile> profileFuture =
    userFuture.thenCombine(ordersFuture, Profile::new);
```

Key differences:

- `thenApply`: map a completed value.
- `thenCompose`: flatten an asynchronous operation returning another future.
- `thenCombine`: combine independent futures.
- `exceptionally`, `handle`, `whenComplete`: different recovery/observation behavior.

Specify executors for blocking work rather than unintentionally using the common pool. Apply timeouts and cancellation, and understand that cancelling a future may not stop underlying external work.

## 21.5 Locks

`ReentrantLock` supports interruptible acquisition, timed `tryLock`, optional fairness, and multiple `Condition`s. It must be released in `finally`:

```java
lock.lock();
try {
    updateState();
} finally {
    lock.unlock();
}
```

`ReadWriteLock` can help read-heavy workloads with sufficiently long critical sections, but overhead and writer starvation may outweigh gains. `StampedLock` offers optimistic reads but is non-reentrant and more complex.

## 21.6 Atomics

Atomic classes provide lock-free atomic operations on individual variables:

```java
AtomicInteger count = new AtomicInteger();
count.incrementAndGet();
```

CAS loops can still retry heavily under contention. `LongAdder` spreads updates across cells for high-throughput counters, but `sum()` is not an atomic snapshot suitable for every invariant.

## 21.7 Concurrent collections

- `ConcurrentHashMap`: concurrent key/value access; compound operations should use methods such as `computeIfAbsent`, `merge`, or `putIfAbsent` as appropriate.
- `CopyOnWriteArrayList`: excellent for small, read-heavy lists with rare writes; every write copies the array.
- `BlockingQueue`: producer-consumer coordination with blocking `put`/`take`.
- `ConcurrentLinkedQueue`: nonblocking concurrent queue.
- `ConcurrentSkipListMap`: sorted concurrent map.

Even thread-safe operations do not automatically make a multi-call business invariant atomic.

## 21.8 Producer-consumer solution

```java
BlockingQueue<Job> queue = new ArrayBlockingQueue<>(1000);

void produce(Job job) throws InterruptedException {
    queue.put(job); // backpressure when full
}

void consume() throws InterruptedException {
    while (!Thread.currentThread().isInterrupted()) {
        Job job = queue.take();
        process(job);
    }
}
```

Production designs need shutdown semantics, poison messages or cancellation, retry policy, dead-letter handling, and failure isolation.

---

# 22. Virtual Threads and Structured Concurrency Concepts

Virtual threads are lightweight threads managed by the Java runtime, designed primarily to support large numbers of blocking-style tasks. They make thread-per-request code scalable for waiting-heavy workloads without requiring callback-heavy code.

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<String> result = executor.submit(() -> callRemoteService());
    System.out.println(result.get());
}
```

## 22.1 What virtual threads do not solve

- They do not make CPU-bound work faster.
- They do not eliminate downstream connection limits.
- They do not make shared mutable state safe.
- They do not remove the need for timeouts or backpressure.
- Pinning or long synchronized/native sections can reduce scalability depending on runtime/version behavior.

Do not pool virtual threads merely because platform threads are commonly pooled. Bound access to scarce resources with semaphores, connection pools, or service-level concurrency limits.

Structured concurrency treats related concurrent subtasks as one scoped unit so failure, cancellation, and lifetime are easier to reason about. Exact APIs and preview/final status depend on the Java release; explain the concept separately from version-specific syntax.

---

# 23. JVM Architecture

## 23.1 Main runtime components

- Class-loader subsystem.
- Runtime data areas.
- Execution engine/interpreter/JIT.
- Garbage collector.
- Native interface and native libraries.

## 23.2 Runtime memory areas

### Heap

Shared among threads and commonly stores objects and arrays. Garbage collection manages unreachable heap objects.

### Java stacks

Each thread has a stack containing frames for method invocations. Frames hold local variables, operand-stack state, and execution metadata. Deep recursion can produce `StackOverflowError`.

### Method area

Logical area for class metadata, method data, runtime constant pools, and related structures. HotSpot commonly stores class metadata in native Metaspace. Do not equate the specification's method area with one fixed physical implementation.

### Program counter

Each executing Java thread tracks the current bytecode instruction position, subject to native-method details.

### Native method stack

Supports native execution where used.

## 23.3 Object allocation

Allocation is often fast, using bump-pointer allocation and thread-local allocation buffers. Objects are not necessarily created by a slow general heap search. Escape analysis and scalar replacement may eliminate some allocations entirely.

## 23.4 Stack vs heap interview nuance

Avoid saying “all local variables are on the stack and all objects are on the heap” as an absolute physical claim. That is a useful conceptual model, but the JIT may optimize representations as long as observable behavior is preserved.

## 23.5 Bytecode verification

Verification checks structural and type-safety properties before execution. This contributes to Java's managed safety, though native code, unsafe APIs, and runtime bugs can bypass normal protections.

## 23.6 JIT compilation

The JVM profiles executing code and compiles hot methods/paths. Optimizations may include inlining, escape analysis, loop transformations, and devirtualization. Assumptions can be invalidated, causing deoptimization.

Benchmarking must include warmup, avoid dead-code elimination, and use a harness such as JMH rather than naive `System.nanoTime` loops.

---

# 24. Class Loading and Initialization

## 24.1 Class-loader hierarchy

Common loaders include:

- Bootstrap loader for core platform classes.
- Platform loader for platform modules/classes.
- Application/system loader for application classpath/module path.
- Custom loaders used by containers, plugins, and frameworks.

## 24.2 Parent delegation

A loader normally asks its parent before defining a class itself. This prevents applications from casually replacing core platform classes and encourages type consistency. Some plugin/container systems use child-first behavior selectively.

## 24.3 Loading, linking, initialization

- **Loading:** locate bytes and create a `Class` representation.
- **Linking:** verification, preparation, and optional resolution.
- **Initialization:** execute static initializers and assign non-constant static fields.

Initialization occurs on specified active uses, not simply every reference to a class name.

## 24.4 Class identity

A class is identified by its binary name plus defining class loader. Two loaders can load identical class bytes and produce incompatible runtime types. This explains many plugin/container `ClassCastException` issues.

## 24.5 Initialization failures

If static initialization fails, the class becomes erroneous for that loader; later uses can produce `NoClassDefFoundError`. Keep static initialization small and avoid unreliable network or environment work.

## 24.6 `ClassNotFoundException` vs `NoClassDefFoundError`

- `ClassNotFoundException` is a checked exception commonly thrown when code explicitly requests a class that cannot be found.
- `NoClassDefFoundError` indicates the JVM cannot define/use a class expected at runtime, possibly because it is absent or initialization previously failed.

---

# 25. Garbage Collection and Memory Diagnostics

## 25.1 Reachability

Garbage collectors reclaim objects not strongly reachable from GC roots such as live thread stacks, static references, and runtime structures. A garbage-collected program can still leak memory by retaining references to objects it no longer needs.

## 25.2 Generational hypothesis

Many collectors exploit the observation that most objects die young. The heap may be managed using young and old regions/generations, though exact organization varies by collector and release.

## 25.3 Collector concepts

Java offers collectors optimized for different goals such as throughput, pause time, or large heaps. Common names across modern HotSpot releases include Serial, Parallel, G1, ZGC, and Shenandoah, with availability/defaults varying by distribution and release.

Do not choose a collector from name alone. Define latency target, heap size, allocation rate, CPU budget, and workload, then measure.

## 25.4 Stop-the-world pauses

Some GC phases pause application threads. Concurrent collectors move much work outside pauses but do not necessarily eliminate every pause. Pause length, frequency, total throughput cost, and tail latency all matter.

## 25.5 Reference types

- Strong reference: normal reachability.
- Soft reference: reclaimable under memory pressure; generally poor foundation for deterministic caches.
- Weak reference: does not keep an object strongly reachable; used in canonical maps/listeners with care.
- Phantom reference: post-mortem cleanup coordination with `ReferenceQueue`.

Use `Cleaner` or explicit `AutoCloseable` for resource strategies rather than finalization. Memory reachability and external resource lifetime are different concerns.

## 25.6 Common memory problems

- Unbounded maps, queues, and caches.
- Listeners never deregistered.
- Thread-local values retained by pooled threads.
- Class-loader leaks after redeployment.
- Large object graphs captured by callbacks.
- Too many queued tasks.
- Native/direct-buffer or thread-stack growth outside the Java heap.

## 25.7 `OutOfMemoryError` variants

Messages can indicate Java heap exhaustion, Metaspace exhaustion, direct-buffer limits, inability to create native threads, or GC overhead. Diagnose the actual resource rather than increasing heap blindly.

## 25.8 Diagnostic workflow

1. Confirm symptom and timeline.
2. Separate Java heap, native memory, thread count, and process resident memory.
3. Inspect GC logs and allocation/collection behavior.
4. Capture heap dumps near different times.
5. Find dominant retained objects and paths to GC roots.
6. Inspect threads, class loaders, caches, queues, and direct buffers.
7. Fix ownership/lifecycle and verify under a soak test.

---

# 26. Modern Java Language Features

## 26.1 Pattern matching for `instanceof`

```java
if (value instanceof String text && !text.isBlank()) {
    System.out.println(text.length());
}
```

The pattern variable is available only where the match is definitely true.

## 26.2 Pattern matching with switch

```java
static String describe(Object value) {
    return switch (value) {
        case null -> "null";
        case Integer number -> "integer: " + number;
        case String text when text.isBlank() -> "blank string";
        case String text -> "string: " + text;
        default -> "other";
    };
}
```

Exact syntax and feature availability depend on release. Sealed hierarchies help the compiler check exhaustiveness.

## 26.3 Text blocks

```java
String json = """
    {
      "status": "ok"
    }
    """;
```

Text blocks improve multiline readability but still apply indentation and escape rules; they do not create a templating or injection-safe language.

## 26.4 Records and sealed hierarchies

Records make value-oriented data carriers concise; sealed types constrain domain alternatives. Together with pattern matching, they support algebraic-data-type-like modeling while remaining nominal Java types.

## 26.5 Release awareness

In interviews, state the version you assume. Features may be preview in one release and finalized or changed in another. Do not present preview APIs as universally available production APIs.

---

# 27. Common Design Patterns in Java

## 27.1 Builder

Useful for many optional parameters and readable construction:

```java
Report report = Report.builder()
    .title("Monthly Sales")
    .includeSummary(true)
    .locale(Locale.ENGLISH)
    .build();
```

A builder should validate cross-field invariants at build time. Records or static factories may be simpler for small values.

## 27.2 Factory

A factory centralizes selection or complex construction and returns an abstraction. Avoid factories that merely wrap `new` without adding value.

## 27.3 Strategy

Represent a changing algorithm behind an interface or functional interface. Examples: tax calculation, retry policy, routing, compression.

## 27.4 Observer

Subscribers react to events. Address listener lifecycle, ordering, slow/failing observers, thread choice, and reentrancy. For distributed systems, an in-memory observer is not a durable message bus.

## 27.5 Decorator

Wrap an implementation to add behavior such as metrics, caching, retries, or authorization. Define wrapper order because `retry(cache(service))` differs from `cache(retry(service))`.

## 27.6 Singleton

An enum singleton handles serialization/reflection concerns better than many manual implementations:

```java
enum ApplicationRegistry {
    INSTANCE;
}
```

However, global state still creates hidden dependencies and testing difficulties. Dependency injection with container-managed singleton scope is often preferable.

## 27.7 Dependency injection

Constructor injection makes required dependencies explicit and supports immutable fields and tests:

```java
final class BillingService {
    private final PaymentGateway gateway;
    private final Clock clock;

    BillingService(PaymentGateway gateway, Clock clock) {
        this.gateway = gateway;
        this.clock = clock;
    }
}
```

Injecting `Clock` makes time-based behavior deterministic in tests.

---

# 28. Testing Core Java Code

## 28.1 Unit-test qualities

Good tests are deterministic, focused, readable, independent, and verify observable behavior. Use Arrange–Act–Assert or another consistent structure.

## 28.2 What to test

- Normal cases.
- Minimum and maximum boundaries.
- Empty and null behavior.
- Duplicate and ordering behavior.
- Invalid inputs and exception details.
- Equality/hash contracts.
- Concurrency invariants under repeated stress where relevant.
- Resource cleanup.

## 28.3 Avoid brittle tests

Do not couple tests to private methods, incidental iteration order, wall-clock timing, or exact internal collection type unless these are contractual. Inject dependencies such as `Clock`, random source, executor, and gateway where determinism matters.

## 28.4 Testing exceptions

Assert the expected type and relevant message/context. Avoid catch blocks that let a test pass without verifying that an exception occurred.

## 28.5 Concurrency tests

Concurrency tests can be nondeterministic. Coordinate starts with latches/barriers instead of arbitrary sleeps, use timeouts, repeat enough to expose races, and combine tests with code review and specialized tools. A passing stress test does not prove absence of data races.

---

# 29. Performance and Benchmarking

## 29.1 Common performance dimensions

- Throughput.
- Average and percentile latency.
- Allocation rate.
- Heap and native memory.
- CPU utilization.
- Lock contention.
- I/O and downstream waits.
- Startup and warmup.

## 29.2 Performance traps

- Repeated string concatenation in loops.
- Excess boxing/unboxing.
- Quadratic list searches.
- Regex compilation inside a hot loop.
- Creating unnecessary large intermediate stream collections.
- Unbounded queues/executors.
- Locking around slow I/O.
- Excess logging or eager log-message construction.
- Parsing/configuration repeatedly instead of safely caching.

## 29.3 Benchmarking with JMH

Microbenchmarks need warmup, forks, controlled measurement, and protection from compiler optimizations. JMH manages these concerns. Still ensure the benchmark reflects real data distribution and does not measure only an artificial micro-operation.

## 29.4 Profiling workflow

1. Define the user-visible performance issue.
2. Measure before changing code.
3. Use CPU, allocation, lock, and I/O profiles.
4. Identify dominant cost rather than optimizing guesses.
5. Change one meaningful factor.
6. Benchmark and regression-test.
7. Observe in the representative environment.

---

# 30. Common Core Java Interview Questions with Model Answers

## 30.1 Beginner questions

**Q1. Is Java pass-by-reference?**  
No. Java is always pass-by-value. For objects, the passed value is a copied reference, so methods can mutate the same object but cannot reassign the caller's variable.

**Q2. `==` vs `equals`?**  
For references, `==` checks identity; `equals` can check logical value. For primitives, `==` compares primitive values.

**Q3. Why is `String` immutable?**  
It enables safe pooling/sharing, stable hashing, thread safety, and security-sensitive use. Operations return new strings.

**Q4. Overloading vs overriding?**  
Overloading selects among different parameter lists at compile time. Overriding replaces inherited instance behavior and is dynamically dispatched at runtime.

**Q5. Interface vs abstract class?**  
An interface expresses a capability and supports multiple implementation. An abstract class supports shared state, construction, and implementation for a closely related family.

**Q6. `ArrayList` vs `LinkedList`?**  
`ArrayList` provides O(1) indexed access and strong locality. `LinkedList` has O(n) indexed access and node overhead; insertion is only O(1) after reaching a node.

**Q7. Checked vs unchecked exception?**  
Checked exceptions must be caught/declared and often represent recoverable API conditions. Unchecked exceptions commonly represent programming or validation failures.

**Q8. `final`, `finally`, `finalize`?**  
`final` restricts reassignment/inheritance/overriding; `finally` is an exception-cleanup block; `finalize` is an obsolete unsafe cleanup mechanism that should not be used.

**Q9. Why is `main` static?**  
The launcher needs an entry point without first constructing an application-specific object.

**Q10. Can a constructor be final, static, or abstract?**  
No. Constructors are not inherited/overridden, belong to object creation, and require an implementation.

## 30.2 Intermediate questions

**Q1. How does `HashMap` work?**  
It transforms a key hash to select a bucket and uses equality to find the key within that bucket. Resizing maintains load characteristics. Mutable keys and poor equality/hash implementations cause serious errors.

**Q2. Why must equal objects have equal hash codes?**  
Hash collections use the hash to choose a search bucket. If equal objects hash differently, lookup may never compare them.

**Q3. `Comparable` vs `Comparator`?**  
`Comparable` defines one natural order inside the type. `Comparator` defines external or multiple alternative orderings.

**Q4. Fail-fast vs fail-safe iterator?**  
“Fail-safe” is not an official collection-interface term. Many normal iterators detect structural modification and throw best-effort `ConcurrentModificationException`; concurrent/snapshot collections define different iteration behavior without relying on that mechanism.

**Q5. `StringBuilder` vs `StringBuffer`?**  
Both are mutable builders. `StringBuffer` synchronizes methods; `StringBuilder` usually has lower overhead. Prefer local `StringBuilder`; synchronized sharing is rarely the best construction design.

**Q6. What is type erasure?**  
Most generic type parameters do not exist as distinct runtime types. The compiler inserts casts/bridge methods and restricts operations such as creating `new T[]`.

**Q7. `? extends T` vs `? super T`?**  
`extends` is useful when reading values as `T`; `super` is useful when writing `T` values. This is summarized by PECS.

**Q8. `map` vs `flatMap`?**  
`map` produces one result for each element. `flatMap` produces a nested stream-like result and flattens it into one stream.

**Q9. `orElse` vs `orElseGet`?**  
`orElse` evaluates its argument eagerly. `orElseGet` invokes the supplier only when the optional is empty.

**Q10. Shallow vs deep immutability?**  
Final references prevent reassignment but nested objects may mutate. Deep immutability requires the full reachable state to be immutable or unexposed.

## 30.3 Advanced questions

**Q1. `volatile` vs `synchronized`?**  
Volatile provides visibility/order for one variable but not mutual exclusion or compound atomicity. Synchronized provides exclusive critical sections plus visibility through monitor happens-before rules.

**Q2. What is safe publication?**  
Making a fully constructed object visible through a synchronization mechanism—such as a lock, volatile reference, static initialization, or concurrent collection—so other threads observe its initialized state.

**Q3. Why can double-checked locking work now?**  
It requires the singleton reference to be volatile, preventing publication/reordering issues under the modern Java Memory Model. Simpler initialization-holder or enum approaches are often preferable.

**Q4. `ConcurrentHashMap.computeIfAbsent` concerns?**  
It provides atomic map-level computation for a key, but the mapping function should be short, side-effect controlled, and not recursively modify the same mapping. It does not make the created value's internals thread-safe.

**Q5. Why can `CompletableFuture.get()` deadlock/starve?**  
Tasks can block workers waiting for dependent tasks queued to the same exhausted executor. Compose stages instead of blocking and choose executors deliberately.

**Q6. What is false sharing?**  
Independent frequently written variables share a CPU cache line, causing coherence traffic. It can reduce performance even without a logical race.

**Q7. Heap leak vs native leak?**  
A heap leak retains reachable Java objects. Native growth can come from direct buffers, threads/stacks, JNI allocations, code cache, or Metaspace and needs different diagnostics.

**Q8. Why can two identically named classes be incompatible?**  
Runtime class identity includes the defining class loader. The same binary name loaded by separate loaders produces distinct types.

**Q9. What is escape analysis?**  
JIT analysis determines whether an object escapes a method/thread. Non-escaping allocations may be scalar-replaced or synchronization may be eliminated.

**Q10. Why is Java serialization risky?**  
Untrusted deserialization can create security vulnerabilities, and the format tightly couples stored data to implementation details. Prefer explicit schemas and strict trust boundaries.

---

# 31. Scenario-Based Interview Questions and Solutions

## Scenario 1: Mutable map key

**Question:** A `HashMap` contains a `User` key. After changing the user's email, `map.get(user)` returns `null`.

**Solution:** Email participates in `equals`/`hashCode`, so mutation changed the expected bucket. Use an immutable key with stable identity, avoid mutating equality fields, or key the map by an immutable ID.

## Scenario 2: Duplicate notification under concurrency

**Question:** Code checks `if (!sent.contains(id))`, sends, then calls `sent.add(id)`. Two threads both send.

**Solution:** The compound check/action is not atomic. Use a concurrent set and let `add` arbitrate:

```java
if (sent.add(id)) {
    sendNotification(id);
}
```

However, marking before an external send can lose delivery if sending fails; marking after can duplicate. Durable exactly-once effects require an idempotency key and transactional/outbox state beyond an in-memory set.

## Scenario 3: Cache initialization

**Question:** Several threads may load the same configuration.

**Solution:** For static immutable configuration, use initialization-on-demand holder:

```java
final class ConfigProvider {
    private ConfigProvider() { }

    static Config get() {
        return Holder.INSTANCE;
    }

    private static class Holder {
        static final Config INSTANCE = loadConfig();
    }
}
```

Class initialization provides safe publication. If loading can fail transiently or needs refresh, use an explicit state/cache policy instead.

## Scenario 4: Unbounded executor queue

**Question:** Memory grows during a traffic spike even though worker count is fixed.

**Solution:** Tasks accumulate in an unbounded queue faster than workers complete them. Configure a bounded queue and rejection/backpressure policy, reduce upstream rate, expose queue/age metrics, and ensure downstream capacity. Increasing queue size converts rejection into latency and memory consumption.

## Scenario 5: Parallel stream corruption

```java
List<Result> output = new ArrayList<>();
inputs.parallelStream().forEach(x -> output.add(transform(x)));
```

**Solution:** `ArrayList` mutation is unsafe. Use a collection terminal operation:

```java
List<Result> output = inputs.parallelStream()
    .map(this::transform)
    .toList();
```

Then measure whether parallelism helps and ensure transformation is thread-safe.

## Scenario 6: `NullPointerException` during unboxing

```java
Map<String, Integer> counts = ...;
int count = counts.get("missing");
```

**Solution:** `get` returned null and unboxing failed. Use `getOrDefault`, `merge`, or explicitly distinguish absent from present-null according to the map contract.

## Scenario 7: Memory leak in thread pool

**Question:** Heap dump shows large objects retained through `ThreadLocal` entries.

**Solution:** Pool threads live much longer than tasks. Always call `remove()` in `finally`, avoid storing large/request-specific graphs, and prefer explicit context passing where practical. Note that stale keys can disappear while values remain retained until map cleanup.

## Scenario 8: API exposes mutable list

```java
public List<Item> getItems() {
    return items;
}
```

**Solution:** Callers can violate invariants. Return an immutable snapshot or view depending on intended semantics. Defensively copy input at construction and ensure contained elements are appropriately immutable.

## Scenario 9: Deadlock during transfers

**Question:** One thread locks account A then B; another locks B then A.

**Solution:** Establish a global ordering, such as lower account ID first. Handle equal IDs, keep the critical section short, and do not call slow external systems while holding account locks.

## Scenario 10: Slow endpoint with many virtual threads

**Solution:** Virtual threads reduce thread cost but do not increase database connections or CPU. Inspect database pool waits, downstream rate limits, synchronized pinning, CPU saturation, and queueing. Bound access to the actual scarce dependency and enforce deadlines.

## Scenario 11: Incorrect money calculation

```java
double total = 0.1 + 0.2;
```

**Solution:** Use `BigDecimal` with explicit currency, scale, and rounding policy:

```java
BigDecimal total = new BigDecimal("0.1").add(new BigDecimal("0.2"));
```

For a broader domain, create an immutable `Money` value that prevents adding different currencies.

## Scenario 12: Class-loader leak after redeployment

**Solution:** Long-lived platform threads, static registries, drivers, logging systems, or thread locals may retain application classes and their defining loader. Deregister resources on shutdown, stop application-created executors, remove thread locals, and inspect paths from GC roots to the old loader.

## Scenario 13: Lost interruption

**Question:** A service catches `InterruptedException` and continues.

**Solution:** Propagate the checked exception or restore the interrupt flag and exit the operation. Swallowing it prevents cancellation/shutdown protocols from working.

## Scenario 14: `ConcurrentModificationException`

**Question:** A loop removes elements directly from an `ArrayList`.

**Solution:** Use `Iterator.remove`, `removeIf`, or build a filtered collection. Copying the collection may avoid the exception but changes semantics and adds cost; understand whether concurrent mutation is expected.

## Scenario 15: Time-dependent test fails by region

**Solution:** Code uses the system default zone and current wall clock. Inject `Clock`, use explicit `ZoneId`, and represent the domain with appropriate `java.time` types. Tests use a fixed clock.

---

# 32. Technical Assessment Exercise Bank

Attempt these before reading the solutions.

## 32.1 Beginner exercises

1. Reverse a string without using a library reverse method. Clarify Unicode expectations.
2. Count character frequencies while preserving first-seen order.
3. Determine whether a string is a palindrome, ignoring case and non-alphanumeric characters.
4. Find the first non-repeated character.
5. Remove duplicates from a list while preserving order.
6. Find the second-largest distinct integer.
7. Group words by their first character.
8. Sort employees by salary descending, then name ascending.
9. Create an immutable `Money` class.
10. Implement correct equality and hashing for a `Book` value.

## 32.2 Intermediate exercises

11. Group anagrams.
12. Find the top K frequent values.
13. Merge overlapping intervals.
14. Implement an LRU cache.
15. Flatten a nested list using streams.
16. Build a frequency map using `Map.merge`.
17. Partition transactions into valid and invalid lists.
18. Find duplicate objects by a compound key.
19. Implement a generic method that copies values from one list to another using PECS.
20. Create a custom collector or equivalent reduction for summary statistics.

## 32.3 Advanced exercises

21. Build a thread-safe bounded blocking queue using a lock and conditions.
22. Implement a memoizing cache that avoids duplicate concurrent loads.
23. Combine two independent asynchronous service calls with timeout and failure handling.
24. Implement a rate limiter using a token-bucket model.
25. Detect a cycle in an employee-manager hierarchy.
26. Design an immutable event class containing nested collections.
27. Implement ordered task execution per customer while allowing customers to run concurrently.
28. Parse a huge file and calculate top error codes without loading the entire file.
29. Implement retries with exponential backoff, jitter, interruption, and retry classification.
30. Diagnose and correct a deliberately unsafe singleton.

## 32.4 JVM and design exercises

31. Explain why an object may be eligible for collection before its method finishes.
32. Diagnose rising resident memory with a stable Java heap.
33. Explain why identical class names produce `ClassCastException` in a plugin system.
34. Design a safe plugin interface across class loaders.
35. Explain how to benchmark `ArrayList` vs `LinkedList` correctly.
36. Design an API that returns absence without overusing `Optional`.
37. Refactor a switch-heavy notification service using strategies.
38. Make a mutable service safely publish refreshed configuration.
39. Explain how to shut down an executor without dropping accepted work indefinitely.
40. Choose between platform threads, virtual threads, async composition, and a reactive approach for three workloads.

---

# 33. Exercise Solutions

## 33.1 Beginner solutions

### 1. Reverse a string

Simple UTF-16 code-unit reversal:

```java
static String reverse(String input) {
    Objects.requireNonNull(input);
    char[] chars = input.toCharArray();
    for (int left = 0, right = chars.length - 1; left < right; left++, right--) {
        char temp = chars[left];
        chars[left] = chars[right];
        chars[right] = temp;
    }
    return new String(chars);
}
```

This can split surrogate pairs. A Unicode code-point-aware answer uses `input.codePoints().toArray()`, reverses code points, and constructs with `new String(codePoints, 0, length)`. User-perceived grapheme clusters are more complex still.

### 2. Character frequency preserving order

```java
static Map<Character, Integer> frequencies(String input) {
    Map<Character, Integer> result = new LinkedHashMap<>();
    for (char ch : input.toCharArray()) {
        result.merge(ch, 1, Integer::sum);
    }
    return result;
}
```

Clarify code units vs code points.

### 3. Palindrome

```java
static boolean isPalindrome(String text) {
    if (text == null) return false;

    int left = 0;
    int right = text.length() - 1;
    while (left < right) {
        while (left < right && !Character.isLetterOrDigit(text.charAt(left))) left++;
        while (left < right && !Character.isLetterOrDigit(text.charAt(right))) right--;

        if (Character.toLowerCase(text.charAt(left)) !=
            Character.toLowerCase(text.charAt(right))) {
            return false;
        }
        left++;
        right--;
    }
    return true;
}
```

O(n) time and O(1) auxiliary space for code-unit handling.

### 4. First non-repeated character

Count with `LinkedHashMap`, then return the first entry with count one. Alternatively use an array for a restricted alphabet. State the behavior when none exists, such as `OptionalInt`.

### 5. Deduplicate while preserving order

```java
static <T> List<T> distinctInOrder(List<T> input) {
    return new ArrayList<>(new LinkedHashSet<>(input));
}
```

This preserves the first occurrence, including one null if present. O(n) expected time and O(n) space.

### 6. Second-largest distinct integer

```java
static OptionalInt secondLargest(int[] values) {
    Integer largest = null;
    Integer second = null;

    for (int value : values) {
        if (largest == null || value > largest) {
            second = largest;
            largest = value;
        } else if (value != largest && (second == null || value > second)) {
            second = value;
        }
    }
    return second == null ? OptionalInt.empty() : OptionalInt.of(second);
}
```

O(n) time and O(1) space.

### 7. Group words by first character

```java
Map<Character, List<String>> grouped = words.stream()
    .filter(word -> word != null && !word.isEmpty())
    .collect(Collectors.groupingBy(
        word -> word.charAt(0),
        LinkedHashMap::new,
        Collectors.toList()
    ));
```

Define null/empty behavior rather than silently choosing it in an interview.

### 8. Sort employees

```java
Comparator<Employee> order =
    Comparator.comparing(Employee::salary,
                         Comparator.nullsLast(Comparator.reverseOrder()))
              .thenComparing(Employee::name)
              .thenComparing(Employee::id);
```

The ID provides deterministic ordering.

### 9. Immutable money

```java
public record Money(BigDecimal amount, Currency currency) {
    public Money {
        Objects.requireNonNull(amount);
        Objects.requireNonNull(currency);
        amount = amount.setScale(currency.getDefaultFractionDigits(),
                                 RoundingMode.UNNECESSARY);
    }

    public Money add(Money other) {
        if (!currency.equals(other.currency)) {
            throw new IllegalArgumentException("Currency mismatch");
        }
        return new Money(amount.add(other.amount), currency);
    }
}
```

Real policies must define rounding and currencies with unusual fraction behavior.

### 10. Book equality

For a value object, use a record or implement `equals`/`hashCode` from stable defining fields such as ISBN and edition. Decide whether title changes affect identity. Do not use mutable fields when the book will be a hash key.

## 33.2 Intermediate solutions

### 11. Group anagrams

```java
static List<List<String>> groupAnagrams(List<String> words) {
    Map<String, List<String>> groups = new LinkedHashMap<>();
    for (String word : words) {
        char[] chars = word.toCharArray();
        Arrays.sort(chars);
        groups.computeIfAbsent(new String(chars), ignored -> new ArrayList<>())
              .add(word);
    }
    return new ArrayList<>(groups.values());
}
```

For restricted alphabets, a frequency-vector key avoids O(m log m) sorting per word.

### 12. Top K frequent values

Build a frequency map, keep a min-heap of at most K entries ordered by frequency, and return results in descending order. Complexity O(n + u log k), where `u` is the number of unique values.

### 13. Merge intervals

Sort by start, then extend the current interval while the next overlaps. Complexity O(n log n). Clarify whether touching intervals `[1,2]` and `[2,3]` merge and whether bounds are closed or half-open.

### 14. LRU cache

Use a `HashMap<K, Node>` plus a doubly linked list for O(1) get/put/evict, or `LinkedHashMap` access order for a compact single-threaded solution. Define capacity zero, updates, nulls, and concurrency.

### 15. Flatten nested lists

```java
static <T> List<T> flatten(List<? extends List<? extends T>> nested) {
    return nested.stream()
        .flatMap(Collection::stream)
        .toList();
}
```

The result from `Stream.toList()` is unmodifiable by contract.

### 16. Frequency map

```java
Map<String, Integer> counts = new HashMap<>();
for (String value : values) {
    counts.merge(value, 1, Integer::sum);
}
```

### 17. Partition transactions

```java
Map<Boolean, List<Transaction>> partitioned = transactions.stream()
    .collect(Collectors.partitioningBy(this::isValid));
```

For a domain API, a result record with named `valid` and `invalid` lists is clearer than boolean keys.

### 18. Duplicate compound keys

Create an immutable compound-key record, count it in a map, then select keys with count greater than one:

```java
record CustomerKey(String normalizedEmail, LocalDate birthDate) { }
```

Normalization rules belong in one well-tested place.

### 19. Generic copy using PECS

```java
static <T> void copy(List<? extends T> source,
                     List<? super T> destination) {
    destination.addAll(source);
}
```

### 20. Summary statistics

For integers, `Collectors.summarizingInt` provides count, sum, minimum, maximum, and average. A custom collector must define supplier, accumulator, combiner, finisher, and characteristics correctly, especially for parallel use.

## 33.3 Advanced solution outlines

### 21. Bounded blocking queue

Use an array/deque guarded by `ReentrantLock`, with `notEmpty` and `notFull` conditions. `put` waits in a loop while full; `take` waits while empty. Signal the opposite condition after mutation. Release lock in `finally`, propagate interruption, and define close behavior.

### 22. Memoizing concurrent cache

Store a `CompletableFuture<V>` per key in `ConcurrentHashMap`. The winning caller creates/loads; others await the same future. Remove failed entries if retries should be allowed. Address expiration, cancellation, recursive loads, memory bounds, and whether blocking callers can exhaust an executor.

### 23. Combine service calls

Start both calls using a deliberate executor, apply individual or combined deadlines, use `thenCombine`, and map failures to domain outcomes. Cancel remaining work when one mandatory dependency fails where supported. Avoid blocking the same executor that must complete the futures.

### 24. Token bucket

Track available tokens and last-refill time using a lock or atomic state. Refill proportionally using a monotonic clock, cap at capacity, then consume if enough tokens exist. Define fairness, burst size, precision, and distributed coordination.

### 25. Manager cycle

Treat employees as a directed graph with at most one outgoing manager edge. Use DFS colors or follow parent chains with visiting/visited sets. Report the cycle path for diagnostics. Handle missing manager references separately.

### 26. Immutable nested event

Use a final class/record, validate all fields, copy maps/lists with `Map.copyOf`/`List.copyOf`, and ensure keys/values are immutable or transformed. Defensive copying is shallow unless nested values are also safe.

### 27. Ordered work per customer

Maintain a per-key serial queue/executor while dispatching different keys to a shared bounded executor. Clean up idle per-key state without racing new submissions. In distributed deployment, local ordering is insufficient; partition messages by key or coordinate ownership.

### 28. Huge file top errors

Read line by line, parse only required fields, count codes in a bounded map if code cardinality is small, then use a heap for top K. Define malformed-line handling, charset, compressed input, and whether approximate counting is acceptable for enormous cardinality.

### 29. Retry

Retry only classified transient failures. Use a maximum attempts/deadline, exponential backoff capped at a limit, randomized jitter, interruptible sleep, and idempotent operation. Record metrics. Never retry validation or authentication failures blindly.

### 30. Unsafe singleton

Fix publication with enum, static final initialization, initialization holder, or correctly volatile double-checked locking. Then question whether a singleton is required; constructor injection with one application-scoped instance often yields better tests.

## 33.4 JVM and design solution outlines

### 31. Early collection eligibility

The JIT may determine that an object will no longer be used before lexical method end and allow collection. Use `Reference.reachabilityFence` only for specialized cases involving external resources/native interaction; ordinary code should use explicit resource management.

### 32. Stable heap, rising RSS

Investigate direct buffers, thread count/stacks, JNI/native allocations, Metaspace/class loaders, code cache, memory mapping, allocator retention, and GC native structures. Use native-memory and OS-level tools in addition to heap dumps.

### 33. Plugin class cast

Each plugin loader defines its own copy of the class, so runtime identities differ. Place shared API types in a parent loader/module and let plugins implement those exact types.

### 34. Plugin interface

Keep a small stable parent-loaded API, use immutable DTOs or neutral serialized messages, isolate implementation dependencies, define lifecycle/cleanup, validate versions/capabilities, and prevent plugins from retaining host internals unnecessarily.

### 35. Benchmark lists

Use JMH, representative sizes, warmup/forks, randomized access patterns, and consumed results. Benchmark the actual operation: insertion after traversal is still O(n) for `LinkedList`. Include allocation and cache effects.

### 36. Absence API

Use `Optional` mainly for singular return values. Use empty collections for no elements, explicit result/error types when failure details matter, exceptions for exceptional contract failures, and nullable fields only with clear annotations/contracts.

### 37. Strategy refactor

Define a `NotificationChannel` contract or map channel type to strategy, inject dependencies, and keep orchestration separate from vendor adapters. Include retry, idempotency, rate limit, and preferences.

### 38. Refreshed configuration

Build an immutable configuration object completely, validate it, then publish through an `AtomicReference` or volatile reference. Readers obtain one consistent snapshot. Do not mutate a shared configuration object field by field.

### 39. Executor shutdown

Stop accepting new work, call `shutdown`, await termination with a deadline, then decide whether `shutdownNow` and interruption are safe. Preserve rejected/unfinished tasks durably if loss is unacceptable. Task code must cooperate with interruption.

### 40. Concurrency-model choice

- CPU-heavy numerical work: bounded platform-thread/fork-join pool near core count.
- Many independent blocking network calls: virtual threads with downstream limits and deadlines.
- A few dependent async calls: `CompletableFuture` composition can be appropriate.
- High-volume streaming with end-to-end backpressure: a reactive model may fit, at the cost of complexity.

---

# 34. Code-Output Questions and Traps

## 34.1 String identity

```java
String a = "ab";
String b = "a" + "b";
String c = new String("ab");
```

`a == b` is normally true because the compile-time constant is interned. `a == c` is false. All are content-equal. Do not generalize runtime concatenation as interned.

## 34.2 Post-increment

```java
int x = 5;
x = x++;
```

The post-increment produces old value 5, increments `x`, then assignment writes the old value back. Final `x` is 5. Avoid clever expressions with side effects.

## 34.3 Finally return

```java
static int value() {
    try {
        return 1;
    } finally {
        return 2;
    }
}
```

Returns 2 because `finally` replaces the pending return. This style is dangerous and should not be used.

## 34.4 Integer unboxing

```java
Integer value = null;
if (value == 0) { }
```

The comparison requires unboxing and throws `NullPointerException`.

## 34.5 List removal overload

```java
List<Integer> numbers = new ArrayList<>(List.of(1, 2, 3));
numbers.remove(1);
```

Removes the element at index 1, not value 1. Use `numbers.remove(Integer.valueOf(1))` to remove by value.

## 34.6 Mutable `Arrays.asList`

`Arrays.asList` returns a fixed-size list backed by the array. `set` works and updates the array; `add`/`remove` throw `UnsupportedOperationException`. Primitive arrays produce a one-element list containing the array.

## 34.7 Stream reuse

A stream can be consumed once. A second terminal operation throws `IllegalStateException`. Create a new stream from the source or collect reusable results.

## 34.8 NaN

`Double.NaN == Double.NaN` is false under primitive IEEE comparison. `Double.equals` and `Double.compare` have specified wrapper/ordering behavior suitable for collections; know which comparison the question uses.

## 34.9 Overload with null

If overloads accept unrelated types such as `String` and `Integer`, calling with `null` is ambiguous. If one parameter type is a subtype of the other, the more specific overload is selected.

## 34.10 Static hiding

Static method selection uses the reference's declared type, unlike overridden instance method dispatch. Calling static methods through instances is legal but misleading; call them through the class name.

---

# 35. Timed Mock Assessments

## Mock A: Beginner, 45 minutes

1. Explain JDK, JVM, bytecode, and JIT.
2. Implement the first non-repeated character problem.
3. Explain `==`, `equals`, and `hashCode` with a `HashSet` example.
4. Compare `ArrayList`, `HashSet`, and `TreeSet`.
5. Design an immutable `Address` class.
6. Explain checked and unchecked exceptions.
7. Identify five edge cases in your code.

## Mock B: Intermediate, 75 minutes

1. Group transactions by customer and calculate totals using streams.
2. Implement top K frequent values.
3. Explain type erasure and PECS.
4. Build an LRU cache and state its complexity.
5. Diagnose a mutable-key `HashMap` problem.
6. Compare loops, sequential streams, and parallel streams.
7. Explain class initialization order.

## Mock C: Advanced, 120 minutes

1. Implement a bounded producer-consumer queue.
2. Explain the Java Memory Model and safe publication.
3. Design concurrent memoization without duplicate loads.
4. Diagnose heap growth and rising GC pauses.
5. Combine asynchronous dependencies with deadline/failure policy.
6. Explain class-loader identity and plugin isolation.
7. Choose platform threads or virtual threads for a request service.
8. Review code for interruption, resource, and executor-shutdown bugs.

## Suggested scoring

| Dimension | Weight |
|---|---:|
| Correctness | 35% |
| Edge cases | 15% |
| Java/API fluency | 15% |
| Runtime/concurrency reasoning | 15% |
| Design and complexity | 10% |
| Communication | 10% |

---

# 36. Rapid-Fire Revision Bank

## Language and OOP

1. JDK vs JVM?
2. Primitive vs reference type?
3. Widening vs narrowing conversion?
4. Why does `byte + byte` produce `int`?
5. Is Java pass-by-reference?
6. Overloading vs overriding?
7. Abstract class vs interface?
8. Composition vs inheritance?
9. Static vs instance initialization?
10. Can private/static/final methods be overridden?

## Objects and types

11. `==` vs `equals`?
12. Equality and hashing contracts?
13. Why are mutable map keys dangerous?
14. Why is `String` immutable?
15. String pool and `intern`?
16. Autoboxing hazards?
17. Record immutability limitations?
18. Enum vs integer constant?
19. Shallow vs deep copy?
20. How do you create an immutable class?

## Collections and generics

21. `ArrayList` vs `LinkedList`?
22. `HashMap` vs `TreeMap`?
23. `HashMap` vs `ConcurrentHashMap`?
24. `HashSet` vs `LinkedHashSet`?
25. `Comparable` vs `Comparator`?
26. Iterator fail-fast behavior?
27. Invariance and wildcards?
28. Explain PECS.
29. What is type erasure?
30. Unmodifiable vs immutable collection?

## Functional Java

31. Functional interface?
32. Lambda vs anonymous class?
33. `map` vs `flatMap`?
34. Intermediate vs terminal stream operation?
35. Stateful stream operation?
36. `reduce` vs `collect`?
37. Risks of parallel streams?
38. `Optional.orElse` vs `orElseGet`?
39. Why avoid `Optional.get`?
40. When is a loop clearer than a stream?

## Concurrency

41. `start` vs `run`?
42. `sleep` vs `wait`?
43. `volatile` vs synchronized?
44. Atomicity vs visibility?
45. What is happens-before?
46. Deadlock vs starvation vs livelock?
47. `Runnable` vs `Callable`?
48. `Future` vs `CompletableFuture`?
49. Atomic classes vs locks?
50. Platform vs virtual threads?

## JVM

51. Heap vs stack?
52. Method area vs Metaspace?
53. Class loading stages?
54. Parent delegation?
55. `ClassNotFoundException` vs `NoClassDefFoundError`?
56. What are GC roots?
57. Can Java have memory leaks?
58. Stop-the-world pause?
59. JIT and escape analysis?
60. How do you diagnose `OutOfMemoryError`?

---

# 37. Four-Week Core Java Study Plan

## Week 1: Language and OOP

- Platform, types, methods, constructors, initialization, access control.
- OOP, equality, hashing, strings, wrappers, immutability.
- Solve beginner exercises and explain code-output traps.
- Implement two immutable value types.

## Week 2: Collections, generics, exceptions, and streams

- Collection selection and complexity.
- Generic classes, methods, wildcards, PECS, and erasure.
- Exceptions, try-with-resources, I/O, and time API.
- Lambdas, streams, collectors, and `Optional`.
- Solve intermediate exercises without notes.

## Week 3: Concurrency and JVM

- Threads, memory model, synchronization, volatile, interruption.
- Executors, futures, locks, atomics, concurrent collections, virtual threads.
- JVM areas, class loading, JIT, GC, and memory diagnosis.
- Implement producer-consumer and concurrent memoization.

## Week 4: Design and mock interviews

- Patterns, testing, performance, annotations, reflection, modules.
- Complete three timed mock assessments.
- Review mistakes and re-solve weak exercises.
- Practice explaining one real Java project end to end.

## Daily 90-minute routine

```text
20 minutes: revise one language/runtime topic
40 minutes: write and test one Java problem
20 minutes: explain choices, edge cases, and complexity aloud
10 minutes: record errors and schedule revision
```

---

# 38. Final Interview Checklist

Before a Core Java interview, make sure you can:

- Explain compilation, bytecode, JIT, and platform independence.
- Distinguish primitive/reference behavior and explain pass-by-value.
- Apply OOP without overusing inheritance.
- Implement correct equality, hashing, and immutability.
- Choose collections from semantics and complexity.
- Explain generics, variance, PECS, and type erasure.
- Manage exceptions and resources without hiding failures.
- Use lambdas, streams, collectors, and `Optional` deliberately.
- Explain threads, synchronization, volatile, interruption, and happens-before.
- Select executors, concurrent collections, atomics, and virtual threads appropriately.
- Explain JVM memory areas, class loading, garbage collection, and common memory failures.
- Diagnose concurrency, memory, performance, and class-loader scenarios methodically.
- Write readable, compilable Java with explicit edge-case behavior.
- State which behavior is guaranteed by Java and which is JVM implementation detail.

## Final interview principle

A strong Core Java answer goes beyond syntax. It connects language rules to runtime behavior and engineering consequences: why a mutable key breaks a hash map, why visibility differs from atomicity, why an unbounded executor queue causes latency and memory growth, or why identical class names can be incompatible across class loaders. Interviewers are looking for that chain of reasoning.
