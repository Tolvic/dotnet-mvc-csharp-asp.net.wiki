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

# Create a context model
# Create class model
# Run DB Migration Commands
