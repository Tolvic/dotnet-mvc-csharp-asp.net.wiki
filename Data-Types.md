## Data Types
A variable must be declared with the data type because C# is a strongly-typed language.

The data type tells the C# compiler what kind of value a variable can hold. C# includes many in-built data types for different kinds of data, e.g. String, number, float, decimal, etc.

# Types and Variables
Data types in C# are separated into
* Value types
* Reference types
Variables of value types directly contain their data whereas variables of reference types store references to their data, the latter being known as objects
## Value Types
As a value type variable directly contain their data rather than reference their data, if you assigned a variable to another one any change in either variable will affect only the changed variable.
```csharp
int foo = 3;
int bar = foo;
bar  = 10;
Console.WriteLine(foo); // 3
Console.WriteLine(bar); // 10
```
In other words, value types contains their own values and cannot inherit or pass inheritance.
Also it’s worth to mention that Value types are allocated on the stack.
## Reference Types
Reference Type variables store references to the actual data rather than the data itself. Reference types are allocated on the heap.
If you assign a reference type variable to another variable, since they are referencing the same memory location, any changes in any of the variables will affect the same memory location, and hence, both reference type variables will get affected by this change.

# Data Types:

## Dictionaries 

Dictionaries are collection of key value pairs and appear to be similar to a Hash in Ruby.

### Initialising empty dictionary:

```csharp
IDictionary<int, string> dict = new Dictionary<int, string>();

//or

Dictionary<int, string> dict = new Dictionary<int, string>();
```
It is recommended to program to the interface rather than to the class. So, use `IDictionary<TKey, TValue>` type variable to initialise a dictionary object.

### Initialise a pre-populated dictionary

```csharp
IDictionary<int, string> dict = new Dictionary<int, string>()
  {
      {1,"One"},
      {2, "Two"},
      {3,"Three"}
  };
```

### Add element to dictionary
Use the add method to add to a dictionary once it is declared:

```
IDictionary<int, string> dict = new Dictionary<int, string>();
dict.Add(1,"One");
dict.Add(2,"Two");
dict.Add(3,"Three");
```

The following is also valid:

```
dict.Add(new KeyValuePair<int, string>(1, "One"));
dict.Add(new KeyValuePair<int, string>(2, "Two"));
```

### Accessing dictionary elements
Dictionary elements can be accessed by many ways e.g. foreach, for loop or indexer.

Dictionary can be used like an array to access its individual elements. Specify key (not index) to get a value from a dictionary using indexer like an array:

```
Console.WriteLine(dict[1]); //returns One
Console.WriteLine(dict[2]); // returns Two
```

If you are not sure about the key then use the TryGetValue() method. The TryGetValue() method will return false if it could not found keys instead of throwing an exception.

```
if(dict.TryGetValue(4, out result))
{
    Console.WriteLine(result);
}
else
{
    Console.WriteLine("Could not find the specified key.");
}

### Removing dictionary elements
You can remove elements from a dictionary using the `Remove` method, referencing the key, as in the below example:
```
dict.Remove(1); // removes the item which has 1 as a key

```csharp
class Program
    {
        static void Main(string[] args)
        {
            Student stu1 = new Student(5,"Jason");
            Student stu2 = stu1;
            stu2.idNum = 10;
            stu2.myName = "Smith";
            Console.WriteLine(stu1.idNum); // 10
            Console.WriteLine(stu1.myName); // Smith
        }
    }
    public class Student
    {
        public int idNum { get; set; }
        public string myName { get; set; }
        public Student(int id, string name)
        {
            idNum = id;
            myName = name;
        }
    }
```
## Subtypes
There are 4 categories of value types:
* Simple Types
  * Signed integral: integer, etc.
  * Unsigned integral: byte, etc.
  * Unicode characters: char
  * floating point: float, double
  * High-precision decimal: decimal
  * Boolean: bool
* Enum Types
* Struct types
* Nullable value types
There are 4 categories of reference types:
* Class Types
  * Ultimate base class of all other types: object
  * Unicode strings: string
  * User-defined types of the form class C {...}
