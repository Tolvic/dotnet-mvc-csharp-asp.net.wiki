# Unit testing C# with NUnit and .NET Core
This is a guide for setting up basic console application projects with unit tests. 

For MVC Web Applications, you can skip the 'Create the source project' section of this guide. Instead, create a new project directly in Visual Studio, using the .Net Core, App, ASP.NET Core Web App (MVC) template. 

## Prerequisites
* [.NET Core SDK 2.1 (v. 2.1.400)](https://www.microsoft.com/net/download/thank-you/dotnet-sdk-2.1.500-macos-x64-installer) or later versions.
* A text editor or code editor of your choice.

## Creating the source project
1. Open a shell window. 
2. Create a directory called unit-testing-using-nunit to hold the solution. 
3. Move into the new directory
4. Run the following command to create a new solution file for the class library and the test project:
```
dotnet new sln
```
5. Create a PrimeService directory. The following outline shows the directory and file structure so far:
```
/unit-testing-using-nunit
    unit-testing-using-nunit.sln
    /PrimeService
```
6. Move into the PrimeService directory 
7. Run the following command to create the source project:
```
dotnet new classlib
```
8. Rename Class1.cs to PrimeService.cs. 
9. To use test-driven development (TDD), you create a failing implementation of the PrimeService class:

```csharp
using System;

namespace Prime.Services
{
    public class PrimeService
    {
        public bool IsPrime(int candidate)
        {
            throw new NotImplementedException("Please create a test first");
        }
    }
}
```
10. Move back into the unit-testing-using-nunit directory. 
11. Run the following command to add the class library project to the solution:
```
dotnet sln add PrimeService/PrimeService.csproj
```

## Creating the test project
1. Create the PrimeService.Tests directory. The following outline shows the directory structure:
```
/unit-testing-using-nunit
    unit-testing-using-nunit.sln
    /PrimeService
        Source Files
        PrimeService.csproj
    /PrimeService.Tests
```
2. Move into the PrimeService.Tests directory
3. Create a new project using the following command:
```
dotnet new nunit
```
The dotnet new command creates a test project that uses NUnit as the test library. The generated template configures the test runner in the PrimeService.Tests.csproj file:
```XML
<ItemGroup>
  <PackageReference Include="nunit" Version="3.10.1" />
  <PackageReference Include="NUnit3TestAdapter" Version="3.10.0" />
  <PackageReference Include="Microsoft.NET.Test.Sdk" Version="15.7.2" />
</ItemGroup>
```
The test project requires other packages to create and run unit tests. dotnet new in the previous step added the Microsoft test SDK, the NUnit test framework, and the NUnit test adapter.

4. Add the PrimeService class library as another dependency to the project. Use the dotnet add reference command:
```
dotnet add reference ../PrimeService/PrimeService.csproj
```
The following outline shows the final solution layout:
```
/unit-testing-using-nunit
    unit-testing-using-nunit.sln
    /PrimeService
        Source Files
        PrimeService.csproj
    /PrimeService.Tests
        Test Source Files
        PrimeService.Tests.csproj
```
5. Execute the following command in the unit-testing-using-dotnet-test directory:
```
dotnet sln add ./PrimeService.Tests/PrimeService.Tests.csproj
```
6. Rename the UnitTest1.cs file to PrimeService_IsPrimeShould.cs
7. Replace this file's entire contents with the following code:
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
The `[TestFixture]` attribute denotes a class that contains unit tests. The `[Test]` attribute indicates a method is a test method.

8. Save this file and execute `dotnet test` to build the tests and the class library and then run the tests. 

The NUnit test runner contains the program entry point to run your tests. dotnet test starts the test runner using the unit test project you've created.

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
10. In the unit-testing-using-nunit directory, run dotnet test again. The dotnet test command runs a build for the PrimeService project and then for the PrimeService.Tests project. After building both projects, it runs this single test. It passes.

## Adding more features
Now that you've made one test pass, it's time to write more. There are a few other simple cases for prime numbers: 0, -1. You could add new tests with the [Test] attribute, but that quickly becomes tedious. There are other NUnit attributes that enable you to write a suite of similar tests. A [TestCase] attribute is used to create a suite of tests that execute the same code but have different input arguments. You can use the [TestCase] attribute to specify values for those inputs.

Instead of creating new tests, apply this attribute to create a single data driven test. The data driven test is a method that tests several values less than two, which is the lowest prime number:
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
Run dotnet test, and two of these tests fail. To make all of the tests pass, change the if clause at the beginning of the Main method in the PrimeService.cs file:
```csharp
if (candidate < 2)
```
Continue to iterate by adding more tests, more theories, and more code in the main library. You have the finished version of the tests and the complete implementation of the library.

You've built a small library and a set of unit tests for that library. You've structured the solution so that adding new packages and tests is part of the normal workflow. You've concentrated most of your time and effort on solving the goals of the application.