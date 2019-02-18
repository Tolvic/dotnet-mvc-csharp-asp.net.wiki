**Note:** web.config has now been depreciated. ASP.NET Core no longer uses the Global.asax and web.config files that previous versions of ASP.NET utilised. Configuration itself can now be configured, as part of the application startup procedure described in Startup.cs. Core projects will place configuration values in a JSON-formatted file, such as appsettings.json.
***


web.config is a configuration file used to manage the various settings of a website. 

The settings are stored in XML format. 

Some of the most frequently used configurations, stored within a web.config file are:

* Database connections
* Caching settings
* Session States
* Error Handling
* Security

Generally a website contains a single Web.config file stored inside the application root directory. However there can be many configuration files that manage settings at various levels within an application.

# Related Pages
* [Solutions](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/Solutions)
* [.csproj](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/csproj)
* [appsettings.json](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/appsettings.json)
* [appsettings.Development.json](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/appsettings-development.json)
* [Program.cs](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/program-file)
* [startup.cs](https://github.com/Tolvic/dotnet-mvc-csharp-asp.net/wiki/startup-file)

# Reference Material
* [Microsoft IIS Administration- web.config](https://docs.microsoft.com/en-us/iis-administration/security/integrated/web.config)
* [Microsoft ASP Core - Migrate configuration to ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/migration/configuration)