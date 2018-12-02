# Install NuGet Packages
Install the following NuGet packages:
* EntityFramework
* Npgsql.EntityFrameworkCore.PostgreSQL
* Npgsql.EntityFrameworkCore.PostgreSQL.Design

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
# Create a database

To install PostgreSQL:
```
brew install postgresql
```
```
ln -sfv /usr/local/opt/postgresql/*.plist ~/Library/LaunchAgents
launchctl load ~/Library/LaunchAgents/homebrew.mxcl.postgresql.plist
```
Once you have PostgreSQL installed, follow these instructions to set up databases for this project:

1. Connect to psql
```
psql
```
2. Create the database
```
CREATE DATABASE databaseName;
```

# Add Connection String to appsettings
Ensure that appsettings.json contains a connection string as shown below replacing the values in the key value pairs.

```csharp
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Port=5432;Username=username;Password=password;Database=database;"
  }
}
```

# Create a Context Model
The context model coordinates Entity Framework functionality for a given data model

Create a model called ProjectContext.cs replacing project with your project name or something more relevant.

Add the following code to that class:

```csharp
using Microsoft.EntityFrameworkCore;
namespace Project.Models
{
    public class ProjectContext : DbContext
    {
        public ProjectContext(DbContextOptions<ProjectContext> options) : base(options)
        {
        }
        public DbSet<Post> posts { get; set; }
        public DbSet<User> users { get; set; }
    }
}
```

Add each of your tables to the ProjectContext function as shown above with posts and users.


# Add Connection Initialisation to Startup
Add the connection to the ConfigurationServices in startup.cs ensuring to change the <ProjectContext> generic to a a context relevant to your project.

```csharp
public void ConfigureServices(IServiceCollection services)
        {
                // Add framework services.
                services.AddDbContext<ProjectContext>(options => options.UseNpgsql(Configuration.GetConnectionString("DefaultConnection")));
                services.AddMvc().SetCompatibilityVersion(CompatibilityVersion.Version_2_1);

            services.AddDistributedMemoryCache();

            services.AddSession();
        }
```

You will also need to add the Entity Framework and your database context class namespaces to the top of the file:

```csharp 
using Microsoft.EntityFrameworkCore;
using ProjectName.Models;
``` 
# Create Data Models
For each of your tables, you will need a corresponding class in your models directory. 

An Entity Framework model stores the details about how application classes and properties map to database tables and columns. 

Ensure each table has a corresponding model as below:

```csharp
using System;
namespace Project.Models
{
    public class Post
    {
        public long id { get; set; }
        public string content { get; set; }
    }
}
```
Each column in the table should be listed as class properties as id and content are above.

note: The ID property will become the primary key column of the database table that corresponds to this class. By default, Entity Framework interprets a property that's named ID or classname ID as the primary key.


# Run DB Migration Commands
The Entity Framework Migrations feature allows you to automatically set up databases as set out in the data models but also allows easy set up of databases when working locally. 

After you've defined your initial model, it's time to create the database. To add an initial migration, run the following command.

```bash
dotnet ef migrations add InitialCreate
```

Three files are added to your project under the Migrations directory:

* 00000000000000_InitialCreate.cs--The main migrations file. Contains the operations necessary to apply the migration (in Up()) and to revert it (in Down()).
* 00000000000000_InitialCreate.Designer.cs--The migrations metadata file. Contains information used by EF.
* MyContextModelSnapshot.cs--A snapshot of your current model. Used to determine what changed when adding the next migration.

Next, apply the migration to the database to create the schema.

```bash
dotnet ef database update
```

The necessary tables and their schemas as set out within the data models should now be set up.

## Updating Migrations
After making changes to your EF Core model, the database schema might be out of sync. To bring it up to date, add another migration. The migration name can be used like a commit message in a version control system. For example, you might choose a name like AddProductReviews if the change is a new entity class for reviews.

```bash
dotnet ef migrations add AddProductReviews
```

Once the migration is scaffolded (code generated for it), review the code for accuracy and add, remove or modify any operations required to apply it correctly. A more detailed explanation of how to do this can be found [here](https://docs.microsoft.com/en-us/ef/core/managing-schemas/migrations/#customize-migration-code).

Apply the migration to the database using the same update command as before.

```bash
dotnet ef database update
```

# Further Information
## Next Steps
* Set up Testing Environment for unit tests that have database interacation

## Previous Steps
* [Setting Up Unit Tests Using NUnit](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/Setting-Up-Unit-Tests-Using-NUnit)

## Useful Resources
* [Get started with Entity Framework](https://docs.microsoft.com/en-us/aspnet/mvc/overview/getting-started/getting-started-with-ef-using-mvc/creating-an-entity-framework-data-model-for-an-asp-net-mvc-application)
* [Entity Framework Database Migrations](https://docs.microsoft.com/en-us/ef/core/managing-schemas/migrations/)
* [Joins with Entity Framework](https://docs.microsoft.com/en-us/ef/core/modeling/relationships)
