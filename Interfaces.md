An interface contains definitions for a group of related functionalities that a class or a struct can implement. By using interfaces, you can, for example, include behavior from multiple sources in a class. That capability is important in C# because the language doesn't support multiple inheritance of classes. In addition, you must use an interface if you want to simulate inheritance for structs, because they can't actually inherit from another struct or class.

To define an interface, you use the keyword 'interface' and interface names begin with a capital I, as in the following example:
```
interface IEquatable<T>
{
    bool Equals(T obj);
}
```