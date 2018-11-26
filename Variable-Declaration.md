## Variable Declaration
Variables can be implicitly or explicitly typed. 

```
modifier dataType variableName;
///modifier is optional e.g.. 'static'

///variables can be assigned values either separately or on declaration
```
```
modifier dataType variableName = value; 
//same line assignment

///implicitly typed variable
var variable2 = value;
```

The modifier (public, private) restricts or permits direct access to the variable with respect to its scope (class, method, etc.). Variables declared within a class are called fields.

Variables without a modifier are known as local variables, typically used within a method. They are temporary and only exist within the scope of the where its declared method.

dataType is the data type of the variable.