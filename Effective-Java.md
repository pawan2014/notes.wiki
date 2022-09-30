# Object creation
## Static factory method vrs Constructor
* Enhance code readability. like valueOf is better than calling new. if multiple constructors then it bring more value where each static method can be named appropriately to represent what it the object returned
* Provide an opportunity to implement logic for returning the cached object, or prepopulated object. once case is immutable class returning same object or create a new object with different values. Like collection has many methods that can make a immutable List to Immutable.

* Enable Code to interface or subtypes. Below example static method return  one type of subtype of enum. Client call is 
` Set<ElementModifier> modifiers = EnumSet.noneOf(ElementModifier.class);` Where as below is the implementation
`public static <E extends Enum<E>> EnumSet<E> noneOf(Class<E> elementType) {
        Enum<?>[] universe = getUniverse(elementType);
        if (universe == null)
            throw new ClassCastException(elementType + " not an enum");

        if (universe.length <= 64)
            return new RegularEnumSet<>(elementType, universe);
        else
            return new JumboEnumSet<>(elementType, universe);
    }`

* some keyworks to use from, of, valueOf, getInstance, newType like newBufferReader
* Note : if class need to be inherited where super constuctors need to be called to create object then static method approach may not work. Also document well you different ways to creating object in main java doc, to make user aware of possible ways.
* if there are many options paramater while creating a new object then better use Builder Pattern (Lombok)


## Encourage composition over inheritance
if a subclass really is a subtytpe of superclass(is a relationship) then only apply inheritance else maintain the has a relationship 
by putting a private instance
Constructors must not invoke overridable methods,But Safe to invoke private methods, final methods, and static methods,
none of which are overridable, from a constructor.

## Interfaces over abstract classes
Allow Mixin - where some extra behavior is added to it primary behavior. Like Comparable interface


## Use interfaces only to define types
no more constant interface , poor use

## Where to define constant 
As close to the class or package to which it is tied to. add to same class or interface
As Enum in Enum 
or Define in noninstantiable utility classes

## TAG Classes
a class which can exhibit either one of the intended behavior by tagging.
refactor by extracting out the core functionality into a abstract class and the extending into implementation classes


## Use Builder Pattern , when there are many optional constructor values
use lombok builder pattern for creating object by changing method calls
`
Person.builder()
.name("Adam Savage")
.city("San Francisco")
.job("Mythbusters")
.job("Unchained Reaction")
.build();
`
** Don't create string with new keyword
use the below method to create string rather than using new constructor
`String s = "Hello World "; `
object will be reused by any other code running in the same virtual machine that happens to contain the same string literal. this concept can be applied to scenarios like creating Pattern object for regex where creating same object multiple times is not performant. rather create once and cache it.

## Look out for cases where primitives can be used instead of to boxed primitives
Like use of Long object in a loop to sum and finally return a long

## Defensive Copying
you cannot change the state of an immutable object once created. in case you want to make a change then make a copy of same where these two objects don't point to shared object. Do deep cloning 



## try with resource
resources that are AutoCloseable should be wrapped with try(resource){}

## Always override hascode if you override equals
## Minimizes accessibility of classes and members
Make class least accessible as possible.
No public static final array field ever

## Immutable classes
all classes should be immutable unless there is a dare need for a mutable
no method to make the state change
final class, all fields private and final 
if class is passed a mutable object, then make defensive copies before it is stored internally
if entire class not possible to be mutable then reduce as much as mutability as possible

## Lambda
Block of code that is assigned to a functional interface
` people.sort((p1, p2) -> p1.name.compareTo(p2.name)); `

Only specify the types when compiler needs it.
`
// prefer
(p1, p2) -> p1.name.compareTo(p2.name);
// avoid
(Person p1, Person p2) -> p1.name.compareTo(p2.name);
`

Do not use parameter brackets when optional
`
// prefer
str -> str.toUpperCase(Locale.US);

// avoid
(str) -> str.toUpperCase(Locale.US);
`

Do not declare local variables as 'final'. The local variables that a lambda expression may use are known as "effectively final". An effectively final variable is one whose value does not change after it is first assigned. There is no need to explicitly declare such a variable as final.
`
public UnaryOperator<String> upperCaser(Locale locale) {
return str -> str.toUpperCase(locale);
}`

Prefer expression lambdas over block lambdas.Use a separate method if necessary
`
// prefer
str -> str.toUpperCase(Locale.US);
// use with care
str -> {
return str.toUpperCase(Locale.US);
}
`

Use lambda for abstraction which help to remove code duplicate. these are the situation when there are two functions which do the same thing mostly with some difference. abstract out that difference in a lambda and keep rest of the code common

`private int doFoo() {
lots of code
logic specific to method1
lots of code
}
private int doBar() {
lots of code
logic specific to method2
lots of code
}

// Can be 
private int doFoo() {
return doFooBar( lambdaOfFooSpecificLogic );
}
private int doFooBar(Function<A, B> fn) {
// lots of code
result = fn.apply(arg)
// lots of code
}`

Java SE 8 adds many new functional interfaces
* Function<T, R>
* Predicate<T>
* Supplier<T>
* Consumer<T>

Avoid method overloads
`// avoid
public class Foo<T> {
public Foo<R> apply(Function<T, R> fn);
public Foo<T> apply(UnaryOperator<T> fn);
}`

Prefer
`// prefer
public class Foo<T> {
public Foo<R> applyFunction(Function<T, R> fn);
public Foo<T> applyOperator(UnaryOperator<T> fn);
}`


Prefer to have functional interface last when method takes mixture of FI and non-FI
`// prefer
public Foo parse(Locale locale, Function<Locale,Foo> fn);`

Lambda expressions can use variables defined in an outer scope. We refer to these lambdas as capturing lambdas. They can capture static variables, instance variables, and local variables, but only local variables must be final or effectively final. Compiler can recognize situations where, while the final keyword isn't present, the reference isn't changing at all, meaning it's effectively final

## Optional  

Simple concept - two states 
* present, with a value - Optional.of(foo)
* empty - Optional.empty()

`// library, returns null if not found
public Optional<Foo> findFoo(String key) { … }
// application code
Foo foo = findFoo(key).orElse(Foo.DEFAULT);
// or
Foo foo = findFoo(key).orElseThrow(RuntimeException::new);
`
Variable of type Optional must never be null
Prefer "functional" methods like 'orElse()' than using 'isPresent()' , feature misuse
Use Optional , instead of null on public return types

`List<Trade> trades = loadTrades();
Predicate<Trade> activePredicate = t -> t.isActive();
Function<Trade, Money> valueFn = t -> presentValue(t);
List<Money> valued =
trades.stream()
.filter(activePredicate)
.map(valueFn)
.collect(Collectors.toList());`

## Interface
Now have super-powers by 
* Default methods, * normal method, but on an interface
* Static methods, ○ normal static method, but on an interface

New way of using Interface 
* Instead of factory class, use static method on interface
* Instead of abstract class, use interface with defaults
* Use modifiers in interfaces Much clearer now there are different types of method
`public interface Foo {
public static of(String key) { … }
public abstract getKey();
public default isActive() { … }
}`



