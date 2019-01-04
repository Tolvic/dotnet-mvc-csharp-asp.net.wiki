SOLID is a set of 5 principles that are widely considered to be the foundation of a well designed application, or well written code.

# S - Single Responsibility Principle (SRP)
A class should have one responsibility. A Method should do one thing.

If a class or method has multiple responsibilities it becomes difficult to navigate and understand. The wider the scope of responsibilities a class or method attempts to cover, the more complex, coupled and difficult to maintain and test it will become. 

Breaking different logical areas of responsibility out into separate classes/methods improves:
* readability
* maintainability
* simplicity
* testability

# O – Open Closed Principle (OCP)
Entities should be Open for extension, but Closed for modification.

Once complete, classes should only be modified to correct bugs. New features should be added by creating new classes, and inheritance or composition can be used to re-use the existing features.

This helps to prevent "breaking changes" and reduces the need to regression test; changes should not impact existing uses of the code.

# L – Liskov Substitution Principle (LSP) 
Entities should be replaceable with instances of their subtypes without altering the behavior of the application.

If a class is extended/inherited, base methods should still do what they used to do. If you override the way a method functions you introduce unpredictability into the system. If RedCar inherits Car they should both Accelerate the same way!

# I – Interface Segregation Principle (ISP)
Many client-specific interfaces are better than one general-purpose interface.

Interfaces should be tailored to a specific purpose and be as small and simple as possible. It is possible for a class to implement multiple interfaces, so there is no need to create large, complex multi-purpose interfaces - all this does is hamper reuse and increase the likelihood that a change will have a "ripple effect". 

"Favour composition over inheritance" - if some part of the interface might be used in isolation from the rest, it should be a separate interface to allow this.
 

# D – Dependency Inversion (DI)
Depend on abstractions, not on concretions.

There are a number of ways of doing this, but the simplest is to inject dependencies upon class creation or method calls instead of directly invoking them in the method. 

For example, if your method ```Bar()``` creates a concrete instance of ```FooHandler``` and calls ```DoFoo()``` you have a dependency upon that class and the implementation of that method. This is bad because:
* if ```FooHandler``` changes, there's a good chance you'll also have to update Bar.
* If ```DoFoo()``` is referenced in 10 places and you want to do it differently in 5 of them. you either need to break OCP or replace those 5 calls to the method with a call to a new method - time consuming and risky!
* if you want to test ```Bar()```, your unit test will end up calling ```FooHandler``` and won't be testing in isolation, which can make testing very difficult.

Instead, if you create an interface called ```IFooHandler``` and inject the dependency (you could do this by creating a local ```IFooHandler``` field and two constructors, a parameter-less one which creates an instance and a parameterised one which accepts an implementation from the external caller. This allows you to pass in a mock implementation of ```IFooHandler``` in a test scenario)
This makes your code easy to change; lower total cost of ownership and higher maintainability.

# Further Information
## Related Articles
* [Boy Scout Rule](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/Boy-Scout-Rule)

## Further Reading
* [SOLID Principles With Real World Examples](http://blog.gauffin.org/2012/05/solid-principles-with-real-world-examples/#.UfDe4W3m_gk) - simple intro to the concepts
* [SOLID Stepping Stones](https://www.codemag.com/article/1001061) - SOLID Software Development, One Step at a Time
* Pablo's SOLID Software Development](https://lostechies.com/wp-content/uploads/2011/03/pablos_solid_ebook.pdf) - free eBook