# Example Test
The below is an example of a unit tests that tests whether the method IsPrime, (from the class PrimeServices which is stored on the namespace Prime.Services) returns false when 1 is passed into it.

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

# Test Components

## Test Runner
The NUnit test runner contains the program entry point to run your tests.

## Test Fixture Attribute
The `[TestFixture]` attribute denotes a class that contains unit tests. 

## TestAttribute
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

In the above example, we have fixed the result to false. But by using ExpectedResult property, we can also specify different results for different parameters. Below is the example:



```csharp
[TestCase(29, ExpectedResult = false)]
[TestCase(0, ExpectedResult = false)]
[TestCase(60, ExpectedResult = true)]
[TestCase(80, ExpectedResult = true)]
[TestCase(90, ExpectedResult = true)]
public bool When_AgeGreaterAndEqualTo60_Expects_IsSeniorCitizeAsTrue(int age)
{
    Employee emp = new Employee();
    emp.Age = age;
 
    bool result = emp.IsSeniorCitizen();
 
    return result;
}
```

In this example, we change the return type of method to bool data type and also change the last line of test case method to return statement. In the parameters, we specify the ExpectedResult as bool data type matching return type of test method.

## TestFixtureSetUp and TestFixtureTearDown
All objects required for a test should be created before execution of any test. Other scenarios could be:
1. Create a database connection before execution of the first test
2. Create an instance of a particular object before execution of the first test
3. Delete all connection to the database after execution of all the tests
4. Delete a particular file from the system before execution of any test

We can solve the above scenarios using the TestFixtureSetUp and the TestFixtureTearDown. 

TestFixtureSetUp is a code which gets executed before the execution of any test, and the TestFixtureTearDown is a piece of code which gets executed after execution of all the tests.

In the tests below we have two tests. In each we need an object of the SUT Calculator class before execution and we need to dispose of them after execution of all of the tests. We can accomplish this with setup and teardown.


```csharp
using NUnit.Framework;
 
namespace Calculator.Tests
{
 
   [TestFixture]
   public class CalculatorTest
    {
       ICalculator sut;
       [TestFixtureSetUp]
       public void TestSetup()
       {
           sut = new Calculator();
       }
       [Test]
       public void ShouldAddTwoNumbers()
       {
          
           int expectedResult = sut.Add(7, 8);
           Assert.That(expectedResult, Is.EqualTo(15));
       }
       [Test]
       public void ShouldMulTwoNumbers()
       {
        
           int expectedResult = sut.Mul(7, 8);
           Assert.That(expectedResult, Is.EqualTo(56));
       }
 
       [TestFixtureTearDown]
       public void TestTearDown()
       {
           sut = null;
       }
 
    }
}
```

In the above, note:
1. There is a method attributed with [TestFixtureSetUp]. This method will be executed before the execution of any test. We are creating an object of the SUT Calculator inside this method such that the created instance will be available to all the tests.
2. There is a method attributed with [TestFixtureTearDown]. This function will be executed after the execution of all the tests. We are disposing the object of SUT Calculator inside this function.

# Assertions
NUnit provides a new Constraint Model to improve the test method readability. In constraint model, we use a single method ```That``` and specify constraints to check our expected response.

That method apply a constraint to actual value. If constraint is satisfied the our test case is succeed else failed.

Below are helper classes to provide a constraint to assert method.
* ```Is```
* ```Has```
* ```Contains```
* ```Does```
* ```Throws```

For example:
```chsarp
Assume.That(myString, Is.EqualTo("Hello"));
```

Constraints can be divided into eight categories:
1. Comparison
    * Equal
    * Not Equal
    * Greater Than
    * Less Than
    * Ranges
2. String
    * Equals and Ignore Case
    * Sub string
    * Empty
    * Starts With / Ends With
    * Regex
3. Collection
    * All Items 
        * Not Null
        * All Greater Than
        * All Less Than
        * Instance Of
    * No Items
    * Exactly n Items
    * Unique Items
    * Contains
    * Ordered
        * Ascending
        * Descending
        * By Single Property
        * Multiple Properties
    * Superset/Subset
4. Conditional
    * Null
    * Boolean (True / False)
    * Empty
5. Compound
    * And
    * Not
    * Or
6. Directory/File
    * File or Directory Exits
    * Same Path
    * Empty Directory
7. Type/Reference
    * Instance Of
    * Same Type
    * Assignable to another Type
8. Exceptions
    * Is Exception throws
    * Expected Exception
    * Exception Message Comparison

# How to run tests
## Command Line
execute `dotnet test`

The ```dotnet test``` command runs a build for the main project and then for the .Tests project. After building both projects, it runs the tests. 

```dotnet test``` starts the test runner using the unit test project you've created.