* Interface Types
* Array types
* Delegate types
### Enum (enumeration)
An enumeration is a set of named integer constants
```csharp
using System;
public class Program
{
    public static void Main()
    {
        Console.WriteLine(WeekDays.Friday);
        Console.WriteLine((int)WeekDays.Friday);
    }
}
enum WeekDays
{
    Monday,
    Tuesday,
    Wednesday,
    Thursday,
    Friday,
    Saturday,
    Sunday,
}
```
Output:
```csharp
Friday
4
```
Other examples of building enumerators
```csharp
enum WeekDays
{
    Monday = 10,
    Tuesday,
    Wednesday,
    Thursday,
    Friday,
    Saturday,
    Sunday
}
```
The first day as been set to 10 and each subsequent day will increment from that point.
```csharp
enum WeekDays
{
    Monday = 0,
    Tuesday =1,
    Wednesday = 2,
    Thursday = 3,
    Friday = 4,
    Saturday =5,
    Sunday = 6
}
```
Each value can be explicitly set.
### Structs
Ask Aimee
### Nullable types
Extensions of all other value types with a null value
A value type variable cannot be null, but we can assign a null value in the reference type variable.
![Cannot set a value type to null](https://dzone.com/storage/temp/9446234-1.jpg)
This is a common type of error we usually face while coding.
A non-nullable value type can be converted to to nullable value type using the ```?``` symbol:
```csharp
double? pi = 3.14;
char? letter = 'a';
int m2 = 10;
int? m = m2;
bool? flag = null;
// Array of nullable type:
int?[] arr = new int?[10];
```
A useful method to use with nullable value types is HasValue
```csharp
int? x = 10;
if (x.HasValue)
  {
    Console.WriteLine($"x is {x.Value}");
  }
  else
  {
    Console.WriteLine("x does not have a value");
  }
```
### Arrays
An array has the following properties:
* An array can be Single-Dimensional, Multidimensional or Jagged.
* The number of dimensions and the length of each dimension are established when the array instance is created. These values can't be changed during the lifetime of the instance.
* The default values of numeric array elements are set to zero, and reference elements are set to null.
* A jagged array is an array of arrays, and therefore its elements are reference types and are initialized to null.
* Arrays are zero indexed: an array with n elements is indexed from 0 to n-1.
* Array elements can be of any type, including an array type.
* Array types are reference types derived from the abstract base type Array. Since this type implements IEnumerable and IEnumerable<T>, you can use foreach iteration on all arrays in C#.
#### declaring an empty array
```csharp
int[] a = new int[10];
```
The keys things are to use the new keyword and define the length of the array
#### Defining an array
```csharp
int[] scores = new int[] { 97, 92, 81, 60 };
```
Note that the length of the array is inferred from the number of expressions between { and }. You're NOT able to set the length of array and only partially populate it, e.g.
```csharp
int[] scores = new int[10] { 97, 92, 81, 60 };
```
The above example will throw an error, as you've set the length to 10 but only added four elements.
#### declaring multi dimensional arrays
```csharp
int[] a1 = new int[10];
int[,] a2 = new int[10, 5];
int[,,] a3 = new int[10, 5, 2];
```
Note the commas in the variable name declaration for each dimension.
Multidimensional arrays declaration with variable array length on the second dimension.
```csharp
int[][] a = new int[3][];
a[0] = new int[10];
a[1] = new int[5];
a[2] = new int[20];
```
### Delegates
A delegate type represents references to methods with a particular parameter list and return type. Delegates make it possible to treat methods as entities that can be assigned to variables and passed as parameters.
Delegates are used to pass methods as arguments to other methods. Event handlers are nothing more than methods that are invoked through delegates. You create a custom method, and a class such as a windows control can call your method when a certain event occurs. The following example shows a delegate declaration:
```csharp
public delegate int PerformCalculation(int x, int y);
```
* Delegates allow methods to be passed as parameters.
* Delegates can be used to define callback methods.
* Delegates can be chained together; for example, multiple methods can be called on a single event.
## Collections
There are two ways to group objects: by creating arrays of objects, and by creating collections of objects.
Arrays are most useful for creating and working with a fixed number of strongly-typed objects.
Collections provide a more flexible way to work with groups of objects. Unlike arrays, the group of objects you work with can grow and shrink dynamically as the needs of the application change.
Collection types:
* System.Collections.Generic
  * Dictionary
  * List
  * Queue
  * SortedList
  * Stack
* System.Collections.Concurrent
* System.Collections
  * ArrayList
  * HashTable
  * Queue
  * Stack
### System.Collections.Generic
A generic collection is useful when every item in the collection has the same data type. A generic collection enforces strong typing by allowing only the desired data type to be added.
#### Dictionaries
Represents a collection of key/value pairs that are organized based on the key.
#### Lists
Represents a list of objects that can be accessed by index. Provides methods to search, sort, and modify lists.
```csharp
// Create a list of strings.  
var salmons = new List<string> { "chinook", "coho", "pink", "sockeye" };  
//or
var salmons = new List<string>();  
salmons.Add("chinook");  
salmons.Add("coho");  
salmons.Add("pink");  
salmons.Add("sockeye");  
```
Very similar to an Array but you so not need to define a length.
If you wish to create a list that has mixed data types, you need to use ```List<object> ```
#### Queue
Represents a first in, first out (FIFO) collection of objects.
Like an array but you cannot access elements using an index. Instead it is first in first out
```csharp
//Declare a queue
Queue qt = new Queue();
//Adding to a queue
Queue.enqueue(element)
//Removing Elements
Queue.dequeue()
```
The dequeue method is used to remove an element from the queue. The dequeue operation will return the last element of the queue.
#### SortedList
Represents a collection of key/value pairs that are sorted by key.
Like a dictionary but elements are automatically sorted by key as they are added. sorted ascending: 1, 2, 3 or a, b, c.
#### Stack
Represents a last in, first out (LIFO) collection of objects. Appears to work like a queue in reverse.
### Systems.Collections.Concurrent
Introduced in .net 4. Allow multiple threads to access collections concurrently
### System.Collections
The classes in the System.Collections namespace do not store elements as specifically typed objects, but as objects of type Object.
Whenever possible, you should use the generic collections