## Public/private
'public' or 'private' sets the method access type. A method has to be explicitly defined as public or private when you create the method. 

## Void
The 'void' keyword is used to create a method that does not return a value.

## Static
Static is used to allow the method to be called without initialising a new instance of the class and is passed as a keyword after private or public when creating a method.

## Examples

```
public void MethodName()
{
	// Creates a method and does not return a value
}

private static void MethodName()
{
	// Creates a private method and does not return a value
}

// 'public' or 'private' sets the method access type
// 'static' is used to allow the method to be called without initialising a new instance of the class

public static void MethodName()
{
	// Creates a public method that can be called without initialising a new instance of the class
}

// Passing parameters
public static void WelcomeUser(string Name)
{
	Console.WriteLine(“Hello” + Name + “!”);
}

// When passing parameters, the data type is implicit
public static void WelcomeNumber(int Number)
{
	Console.WriteLine("Hello number" + Number + "!");
}

// Multiple parameters can be passed using commas
public static void WelcomeUserNumber(string Name, int Number)
{
	Console.WriteLine("Hello" + Name + "! Your number is" + Number);
}
```