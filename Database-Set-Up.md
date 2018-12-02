# Install NuGet Packages
Install the following NuGet packages:
* EntityFramework
* NPGSQL.EntityFrameworkCore.PostgreSQL
* NPGSQL.EntityFrameworkCore.PostgreSQL.Design

Your csproj should look like the below when the correct packages are installed:

```csharp
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>netcoreapp2.1</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.App" />
    <PackageReference Include="Microsoft.AspNetCore.Razor.Design" Version="2.1.2" PrivateAssets="All" />
    <PackageReference Include="EntityFramework" Version="6.2.0" />
    <PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="2.1.2" />
    <PackageReference Include="Npgsql.EntityFrameworkCore.PostgreSQL.Design" Version="1.1.1" />
  </ItemGroup>

</Project>
```

Add Connection String in appsettings.json
Add connection initialisation to startup.cs
Create a context model
Create class model
Create Database
Run DB Migration Commands
