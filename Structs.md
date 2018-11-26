In C# there are classes and structs that are almost identical apart from a class is a reference type and a struct is a value type.

## Value and Reference Types ##
The difference between value and reference types is how they are handled by the runtime. When a value type instance (i.e. struct) is created a single space in memory is allocated to store the value. When the runtime deals with a value type, it is dealing directly with the data, making it more efficient.

When a reference type instance (i.e. class) is created, an object is created in memory and then handled through a separate reference. So instead of the runtime accessing the value, it accesses a reference to the object itself. The reference tells the runtime where to find the object instead of what the object is.