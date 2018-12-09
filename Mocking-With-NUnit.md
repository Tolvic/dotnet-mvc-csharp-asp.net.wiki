# Fakes
A fake is a class that you can use instead of actual line of business code.  A fake implementation might look something like this:

```csharp
public class FakeLoginService:ILoginService
{
    public int ValidateUser(string userName, string password)
    {
        return 5;
    }
}
```

This code contains no real business functionality; it is hard coded to return 5. However, it does provide two important benefits:
1. It allows you to write your first unit test. 
2. It eliminates the need for a real Login Service, isolating dependent code from integration issues.

# Mocks
Mock objects are objects that replace the real objects and return hard-coded values. This helps test the class in isolation.

Mock objects can be used in the following cases:
* The real object has a nondeterministic behavior (it produces unpredictable results, like a date or the current weather temperature)
* The real object is difficult to set up
* The behaviour of the real object is hard to trigger (for example, a network error)
The real object is slow
The real object has (or is) a user interface
The test needs to ask the real object how it was used (for example, a test may need to confirm that a callback function was actually called)
The real object does not yet exist (a common problem when interfacing with other teams or new hardware systems)

The three key steps to using mock objects for testing are:

1. Use an interface to describe the object.
2. Implement the interface for production code.
3. Implement the interface in a mock object for testing.

# Stubs
Stubs provide canned answers to calls made during the test

Mocks are used to validate that the interactions between objects behave as expected.


# Mocks Vs. Stubs
Stubs are typically used to stub out objects that are expensive to create or manipulate, whereas mocks are used to test interactions between classes. This is a major difference. 


***

The most popular mocking framework is Moq: https://github.com/Moq/moq4


This is an example of Moq being used to double Database connections created using Entity framework

https://docs.microsoft.com/en-us/ef/ef6/fundamentals/testing/mockin



