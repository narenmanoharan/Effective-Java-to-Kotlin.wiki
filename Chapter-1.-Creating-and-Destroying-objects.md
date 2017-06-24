## Index

Item 1: [Static Factory Methods](#static-factory-methods)

Item 2: [Builder Pattern](#builder-pattern)

Item 3: [Singleton Pattern](#singleton-pattern)

Item 4: [Private Constructors](#private-constructors)

Item 5: [Avoid creating unnecessary objects](#avoid-creating-unnecessary-objects)

Item 6: [Eliminate Obsolete Object References](#eliminate-obsolete-object-references)

Item 7: [Avoid finalizers](#avoid-finalizers)

## Item 1: Static Factory Methods

A simple static method that returns an instance of the class. Implemented in Kotlin using [Object declarations.](https://kotlinlang.org/docs/reference/object-declarations.html)

#### Pros

- Named "constructors".
- Do not have to create new instances every time - Can return null, if appropriate.
- Return an object of any subtype of their return type - Can return an instance of a derived class, if appropriate.
- Reduces the verbosity of creating parameterized type instances.

#### Cons

- Classes without public or protected constructors cannot be subclassed.

#### Common names

- valueOf
- of
- getInstance
- newInstance
- getType
- newType

**[Code available here](https://github.com/narenkmanoharan/Effective-Kotlin/blob/master/src/main/kotlin/Car.kt)**


## Item 2: Builder Pattern

This pattern is used when designing classes whose constructors may have more than a handful of parameters. They also simulate the behavior of named optional parameters which are available in Kotlin. 

In most cases, you don't need to use builders in Kotlin since we have default and named arguments. But it is nice to have.

**[Code available here](https://github.com/narenkmanoharan/Effective-Kotlin/blob/master/src/main/kotlin/Vacation.kt)**


## Item 3: Singleton Pattern

Used in order to ensure a class only has one instance, and provide a global point of access to it. But this is mostly considered an Anti-pattern in the OOD community because of its behavior in relation to the design principles.

- The private constructor is used to ensuring this class can’t be initialized anywhere except inside of this class.

#### Pros

- Lazy initialization
- Thread safe (Use of static block to instantiate object)
- Static Initialization

#### Cons

- Hides dependencies in the code rather than exposing it through interfaces. 
- Has its own lifetime and so making it [difficult to test](http://misko.hevery.com/2008/08/17/singletons-are-pathological-liars/). 
- They violate the single responsibility principle: by virtue of the fact that they control their own creation and lifecycle.
- Produces tightly coupled code.

**[Code available here](https://github.com/narenkmanoharan/Effective-Kotlin/blob/master/src/main/kotlin/Database.kt)**


## Item 4: Non-instantiability using Private Constructors

In order to ensure non-instantiability of a class, a private constructor might come in handy. Using this we can make sure that we only instantiate the class when absolutely required using a factory or builder pattern.

#### Cases

- To prevent instantiation outside of the object in
    - Singleton
    - Factory Method
    - Static-methods-only (utility) class
    - Constants-only class

**[Code available here](https://github.com/narenkmanoharan/Effective-Kotlin/blob/master/src/main/kotlin/Burger.kt)**


## Item 5: Avoid creating unnecessary objects

Be careful when creating objects to make sure to reuse objects when possible. This can be done by the use of the init method available in Kotlin to initialize an object whenever the class is initialized, rather than having it be created every time a method is called on an instance. This helps with better performance and memory consumption.

**[Code available here](https://github.com/narenkmanoharan/Effective-Kotlin/blob/master/src/main/kotlin/Pizza.kt)**


## Item 6: Eliminate Obsolete Object References

Memory leakage is a serious issue that we need take care of in both Java and Kotlin which can easily lead to an OutOfMemoryError if not carefully dealt with. Also, it might adversely affect the performance of the program by increased garbage collector activity or increased memory footprint. 

This can be nulling out references that you don't need anymore. But this should be an exception rather than a norm.

#### Sources of Memory leaks

- Whenever a class manages its own memory, the programmer should be alert for memory leaks
- Memory leaks in Cache
- Another source is listeners and other callbacks (Specifically callbacks in Android whether be it Asynctasks or OnClickListeners)


## Item 7: Avoid finalizers

Finalize() in Kotlin which is usually called with Java is not guaranteed to be called when declared and so anything time sensitive should never be done in them. They are unpredictable and exhibit erratic behavior. Finalize is not synonymous to destructors in C++. Also System.gc and System.runFinalization.

Also, there is a severe performance penalty for using finalizers.  
