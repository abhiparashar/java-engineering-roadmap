# 1.3 — Generics: Erasure and Everything It Breaks

> **The thesis of this file:** Java's generics are a **compile-time fiction**. The compiler checks your types, then deletes them. Every weird rule you've memorized — `new T[]` illegal, PECS, `@SafeVarargs`, bridge methods — is a downstream consequence of that one decision. Learn the decision and the rules become derivable instead of memorizable.

---

## 1.3.1 Erasure — The Decision That Explains Everything

### What actually happens

```java
class Box<T> {
    private T value;
    T get() { return value; }
    void set(T value) { this.value = value; }
}
```

After compilation, the class file contains:

```java
class Box {
    private Object value;
    Object get() { return value; }
    void set(Object value) { this.value = value; }
}
```

**`T` is gone.** Replaced by `Object` (or by the leftmost bound, if bounded):

```java
class Box<T extends Number> { T value; }
// erases to:
class Box { Number value; }
```

The type-safety you enjoy is enforced **entirely at compile time**, and then the compiler inserts casts at the call sites:

```java
Box<String> b = new Box<>();
b.set("hello");
String s = b.get();
```
```
$ javap -c Main
      12: invokevirtual #4    // Method Box.get:()Ljava/lang/Object;
      15: checkcast     #5    // class java/lang/String     <-- the compiler inserted this
      18: astore_2
```

That `checkcast` is the cast **you** would have written in Java 1.4. Generics didn't eliminate the cast — they moved it from your source into the compiler's output and guaranteed it can't fail. This is why generics are called **syntactic sugar over casts** and why they cost nothing at runtime.

### Why did they do this?

**Migration compatibility.** In 2004, Java had ~10 years of code using raw `List`, `Map`, `Vector`. Sun needed generics to be:
- **Binary compatible:** existing compiled jars must keep working, unrecompiled.
- **Bidirectional:** new generic code must call old raw code, *and* old code must call new generic code.

Erasure achieves both trivially: `List<String>` and raw `List` are **the same class at runtime**. There's exactly one `java.util.List`. Old code passing a raw `List` to new generic code works, because there's nothing to convert.

