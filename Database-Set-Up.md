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
2. Create the acebook database
```
CREATE DATABASE acebook;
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


# Useful Resources
* [Get started with Entity Framework](https://docs.microsoft.com/en-us/aspnet/mvc/overview/getting-started/getting-started-with-ef-using-mvc/creating-an-entity-framework-data-model-for-an-asp-net-mvc-application)
