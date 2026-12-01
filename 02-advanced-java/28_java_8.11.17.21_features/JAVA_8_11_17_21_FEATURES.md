
Java 8: is the functional programming revolution.

Lambda expressions
==
the foundational segments of the functional programming.
it is the anonymous function that takes the parameters (optional) and
computes some logic init.

Runnable task = () -> System.out.println("task running");

Internal working of Lambda expression
==
Lambdas are NOT compiled into anonymous inner classes (no extra .class file per lambda)
instead it invokes the compiler generates the invokedynamic byte code instructtion at runtime, 
uses LambdaMetaFactory to dynamically generate the implementing class once, lazily only first time it been uses, 
and caches it for further invokations.

![img.png](img.png)

Function interfaces
==
foundational segments of the lambda expressions usage.
the special interface that contains only one abstract method inside it, multiple
default and static methods can exits.

Builtin functional interfaces are:
==
Predicate<T> - test() - Boolean
Function<T, R> - apply() - R
Supplier<T> - get() - T
Consumer<T> - accept() - void
BiFunction<T t, U u, R r> - apply(T t, U u)
UnaryOperator<T> - apply(t t)
BinaryOperator<T t1, T t2> - apply(T t1, T t2)

Method references:
==
Method ref's are the short-hand notations for lambda expressions, the main advantage is instead writing the tradition lambda logic
simple we can use the method references for better code redability.

these are the syntactic representations/ shorthand notations for lambda expressions
these method references offer readability of the code.

// 1. Static method reference
Function<String, Integer> parse = Integer::parseInt;

// 2. Instance method of a particular object
String greeting = "Hello";
Supplier<Integer> len = greeting::length;

// 3. Instance method of an arbitrary object of a particular type
Function<String, Integer> len2 = String::length;

// 4. Constructor reference
Supplier<ArrayList<String>> listMaker = ArrayList::new;


Optional<T> class:
==
It is designed to force the explicit handling of NULL pointer exceptions.
To handle the null-pointer exceptions
Optional<String> name = Optional.ofNullable(getName());
String result = name.map(String::toUpperCase).orElse("UNKNOWN");

New Date/Time API:
==
Old java.util.Date/Calender - were mutable, and not thread-safe , had confusing internal complexities.
Key design principle: Every class in java.time is immutable and thread-safe — plusDays(), plusWeeks() etc. 
all return NEW instances, never modify the original (unlike the old mutable Calendar.add()).


Java 9/10 - short lived releases, but java 11 inherits them:
==

Java 9 — Module System (JPMS / Project Jigsaw)
Definition: A way to organize code into explicit modules with declared dependencies and controlled exposure of packages, via a module-info.java file at the root of a module.

Why it matters: Before modules, everything on the classpath was globally visible — any class could access any public class from any JAR. Modules enforce strong encapsulation — only explicitly exports-ed packages are accessible to other modules, improving security and reducing "JAR hell."

Also from Java 9: JShell (interactive REPL for Java), private interface methods, improved try-with-resources (can use effectively-final variables directly).


Java 11 LTS (2018, Refinement Releases)
==

#### 1. New String Methods:
" hello ".isBlank();              // false (has non-whitespace)
"   ".isBlank();                  // true
" Hello ".strip();                // "Hello" (unicode-aware trim, better than old trim())
" Hello ".stripLeading();         // "Hello "
" Hello ".stripTrailing();        // " Hello"
"ab\ncd".lines().count();         // 2 - splits into a Stream<String> of lines
"ab".repeat(3);                   // "ababab"

#### 2. var in Lambda Parameters:
(var x, var y) -> x + y; // allows annotations on lambda params, e.g. (@NonNull var x, var y) -> ...

#### 3. Files.readString() / Files.writeString()
String content = Files.readString(Path.of("data.txt")); // one-liner, no Streams/Readers boilerplate
Files.writeString(Path.of("out.txt"), "Hello World");

#### 4. New HTTP Client (standardized, java.net.http)
Replaces the old clunky HttpURLConnection with a modern, fluent API supporting HTTP/2 and both sync and async requests.


Java 17 LTS (Major Language Modernization)
==

