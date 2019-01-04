# General Notes on Unit Tests
There are three types of unit tests:

1. Output Verification - the outputs of a method are verified to be correct.
2. State Verification - the state of global objects which are not outputs of the method under test are verified to be correct.
3. Collaborator Verification - objects that the method under test interacts with are verified to ensure they have been used correctly.

Valuable Unit tests have:
* high chance of catching an error
* low chance of producing a false positive
* fast feedback
* low maintenance cost

Output verification provides the most valuable unit tests. State verification tests should only access the change of state through the public API otherwise it will  be relying on implementation details which will drive up the maintenance cost. Collaborator verification tests often involve checking that a particular method is called on an object which has been mocked. This has a higher maintenance cost as the test is confirming an implementation detail. It is better to confirm the change of state rather than the method call changing the state.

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

## Test Exception
When we expect our test to raise an exception, use NUnit’s ```[ExpectedException]``` attribute.

For example. the following EncodePassword method throws an exception if the password is empty:

```csharp
public string EncodePassword(string password) 
{
   if (password==null || password.Length==0) 
   {
      throw new ValidationException("Password is empty");
   }
   // do the encoding
   return encoded_password;
}
```

We expect our test to throw ValidationException with the “Password is empty” error message. The following shows an example of how to test exceptions:

```csharp
[Test]
[ExpectedException(ValidationException,"Password is empty")]
public void Encoding ()
{
    authenticator.EncodePassword(null);
}
```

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


## Comparison Constraints

Equal Constraint Example:

```csharp
Assert.That(result, Is.EqualTo(5));
````

Not Equal Constraint Example:

```csharp
Assert.That(result, Is.Not.EqualTo(7));
```

Greater Than Constraint Example:

```csharp
Assert.That(result, Is.GreaterThan(2));
Assert.That(result, Is.GreaterThanOrEqualTo(5));
```

Less Than Constraint Example:

```csharp
Assert.That(result, Is.LessThan(9));
Assert.That(result, Is.LessThanOrEqualTo(5));
```

Ranges Example:

```csharp
Assert.That(result, Is.InRange(5, 10));
```

## String Constraints

String Equal / Not Equal Constraint Example:

```csharp
Assert.That(result, Is.EqualTo("abcdefg"));
Assert.That(result, Is.Not.EqualTo("mnop"));
```

String Equal Ignore Case Example:

```csharp
Assert.That(result, Is.EqualTo("ABCDEFG").IgnoreCase);
```

Substring Constraint Example:

```csharp
Assert.That(result, Does.Contain("def").IgnoreCase);
Assert.That(result, Does.Not.Contain("igk").IgnoreCase);
```

Empty Example:

```csharp
sert.That(result, Is.Empty);
Assert.That(result, Is.Not.Empty);
````

Starts With / Ends With Examples:

```csharp
Assert.That(result, Does.StartWith("abc"));
Assert.That(result, Does.Not.StartWith("efg"));
 
Assert.That(result, Does.EndWith("efg"));
Assert.That(result, Does.Not.EndWith("mno"));
```

Regex Constraint Example:

```csharp
string result = "abcdefg";
 
Assert.That(result, Does.Match("a*g"));
Assert.That(result, Does.Not.Match("m*n"));
```

## Collection Constraints
All Items Examples

```csharp
int[] array = new int[] { 1, 2, 3, 4, 5 };
```

Not Null Example

```csharp
Assert.That(array, Is.All.Not.Null);
```

All Greater Than Example

```csharp
Assert.That(array, Is.All.GreaterThan(0));
```

All Less Than Example:

```csharp
Assert.That(array, Is.All.LessThan(10));
```

Instance Of Example:

```csharp
Assert.That(array, Is.All.InstanceOf<Int32>());
```

No Items Example:

```csharp
Assert.That(array, Is.Empty);
Assert.That(array, Is.Not.Empty);
```

Exactly n Items Example:

```csharp
Assert.That(array, Has.Exactly(5).Items);
```

Unique Items Example:

```csharp
Assert.That(array, Is.Unique);
```

