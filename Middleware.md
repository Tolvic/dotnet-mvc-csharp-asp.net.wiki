Middleware are C# classes that are responsible for handling request and response between the web server and the application responsible for returning HTML. In ASP.NET Core, middleware is the software responsible for serving up CSS, HTML and images.

MvcMiddleware is used in ASP.NET Core to generate HTML and API responses. It typically receives a request, generates a response, and then sends it to the user.

The process of a piece of middleware calling another piece of middleware that calls another piece of middleware is called a pipeline.

The most common use of middleware is for things that need to occur with every request, i.e. logging requests, setting the language.
