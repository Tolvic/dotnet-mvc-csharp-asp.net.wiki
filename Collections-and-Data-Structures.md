Similar data can often be handled more efficiently when stored and manipulated as a collection. You can use the System.Array class or the classes in the System.Collections, System.Collections.Generic, System.Collections.Concurrent, System.Collections.Immutable namespaces to add, remove, and modify either individual elements or a range of elements in a collection.

***
**If at all possible, use generics.**
***

There are two main types of collections; generic collections and non-generic collections. 

Generic collections were added in the .NET Framework 2.0 and provide collections that are type-safe at compile time. Because of this several generic collection types are duplicates of non-generic collections. For instance:
* List is a generic implementation of ArrayList.
* Dictionary is a generic implementation of Hashtable

Generic collections:
* Offer better performance. 
* Accept a type parameter when they are constructed 
* Do not require that you cast to and from the Object type when you add or remove items from the collection. 

Starting with the .NET Framework 4, the collections in the System.Collections.Concurrent namespace provide efficient thread-safe operations for accessing collection items from multiple threads. 

The immutable collection classes in the System.Collections.Immutable namespace (NuGet package) are inherently thread-safe because operations are performed on a copy of the original collection and the original collection cannot be modified.

|I want to…|Generic collection options|Non-generic collection options|Thread-safe or immutable collection options|
|--- |--- |--- |--- |
|Store items as key/value pairs for quick look-up by key|Dictionary<TKey,TValue>|Hashtable (A collection of key/value pairs that are organized based on the hash code of the key.)|ConcurrentDictionary<TKey,TValue> ReadOnlyDictionary<TKey,TValue> ImmutableDictionary<TKey,TValue>|
|Access items by index|List<T>|Array ArrayList|ImmutableList<T> ImmutableArray|
|Use items first-in-first-out (FIFO)|Queue<T>|Queue|ConcurrentQueue<T> ImmutableQueue<T>|
|Use data Last-In-First-Out (LIFO)|Stack<T>|Stack|ConcurrentStack<T> ImmutableStack<T>|
|Access items sequentially|LinkedList<T>|No recommendation|No recommendation|
|Receive notifications when items are removed or added to the collection. (implements INotifyPropertyChanged and INotifyCollectionChanged)|ObservableCollection<T>|No recommendation|No recommendation|
|A sorted collection|SortedList<TKey,TValue>|SortedList|ImmutableSortedDictionary<TKey,TValue> ImmutableSortedSet<T>|
|A set for mathematical functions|HashSet<T> SortedSet<T>|No recommendation|ImmutableHashSet<T> ImmutableSortedSet<T>|

# Key Collections and Data Structures
The following are the main collections and data structures that you will probably need.

## Namespace: system

### Array
Arrays are a fixed size collection that you can change the value stored at a given index.

Arrays are the only item in this list that is not a collection. It belongs to system

#### Initialisation
```csharp
int[] scores = new int[4];

// or

int[] scores = new int[] { 97, 92, 81, 60 };
```
Note that the first method of initialising an array will be an array of four 0's.

#### Adding Elements
The nature of arrays is that their length is immutable. You can't add or delete any of the array items. You can however set an element's value.

```csharp
int[] scores = new int[4];
scores[0] = 97;
scores[1] = 92;
scores[2] = 81;
scores[3] = 60;
```

#### Accessing Elements
```csharp
int[] scores = new int[] { 97, 92, 81, 60 };

scores[0]; //returns 97
scores[1]; //returns 92
scores[2]; //returns 81
scores[3]; //returns 60
```

#### Removing Elements
The nature of arrays is that their length is immutable. You can't add or delete any of the array items. You can however set an elements value to 0 or "". 

```csharp
int[] scores = new int[] { 97, 92, 81, 60 };

scores[1] = 0;

```

## Namespace: System.Collections.Generic
### Dictionary
Represents a collection of key/value pairs that are organised based on the key. The order in which the items are returned is undefined. 

**When order is important use SortedDictionary.**

OrderedDictionaries represents a collection of key/value pairs that are **sorted on the key**.

#### Initialisation
```csharp
IDictionary<int, string> dict = new Dictionary<int, string>();

// or

IDictionary<int, string> dict = new Dictionary<int, string>()
  {
      {1,"One"},
      {2, "Two"},
      {3,"Three"}
  };
```

#### Adding Elements
```csharp
IDictionary<int, string> dict = new Dictionary<int, string>();
dict.Add(1,"One");
dict.Add(2,"Two");
dict.Add(3,"Three");
```

#### Accessing Elements
```csharp
Console.WriteLine(dict[1]); //returns One
Console.WriteLine(dict[2]); //returns Two
````

If you are trying to use a generic Dictionary in C# like you would use an associative array in another language:
```csharp
foreach(var item in myDictionary)
{
  foo(item.Key);
  bar(item.Value);
}
```

Or, if you only need to iterate over the collection of keys, use

```csharp
foreach(var item in myDictionary.Keys)
{
  foo(item);
}
```

And lastly, if you're only interested in the values:

```csharp
foreach(var item in myDictionary.Values)
{
  foo(item);
}
```

#### Removing Elements
```csharp
dict.Remove(1); // removes the item which has 1 as a key
```

### List
Represents a list of objects that can be accessed by index. Provides methods to search, sort, and modify lists.

#### Initialisation
```csharp
var salmons = new List<string> { "chinook", "coho", "pink", "sockeye" };  

//or

var salmons = new List<string>();  
salmons.Add("chinook");  
salmons.Add("coho");  
salmons.Add("pink");  
salmons.Add("sockeye");  
```

#### Adding Elements
```csharp
IList<string> strList = new List<string>();
strList.Add("one");
strList.Add("two");
strList.Add("three");
strList.Add("four");
strList.Add("four");
```

#### Accessing Elements
```csharp
IList<int> intList = new List<int>() { 10, 20, 30, 40 };

int elem = intList[1]; // returns 20

\\ or

foreach (var item in intList){
    Console.WriteLine(item);
}
```

#### Removing Elements
```csharp
IList<int> intList = new List<int>(){ 10, 20, 30, 40 };

intList.Remove(10); // removes the 10 from a list

intList.RemoveAt(2); //removes the 3rd element (index starts from 0)
```