Contains Item:

```csharp
Assert.That(array, Contains.Item(4));
```

Ordered Examples:

Ascending:

```csharp
Assert.That(array, Is.Ordered.Ascending);
```

Descending:

```csharp:
Assert.That(array, Is.Ordered.Descending);
```

By Single Property:

```csharp
List<Employee> employees = new List<Employee>();
employees.Add(new Employee { Age = 32 });
employees.Add(new Employee { Age = 49 });
employees.Add(new Employee { Age = 57 });
 
Assert.That(employees, Is.Ordered.Ascending.By("Age"));
Assert.That(employees, Is.Ordered.Descending.By("Age"));
```

By Multiple Properties:

```csharp
Assert.That(employees, Is.Ordered.Ascending.By("Age").Then.Descending.By("Name"));
```

SuperSet / SubSet Examples

```csharp
int[] array = new int[] { 1, 2, 3, 4, 5 };
int[] array2 = { 3, 4 };
Assert.That(array2, Is.SubsetOf(array));
```

## Conditional Constraints
Null Constraint Examples:

```csharp
Assert.That(array, Is.Null);
Assert.That(array, Is.Not.Null);
```

Boolean (True / False)

```csharp
bool result = array.Length > 0;
Assert.That(result, Is.True);
 
Assert.That(result, Is.False);
```

Empty Constraint Example:

```csharp
Assert.That(array, Is.Empty);
```

## Compound Constraints
AND constraint example:

```csharp
Assert.That(result, Is.GreaterThan(4).And.LessThan(10));
```

OR example:

```csharp
Assert.That(result, Is.LessThan(1).Or.GreaterThan(4));
```

NOT example:

```csharp
Assert.That(result, Is.Not.EqualTo(7));
```

## Directory / File Constraints:

File or Directory exists:

```csharp
Assert.That(new FileInfo(path), Does.Exist);
Assert.That(new FileInfo(path), Does.Not.Exist);
 
Assert.That(new DirectoryInfo(path), Does.Exist);
Assert.That(new DirectoryInfo(path), Does.Not.Exist);
```

Same Path Example:

```csharp
Assert.That(path, Is.SamePath(@"c:\documents\imp1").IgnoreCase);
```

Empty Directory. Is.Empty returns true when directory has no files.

```csharp
Assert.That(new DirectoryInfo(path), Is.Empty);
```

## Type / Reference Constraints:

Instance of example:

```csharp
IEmployee emp = new Employee();
 
Assert.That(emp, Is.InstanceOf<IEmployee>());
Assert.That(emp, Is.Not.InstanceOf<string>());
```

Exact Same Type Constraint:

```csharp
Assert.That(emp, Is.TypeOf<Employee>());
```

Assignable to another Type. For e.g. interface to implemented class.

```csharp
Assert.That(emp, Is.AssignableTo<Employee>());
```

## Exceptions Constraints

Is Exception Throws By Method:

```csharp
IEmployee emp = new Employee();
emp.Age = 0;
 
Assert.That(emp.IsSeniorCitizen(), Throws.Exception);
```

Expected / Same Type Exception

```csharp
Assert.That(emp.IsSeniorCitizen(), Throws.TypeOf<ArgumentException>());
```

Exception Message Comparison:

```csharp
Exception ex = Assert.Throws<ArgumentException>(() => emp.IsSeniorCitizen());
Assert.That(ex.Message, Is.EqualTo("Age can not 0."));
```

# How to run tests
## Command Line
execute `dotnet test`

The ```dotnet test``` command runs a build for the main project and then for the .Tests project. After building both projects, it runs the tests. 

```dotnet test``` starts the test runner using the unit test project you've created.



# Further Information
## Next Steps
* [Mocking with NUnit](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/Mocking-With-NUnit)
## Previous Steps
* [Setting up Nunit](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/Setting-Up-Unit-Tests-Using-NUnit)

## Useful Resources:
* [Unit-Test Patterns for .NET – Part I](https://www.typemock.com/unit-test-patterns-for-net-part-i/)