The alternative — **reification** (C#'s approach, where `List<string>` and `List<int>` are genuinely different runtime types) — is strictly more powerful, but C# could do it because .NET 2.0 could break the world; the ecosystem was 2 years old, not 10.

**Was it the right call?** Honest answer: it was the right call *for 2004*, and we've paid interest ever since. Neal Gafter (who implemented it) and Brian Goetz have both said as much publicly. Project Valhalla is, in part, an attempt to buy some of it back (§4.1).

### What survives erasure

**Erasure is not total** — and this trips up people who over-learn the slogan. Generic type information *is* preserved in the class file's **`Signature` attribute** for:

- Field declarations
- Method signatures (parameters and return types)
- Superclass and interface declarations
- Class type parameters

```java
class StringList extends ArrayList<String> { }
```
```
$ javap -v StringList
  Signature: #10       // Ljava/util/ArrayList<Ljava/lang/String;>;
```

**It's right there in the bytecode.** What's erased is the *runtime type of instances* — a `List<String>` object doesn't know it holds Strings. But the *declaration* `class StringList extends ArrayList<String>` retains its parameterization, because that's static structure, not instance state.

This distinction is the entire basis of the super type token pattern (§1.3.6). Hold onto it.

---

## 1.3.2 Why `new T[10]` Is Illegal

### Counter-question: *Walk me through the exact bug this prevents.*

The illegality is the **collision of two design decisions**: arrays are *covariant and reified*; generics are *invariant and erased*.

**Arrays are covariant** — `String[]` IS-A `Object[]`:
```java
Object[] objects = new String[10];   // legal! covariance
```
This was a deliberate 1995 decision (before generics existed) so you could write `Arrays.sort(Object[])` once. The cost: it's **unsound**, and Java patches the hole at runtime:
```java
objects[0] = Integer.valueOf(42);    // compiles fine
// ArrayStoreException at RUNTIME
```
Every array store carries a **runtime type check**. That's why arrays must be **reified** — a `String[]` object *knows* it's a `String[]`. It has to, or the check would be impossible.

**Generics are invariant** — `List<String>` is NOT a `List<Object>`:
```java
List<Object> objects = new ArrayList<String>();   // COMPILE ERROR
```
The compiler rejects it, so no runtime check is needed, so no runtime type is needed, so erasure is viable. Invariance and erasure are two sides of one coin.

**Now collide them:**

```java
// If this were legal:
T[] array = new T[10];              // erases to: Object[] array = new Object[10];

// Then:
class Box<T> {
    T[] items = new T[10];          // really an Object[]
    T[] getItems() { return items; }
}

Box<String> box = new Box<>();
String[] strings = box.getItems();  // compiler inserts (String[]) — ClassCastException!
```

The array is *actually* an `Object[]`, and `Object[]` is not a `String[]`. The cast fails. But worse — you can break heap safety:

```java
Object[] objects = box.getItems();  // fine, Object[] is Object[]
objects[0] = Integer.valueOf(42);   // NO ArrayStoreException — it really IS an Object[]!

String s = box.getItems()[0];       // ClassCastException, far from the actual bug
```

The array's runtime check — the safety net that makes covariance survivable — **silently stops working**, because the array's real type is `Object[]`, not `String[]`. You've created a container that accepts anything and blows up at a random later read. That's **heap pollution**: the heap now contains an object whose static type is a lie.

**So the rule is:** you cannot create an array of a non-reifiable type, because arrays need reified types to enforce their runtime check, and generics have no reified types to give.

### Counter-question: *So how does `ArrayList` implement its backing array?*

**It cheats — with an `Object[]` and an unchecked cast, and it's careful about where the lie lives.**

```java
// java.util.ArrayList
transient Object[] elementData;      // NOT E[] — deliberately

@SuppressWarnings("unchecked")
E elementData(int index) {
    return (E) elementData[index];   // unchecked cast, on read
}

public E get(int index) {
    Objects.checkIndex(index, size);
    return elementData(index);
}
```

The field is `Object[]`, and the cast to `E` happens on **read**, inside a method annotated `@SuppressWarnings("unchecked")`. At runtime that cast erases to nothing (the *caller's* `checkcast` does the real work). It's safe because `ArrayList` privately guarantees only `E` values ever go in.

**The key insight — why `Object[]` and not `E[]`:**

```java
// A naive implementation:
class Naive<E> {
    private E[] data = (E[]) new Object[10];   // "works"
    public E[] toArray() { return data; }       // BOOM: ClassCastException at the caller
}
```

If the field were declared `E[]`, the compiler would insert a `checkcast` to `Object[]`→`E[]` at any point the array *escapes*. By declaring it `Object[]` and casting only individual **elements** on read, `ArrayList` confines the unchecked cast to a place where erasure makes it a no-op.

**The rule to steal:** cast the **element**, not the **array**. It's why `ArrayList` never leaks its internal array as `E[]` — `toArray()` returns `Object[]`, and the `toArray(T[] a)` overload takes a caller-supplied array *precisely so the caller provides the reified type*:

```java
public <T> T[] toArray(T[] a) {
    if (a.length < size)
        return (T[]) Arrays.copyOf(elementData, size, a.getClass());   // reflection gets the real type
    System.arraycopy(elementData, 0, a, 0, size);
    // ...
}
```

`a.getClass()` recovers the reified component type from the array **the caller passed in**. The caller supplies the runtime type that erasure destroyed. That's the standard workaround: when you need a reified type, **make someone hand you a `Class<T>` or a `T[]`**.

```java
// The generic-array-creation idiom, done right:
@SuppressWarnings("unchecked")
static <T> T[] newArray(Class<T> type, int size) {
    return (T[]) Array.newInstance(type, size);   // reflection creates a properly reified array
}
```

---

## 1.3.3 Wildcards and PECS

### Counter-question: *Explain PECS with `Collections.copy`.*

```java
public static <T> void copy(List<? super T> dest, List<? extends T> src)
```

**PECS = Producer Extends, Consumer Super.**

- `src` **produces** values (you read `T` out of it) → `? extends T`
- `dest` **consumes** values (you write `T` into it) → `? super T`

Why each is necessary:

**`? extends T` (a producer) is safe to read from, unsafe to write to:**
```java
List<? extends Number> nums = new ArrayList<Integer>();
Number n = nums.get(0);          // SAFE: whatever it holds IS-A Number
nums.add(Integer.valueOf(1));    // COMPILE ERROR
```
Why can't you add? Because `List<? extends Number>` means "a list of *some specific but unknown* subtype of Number." It might be a `List<Double>`. Adding an `Integer` to a `List<Double>` would be heap pollution. The compiler doesn't know which subtype, so it forbids **all** writes.

The only thing you can add to a `List<? extends T>` is **`null`** — the one value belonging to every reference type.

**`? super T` (a consumer) is safe to write to, useless to read from:**
```java
List<? super Integer> list = new ArrayList<Number>();
list.add(Integer.valueOf(1));    // SAFE: whatever it is, it holds Integers or supertypes
Integer i = list.get(0);         // COMPILE ERROR
Object  o = list.get(0);         // fine — Object is the only guarantee
```
"Some unknown supertype of Integer" could be `List<Number>` or `List<Object>`. Adding an `Integer` is always fine (every supertype accepts it). But reading gives you... something above `Integer`. The compiler's only safe assumption is `Object`.

**Now `copy` reads as English:** read `T`s out of `src` (so `src` may hold any subtype of `T`), write them into `dest` (so `dest` may be a list of any supertype of `T`). Maximum flexibility:

```java
List<Object> dest = new ArrayList<>(...);
List<Integer> src = List.of(1, 2, 3);
Collections.copy(dest, src);   // T inferred as Integer; Object is a super of Integer. Works.
```
Without wildcards (`copy(List<T>, List<T>)`), this call would be rejected — `List<Object>` and `List<Integer>` aren't the same `T`.

**The mnemonic that actually helps:** ask *"which direction does data flow?"* Data flowing **out** of a parameter → `extends`. Data flowing **in** → `super`. Both → no wildcard (an *invariant* `List<T>`; you've lost flexibility, and that's correct).

And the corollary most people miss: **never use a wildcard on a return type.** It forces the wildcard onto your callers, virally.

### Counter-question: *Why is `List<Object>` not a supertype of `List<String>`, but `List<?>` is a supertype of both?*

**Part 1 — invariance is required for soundness.** If `List<String>` were a `List<Object>`:
```java
List<String> strings = new ArrayList<>();
List<Object> objects = strings;      // IF this were legal...
objects.add(Integer.valueOf(42));    // ...compiles fine, no runtime check exists...
String s = strings.get(0);           // ClassCastException, and the heap is polluted
```
Arrays survive the equivalent because they carry a runtime check (`ArrayStoreException`). Generics have **no runtime check** — erasure removed the type. So the check must happen at compile time, and the only sound compile-time rule is invariance.

**This is why arrays are covariant and generics aren't: reification buys you covariance at the price of a runtime check. Erasure can't pay that price, so it buys invariance instead.**

**Part 2 — `List<?>` is the *unbounded wildcard*: "a list of some specific unknown type."** It's a supertype of every parameterization because it makes the *weakest* claim. And because the type is unknown:

```java
List<?> list = new ArrayList<String>();
Object o = list.get(0);       // OK — everything is an Object
list.add("hello");            // COMPILE ERROR — unknown type; "hello" might not fit
list.add(null);               // OK — null fits every reference type
int n = list.size();          // OK — doesn't involve the type parameter
list.clear();                 // OK — same
```

`List<?>` is the **read-only-as-Object** view. It's what you use when you genuinely don't care about the element type: `void printAll(List<?> list)`.

**`List<?>` vs raw `List` — the distinction that matters:**

```java
List raw = new ArrayList<String>();
raw.add(Integer.valueOf(42));       // compiles with an unchecked WARNING. Heap polluted.

List<?> wild = new ArrayList<String>();
wild.add(Integer.valueOf(42));      // compile ERROR. Safe.
```

Raw types **turn off generic type checking entirely** — they exist only for pre-2004 compatibility. `List<?>` keeps checking on and expresses "I don't know the type." **Raw types are unsafe; unbounded wildcards are safe.** Use `List<?>`; never use raw types in new code.

(Nastier still: using a raw type erases generics on *unrelated* members — `List raw = ...; for (String s : raw.subList(0,1))` won't even compile, because raw-typing the receiver strips generics from the whole signature. Raw types are contagious.)

---

## 1.3.4 Bridge Methods

### Counter-question: *Show me a class where the compiler must generate one.*

The setup: erasure can silently **break polymorphism**. Bridge methods are the patch.

```java
public class Node<T> {
    public T data;
    public void setData(T data) { this.data = data; }
}

public class MyNode extends Node<Integer> {
    @Override public void setData(Integer data) { super.setData(data); }
}
```

After erasure:
- `Node.setData` erases to `setData(Object)`
- `MyNode.setData` is declared as `setData(Integer)` — **that's a different signature!**

In the JVM, method overriding requires an **exact signature match**. `setData(Integer)` does not override `setData(Object)` — it *overloads* it. Polymorphism would break:

```java
Node n = new MyNode();
n.setData(Integer.valueOf(42));   // dispatches to Node.setData(Object) — WRONG method
```

**The compiler fixes this by generating a bridge method** in `MyNode`:

```java
// Synthetic, generated — you never wrote this:
public void setData(Object data) {      // matches the erased superclass signature
    setData((Integer) data);            // checkcast, then delegate to the real one
}
```

Verify it:
```
$ javap -c MyNode
  public void setData(java.lang.Integer);       <-- yours
  public void setData(java.lang.Object);        <-- the bridge (flagged ACC_BRIDGE|ACC_SYNTHETIC)
    Code:
       0: aload_0
       1: aload_1
       2: checkcast     #4   // class java/lang/Integer     <-- where ClassCastException lives
       5: invokevirtual #5   // Method setData:(Ljava/lang/Integer;)V
       8: return
```

Now `Node n = new MyNode(); n.setData(x)` dispatches to the bridge, which casts and calls your real method. Polymorphism restored.

**And here's the payoff:**
```java
Node n = new MyNode();
n.setData("oops");        // compiles (raw type!) — ClassCastException at RUNTIME
```
That `ClassCastException` comes from **line 2 of a method you never wrote**, in a stack frame you can't find in your source. That's a bridge method surfacing.

Bridges are also generated for **covariant return types**:
```java
class Base   { Object get() { ... } }
class Derived extends Base { @Override String get() { ... } }   // covariant return
// compiler generates: Object get() { return (String) this.get(); }  — a bridge
```

### Counter-question: *What breaks in reflection if you forget bridges exist?*

**You get duplicate methods, and you pick the wrong one.**

```java
for (Method m : MyNode.class.getDeclaredMethods()) {
    System.out.println(m);
}
// public void MyNode.setData(java.lang.Integer)
// public void MyNode.setData(java.lang.Object)     <-- the bridge shows up!
```

Two methods named `setData`. Any framework that reflects over methods — Spring, Jackson, Hibernate, JUnit, every mapper — must filter them:

```java
// The correct idiom:
if (method.isBridge() || method.isSynthetic()) continue;
```

Forget it and you get:
- **Annotations vanish.** Bridges **do not inherit annotations** from the method they bridge (mostly — the rules are subtle and have changed across versions). So `@Transactional public void setData(Integer)` has a bridge `setData(Object)` with *no* `@Transactional`. If your proxy binds to the bridge, **your transaction silently doesn't happen.** This is a real, historical Spring bug class — `org.springframework.core.BridgeMethodResolver` exists solely to deal with it.
- **Double invocation.** A framework calling every matching method calls both, and the bridge delegates to the real one → your logic runs twice.
- **Parameter type confusion.** `getParameterTypes()` on the bridge gives `Object`, not `Integer`, so type-driven injection or deserialization picks the wrong converter.

**The lesson:** every reflection loop needs `isBridge() || isSynthetic()` filtering. If you ever write annotation-processing or proxy code (you will, in §2.5), this is a bug you'll otherwise ship.

---

## 1.3.5 Heap Pollution, Varargs, and `@SafeVarargs`

**Heap pollution:** when a variable of a parameterized type refers to an object that is not of that type. The heap contains a lie.

Generic varargs are a factory for it, because **varargs create an array**, and we just established that arrays of generic types can't exist:

```java
static <T> void dangerous(List<T>... lists) {   // warning: possible heap pollution
    Object[] array = lists;                      // List<T>[] IS-A Object[] (covariance)
    array[0] = List.of(42);                      // pollution: an Integer list in a List<String>[]
    T first = lists[0].get(0);                   // ClassCastException, far from the crime
}

dangerous(List.of("a"), List.of("b"));           // caller thinks T = String
```

The compiler creates `new List[]{...}` — an array of the **erased** type. `List[]` has no element type check, so covariance lets you store anything.

**Why is it allowed at all?** Because most generic varargs methods are perfectly safe — `List.of(T...)`, `Arrays.asList(T...)`, `EnumSet.of(E...)` all just *read* from the array. Banning generic varargs would break the JDK's own API.

**`@SafeVarargs` is your signed promise that the method:**
1. Does not **store** anything into the varargs array
2. Does not let the array **escape** (return it, pass it to untrusted code, assign it to a field)

```java
@SafeVarargs
static <T> List<T> flatten(List<? extends T>... lists) {
    List<T> result = new ArrayList<>();
    for (List<? extends T> l : lists) result.addAll(l);   // read only. Safe.
    return result;
}
```

`@SafeVarargs` is only legal on `static`, `final`, or `private` methods (Java 9+ for private) — **because an overridable method can't make promises for its overrides.** A subclass could override and pollute, and the annotation would be a lie. That constraint isn't arbitrary bureaucracy; it's the annotation being honest about what it can guarantee.

**If you can't honestly annotate it, take a `List` instead of varargs.** `flatten(List<List<T>>)` has no array and no problem.

---

## 1.3.6 Super Type Tokens — Recovering What Erasure "Destroyed"

### Counter-question: *How does Jackson's `TypeReference<List<User>>` work if erasure destroyed the type?*

```java
List<User> users = mapper.readValue(json, new TypeReference<List<User>>() {});
//                                        ^^^ note the {} — an anonymous SUBCLASS
```

Why does that anonymous subclass matter? Because of the thing we established in §1.3.1: **erasure removes instance types, but the `Signature` attribute preserves *declarations*.**

`new TypeReference<List<User>>() {}` creates an anonymous class whose **superclass declaration** is `TypeReference<List<User>>`. That declaration is structure, not instance state — so it's baked into the class file:

```java
public abstract class TypeReference<T> {
    protected final Type type;

    protected TypeReference() {
        Type superClass = getClass().getGenericSuperclass();
        //                          ^^^^^^^^^^^^^^^^^^^^^^^ reads the Signature attribute
        if (superClass instanceof Class) {
            throw new IllegalArgumentException(
                "Internal error: TypeReference constructed without actual type information");
        }
        this.type = ((ParameterizedType) superClass).getActualTypeArguments()[0];
        //                                          ^^^^^^^^^^^^^^^^^^^^^^^^ → List<User>
    }

    public Type getType() { return type; }
}
```

`getGenericSuperclass()` reads the `Signature` attribute and returns a `ParameterizedType` describing `TypeReference<List<User>>`. Pull out argument [0] → a full `Type` tree for `List<User>`, with `User` intact.

**This is why the `{}` is mandatory.** Without it:
```java
new TypeReference<List<User>>()      // ERROR: TypeReference is abstract, can't instantiate
```
And if it weren't abstract, `getClass()` would return `TypeReference` itself, `getGenericSuperclass()` would return plain `Object`, and there'd be no parameterization to read. **The anonymous subclass exists solely to create a class file that records the type.** Notice the constructor throws if you somehow bypass it — the library defends the invariant.

Guava's `TypeToken` and Spring's `ParameterizedTypeReference` are the same trick. So is Gson's `TypeToken`. Once you see it, you see it everywhere.

### Counter-question: *So erasure isn't total — what exactly is preserved?*

**Preserved (in the `Signature` attribute):**
- Class/interface declarations: `class Foo extends Bar<Baz>`, `implements List<String>`
- Field declarations: `private Map<String, List<Integer>> data;`
- Method signatures: parameter and return types
- Type parameter declarations and bounds: `<T extends Comparable<? super T>>`

**Erased (gone at runtime):**
- The type argument of any **instance**. A `List<String>` object has no idea. `new ArrayList<String>().getClass()` is just `ArrayList.class`.
- Type parameters inside method **bodies** — locals aren't recorded.

**The distinction in one line:** *static structure survives; instance types don't.*

```java
class Holder {
    private List<String> field;    // preserved: Ljava/util/List<Ljava/lang/String;>;
}

Field f = Holder.class.getDeclaredField("field");
f.getType();          // interface java.util.List           <-- erased
f.getGenericType();   // java.util.List<java.lang.String>   <-- preserved!
```

`getType()` vs `getGenericType()`. Every serialization framework in Java lives on the second one.

**And this is exactly why generic *fields* are deserializable but generic *locals* aren't:**
```java
// Works: the field declaration records List<User>
class Response { public List<User> users; }
mapper.readValue(json, Response.class);

// Doesn't: nothing records the type argument
List<User> users = mapper.readValue(json, List.class);   // gives List<LinkedHashMap>!
```
That second one is the #1 Jackson bug in existence: you get a `List<LinkedHashMap>` and a `ClassCastException` on first access. Now you know *precisely* why — and why `TypeReference` fixes it.

---

## 1.3.7 Recursive Bounds — `Enum<E extends Enum<E>>`

The declaration that makes everyone's eyes glaze over:

```java
public abstract class Enum<E extends Enum<E>> implements Comparable<E>
```

"E is a type that extends Enum of itself." It looks circular. It isn't — it's the **self-type idiom**, and once it clicks it's genuinely elegant.

**The problem it solves.** `Enum` wants `compareTo` to accept *only the same enum type*:

```java
Day.MONDAY.compareTo(Month.JANUARY)   // must NOT compile
```

Try the naive declaration:
```java
class Enum implements Comparable<Enum> { }
// Then compareTo(Enum) accepts ANY enum. Day vs Month compiles. Bad.
```

The recursive bound fixes it. When you write:
```java
enum Day { MONDAY, TUESDAY }
```
the compiler generates `class Day extends Enum<Day>`. Substituting `E = Day`:
- Bound check: is `Day extends Enum<Day>`? **Yes.** ✓
- So `Day implements Comparable<Day>` → `compareTo(Day)`.

`Day.MONDAY.compareTo(Month.JANUARY)` fails to compile, because `Month` isn't a `Day`. **The recursive bound is how a supertype says: "my subtype must tell me its own name, so I can use it in my signatures."**

**Read it as:** `E extends Enum<E>` = *"E is the concrete subtype currently being defined."*

**The pattern you'll use it for** — self-returning builders that survive inheritance:

```java
abstract class Builder<T extends Builder<T>> {
    protected String name;

    @SuppressWarnings("unchecked")
    public T name(String name) {
        this.name = name;
        return (T) this;          // returns the CONCRETE type, not Builder
    }

    public abstract Product build();
}

class PizzaBuilder extends Builder<PizzaBuilder> {
    private int size;
    public PizzaBuilder size(int size) { this.size = size; return this; }
    public Pizza build() { return new Pizza(name, size); }
}

// Chains correctly across the hierarchy:
new PizzaBuilder().name("margherita").size(12).build();
//                 ^^^^ returns PizzaBuilder, not Builder — so .size() is visible
```

Without the recursive bound, `name()` returns `Builder`, and `.size(12)` doesn't compile — you'd be forced to order your calls subclass-first. This is Bloch's Item 2 builder pattern for class hierarchies, and the `(T) this` cast is the known, contained wart (the `getThis()` trick makes it explicit and cast-free).

---

## Practice

### Drill — Type-safe heterogeneous container (2 days)

Bloch Item 33. Build a map whose *keys are types*:

```java
public class Favorites {
    private final Map<Class<?>, Object> favorites = new HashMap<>();

    public <T> void put(Class<T> type, T instance) {
        favorites.put(Objects.requireNonNull(type), type.cast(instance));
        //                                          ^^^^^^^^^^ dynamic cast = runtime safety
    }

    public <T> T get(Class<T> type) {
        return type.cast(favorites.get(type));
        //     ^^^^^^^^^ NOT (T) — a real, checked cast
    }
}

var f = new Favorites();
f.put(String.class, "Java");
f.put(Integer.class, 42);
String s = f.get(String.class);    // type-safe, no cast at the call site
```

**The map is `Map<Class<?>, Object>` — heterogeneous — yet the API is fully type-safe.** The trick: `Class<T>` is a **type token**, a reified carrier for the type erasure removed, and `type.cast()` checks it at runtime instead of relying on an unchecked cast.

**Then break it and understand each break:**

1. **Raw-type attack:**
   ```java
   Favorites f = new Favorites();
   ((Favorites) f).put((Class) Integer.class, "not an integer");
   ```
   Does `type.cast(instance)` in `put` save you? (Yes — that's exactly why the cast is in `put` and not just `get`. Try removing it and watch the failure move to a distant `get`.)

2. **The generic-type limitation:**
   ```java
   f.put(List<String>.class, ...);   // doesn't compile — no such thing
   ```
   `List<String>.class` doesn't exist. There is exactly one `List.class`. So the container **cannot distinguish `List<String>` from `List<Integer>`.**

3. **Fix it with super type tokens.** Replace `Class<T>` with your own `TypeRef<T>`:
   ```java
   public abstract class TypeRef<T> {
       private final Type type;
       protected TypeRef() {
           Type sc = getClass().getGenericSuperclass();
           if (sc instanceof Class) throw new IllegalArgumentException("missing type parameter");
           this.type = ((ParameterizedType) sc).getActualTypeArguments()[0];
       }
       public Type getType() { return type; }
       @Override public boolean equals(Object o) { /* by type */ }
       @Override public int hashCode()          { /* by type */ }
   }

   f.put(new TypeRef<List<String>>() {}, List.of("a"));
   f.put(new TypeRef<List<Integer>>() {}, List.of(1));   // DIFFERENT key now
   ```
   Note you must implement `equals`/`hashCode` on `TypeRef` (delegating to `Type`) or every anonymous subclass is a distinct key — §1.1.3 meeting §1.3.6. Note also you **lose the runtime `cast()` check** — `Type` can't cast. You've traded runtime safety for expressiveness. **Document that trade.**

**Deliverable — the README is the assignment.** For each design decision, state exactly which property of erasure forced it:
- Why is the field `Map<Class<?>, Object>` and not `Map<Class<T>, T>`? (No `T` at the class level; the *methods* are generic, not the class.)
- Why `type.cast()` rather than `(T)`? (Unchecked casts erase to nothing; `Class.cast` is a real check. **The unchecked cast fails far from the bug; the dynamic cast fails at the bug.**)
- Why does `put` cast at all? (To fail at insertion, not retrieval.)
- What exactly did you lose moving to `TypeRef`, and what did you gain?

If you can write that README, you understand erasure better than most engineers with ten years of Java.

---

## Self-Check

- [ ] Explain erasure as a **migration-compatibility** decision, and name what reification would have bought
- [ ] Derive `new T[]`'s illegality from covariance + reification vs invariance + erasure — with the heap-pollution counterexample
- [ ] Explain why `ArrayList`'s field is `Object[]` and not `E[]`, and why the cast is on the **element**
- [ ] Explain how `toArray(T[] a)` recovers a reified type from the caller
- [ ] Explain PECS from "which way does data flow," including why `add` fails on `? extends` and `get` degrades to `Object` on `? super`
- [ ] Distinguish `List<?>` from raw `List` — one is safe, one disables checking
- [ ] Write a class forcing a bridge method; show the `javap` output; explain why frameworks must call `isBridge()` — and the `@Transactional`-vanishing bug that follows if they don't
- [ ] State `@SafeVarargs`'s two promises and why it's restricted to static/final/private
- [ ] Explain how `TypeReference` recovers `List<User>` via the `Signature` attribute, and why the `{}` is load-bearing
- [ ] Distinguish `getType()` from `getGenericType()` — and use it to explain Jackson's `List<LinkedHashMap>` bug
- [ ] Read `Enum<E extends Enum<E>>` aloud as "E is the concrete subtype being defined," and build a self-returning builder

---

**Next:** [`04-io-nio-serialization.md`](04-io-nio-serialization.md) — where a missing buffer costs you 100×, and a `readObject` costs you the whole server.
