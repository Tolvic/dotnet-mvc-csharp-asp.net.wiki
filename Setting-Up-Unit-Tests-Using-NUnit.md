# Creating a Test Project

1. Create the ProjectName.Tests directory. The following outline shows the directory structure:

```
/Project-Folder
    ProjectName.sln
    /ProjectName
        Source Files
        ProjectName.csproj
    /ProjectName.Tests
```

2. Move into the .Tests directory
3. Create a new project using the following command:

```
dotnet new nunit
```

The dotnet new command creates a test project that uses NUnit as the test library. The generated template configures the test runner in the ProjectName.Tests.csproj file:

```XML
<ItemGroup>
  <PackageReference Include="nunit" Version="3.10.1" />
  <PackageReference Include="NUnit3TestAdapter" Version="3.10.0" />
  <PackageReference Include="Microsoft.NET.Test.Sdk" Version="15.7.2" />
</ItemGroup>
```

The test project requires other packages to create and run unit tests. dotnet new in the previous step added the Microsoft test SDK, the NUnit test framework, and the NUnit test adapter.

4. Add the main project class library as another dependency to the test project. While in the Test directory use the dotnet add reference command:

```
dotnet add reference ../ProjectName/ProjectName.csproj
```

The following outline shows the final solution layout:

```
/ProjectName
    Projectname.sln
    /ProjectName
        Source Files
        ProjectName.csproj
    /ProjectName.Tests
        Test Source Files
        ProjectName.Tests.csproj
```

5. Add the test project to the overall solution by executing the following command in the root directory of the project:

```
dotnet sln add ./ProjectName.Tests/ProjectName.Tests.csproj

```

6. Rename the UnitTest1.cs file to ProjectName_ClassNameShould.cs

When you open the root solution, you should now see your project and test project in the solution panel of Visual Studio.

# Further Information
## Next Steps
* [Database Set up](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/Database-Set-Up)

## Previous Steps
* [Setting up a ASP.net project](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/ASP.net-MVC-Web-App-Project-Setup)

## Related Pages
* [Writing Unit Tests with NUnit](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/Writing-Unit-Tests-with-NUnit)
* [Mocking with NUnit](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/Mocking-With-NUnit)


## Useful Resources
* [NUnit Documentation](https://github.com/nunit/docs/wiki)

