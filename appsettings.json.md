appsettings.json is used to write our connection strings or application specific settings.

In a complex application, there are several constants that need to be used throughout an application. Such constants are stored in a single location, the appsettings.json file. 

The default the appsettings.json file appears as below:

```csharp
{
    "Logging": {
        "LogLevel": {
            "Default": "Warning"
        }
    }
}
```

# Getting Values From Appsettings.json
lets say the following is added to appsettings.json:

```csharp
"AppSettings": {
        "Version": "One"
    }
```

program.cs:
```csharp
public class Program
{
    public static void Main(string[] args)
    {
        BuildWebHost(args).Run();
    }

    public static IWebHost BuildWebHost(string[] args) =>
        WebHost.CreateDefaultBuilder(args)
            .UseStartup<Startup>()
            .Build();            
}
```

startup.cs
```csharp
public class Startup
{
    public IHostingEnvironment HostingEnvironment { get; private set; }
    public IConfiguration Configuration { get; private set; }

    public Startup(IConfiguration configuration, IHostingEnvironment env)
    {
        this.HostingEnvironment = env;
        this.Configuration = configuration;
    }
}
```

Model:
```csharp
public class AppSettings
{
    public string Version{ get; set; }
}
```

Controller:
```csharp
public class HomeController : Controller
{
    private readonly AppSettings _mySettings;

    public HomeController(IOptions<AppSettings> settings)
    {
        //This is always null
        _mySettings = settings.Value;
    }
}
```

## Multiple appsettings files
There are a few common use cases where we need to maintain multiple appsettings.json files in a single solution. For example,
* To maintain different application-specific settings based on the application environment i.e. development, staging, production. 
* To implement inheritance when there is common settings between multiple application settings files


# Multiple Environments
appsettings.json file's are linked to `ASPNETCORE_ENVIRONMENT` variables.

`ASPNETCORE_ENVIRONMENT` can be set to any value, but three values are supported by the framework: 
1. Development
2. Staging
3. Production

If `ASPNETCORE_ENVIRONMENT` isn't set, it will default to Production.

For these three values these `appsettings.ASPNETCORE_ENVIRONMENT.json` files are supported out of the box:
1. appsettings.Staging.json
2. appsettings.Development.json
3. appsettings.Production.json

The above three application setting json files can be used to configure multiple environments.

**Example - `appsettings.Staging.json`**

```csharp
{
    "Logging": {
        "IncludeScopes": false,
        "LogLevel": {
            "System": "Information",
            "Microsoft": "Information"
        }
    },
    "MyConfig": "My Config Value for staging."
}
```

Use `Configuration["config_var"]` to retrieve any configuration value.

```csharp
public class Startup
{
    public Startup(IHostingEnvironment env, IConfiguration config)
    {
        Environment = env;
        Configuration = config;
        var myconfig = Configuration["MyConfig"];
    }

    public IConfiguration Configuration { get; }
    public IHostingEnvironment Environment { get; }
}
```

# Related Pages
* [Solution (.sln) File](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/solution-file)
* [.csproj](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/csproj)
* [appsettings.Development.json](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/appsettings-development.json)
* [Program.cs](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/program-file)
* [startup.cs](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/startup-file)
* [web.config](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/web-config)