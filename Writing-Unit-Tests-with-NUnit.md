# Example Test

```csharp
using NUnit.Framework;
using Prime.Services;

namespace Prime.UnitTests.Services
{
    [TestFixture]
    public class PrimeService_IsPrimeShould
    {
        private readonly PrimeService _primeService;

        public PrimeService_IsPrimeShould()
        {
            _primeService = new PrimeService();
        }

        [Test]
        public void ReturnFalseGivenValueOf1()
        {
            var result = _primeService.IsPrime(1);

            Assert.IsFalse(result, "1 should not be prime");
        }
    }
}
```

Your test fails. You haven't created the implementation yet. 

9. Make this test pass by writing the simplest code in the PrimeService class that works:
```csharp
public bool IsPrime(int candidate)
{
    if (candidate == 1)
    {
        return false;
    }
    throw new NotImplementedException("Please create a test first");
}
```

# Test Components

## Test Runner
The NUnit test runner contains the program entry point to run your tests.

## Test Fixture Attribute
The `[TestFixture]` attribute denotes a class that contains unit tests. 

## Test Attribute
The `[Test]` attribute indicates a method is a test method.

## TestCase Attribute
A [TestCase] attribute is used to create a suite of tests that execute the same code but have different input arguments. You can use the [TestCase] attribute to specify values for those inputs.

For example, the below will run the test passing in the numbers -1, 0 and 1.

```csharp
[TestCase(-1)]
[TestCase(0)]
[TestCase(1)]
public void ReturnFalseGivenValuesLessThan2(int value)
{
    var result = _primeService.IsPrime(value);

    Assert.IsFalse(result, $"{value} should not be prime");
}
```


# How to run tests
## Command Line
execute `dotnet test`

The ```dotnet test``` command runs a build for the main project and then for the .Tests project. After building both projects, it runs the tests. 

```dotnet test``` starts the test runner using the unit test project you've created.







