The Main method is the entry point of a C# console or windows application - when the application is started, the Main method is the first method that is invoked. As such, the Main method is present in every executable application.

There can only be one Main method in an entire program - if more than one class has a Main method, you must compile your program with the /main complier option to specify which Main method to use as the entry point.

Main has to be declared inside a class or struct.
Main must be static, but the class/struct it is in does not have to be static. This is because a static method can be run without instantiating a new class instance, and Main needs to be executable immediately.
Main can either have a void or int return type
Main can be declared with or without a string[] parameter that contains command-line arguments.

It can return void:
```
static void Main()  
{  
//...  
}  
```
OR
```
static void Main(string[] args)  
{  
//...  
}
```
It can also return an integer
```
static int Main()  
{  
//...  
return 0;  
}  
```
OR
```
static int Main(string[] args)  
{  
//...  
return 0;  
}  
```