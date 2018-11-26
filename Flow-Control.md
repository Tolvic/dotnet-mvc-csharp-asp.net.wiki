## If/else statements
If/else statements work very similarly to how they work in other languages. In the below example, 'Mel is awesome!' will be written to the console, as the condition in the 'if' section has been met (i.e. mel_is_awesome = true):
``` 
using System;

class MainClass {
 public static void Main () {
   bool mel_is_awesome = true;

   if (mel_is_awesome)
   {
       Console.WriteLine("Mel is awesome!");
   }
   else
   {
       Console.WriteLine("Mel is not awesome...");
   }
 }
}
```
If/else statements can be written without the else section, and you use `else if` to add additional clauses.

## Switches/cases
Providing the same functionality as an if/else statement, switch cases evaluate an expression and provide different outputs depending on the result. In the below example, 'Mel is the best' would be written to the console. 
```
using System;
public class SwitchCase
{
   public static void Main()
   {
      string mel = "the best";
      
      switch (mel)
      {
          case "the best":
              Console.WriteLine("Mel is the best");
              break;
          case "the worst":
              Console.WriteLine("Mel is the worst");
              break;
          default:
              Console.WriteLine("Mel rules!!");
              break;
      }
   }
}
```
`default` is optional, and would run only if none of the other `case` statements have been met. 

It is important to remember to add `break;` at the end of each `case` in order to end the statement.

## Loops

### While loop:

```
using System;

class whileLoopDemo
{
   public static void Main()
   {
       int x = 1;

       while (x <= 4)
       {
           Console.WriteLine("We love Mel");

           x++;
       }
   }
}
```

### For loop

```
using System;

class forLoopDemo
{
   public static void Main()
   {
       for (int x = 1; x <= 4; x++)
           Console.WriteLine("Mel is the best");
   }
}
```

### Do/while loop

A do/while loop sets the function to be run before it sets the condition to be met. As such, it will always run the code once before checking to see if the condition has been met. In the below example, 'All hail Mel!' will be written to the console once, despite x not being below 20 (as set in the `while` condition):

```
using System;

class dowhileloopDemo
{
   public static void Main()
   {
       int x = 21;
       do
       {
           Console.WriteLine("All hail Mel!");
           Console.WriteLine(x);
           x++;
       }
       while (x < 20);
   }
}
```
### Nested loops

```
using System;

class nestedLoops
{
   public static void Main()
   {
      for(int i = 2; i < 3; i++)
            for(int j = 1; j < i; j++)
                Console.WriteLine("THE ALMIGHTY MEL");
   }
}
```

### Foreach loop

```
using System;

class forEach
{
   public static void Main()
   {
     string[] arr1 = new string[] { "fabulous", "great", "brilliant" };

     foreach (string adj in arr1)
     {
       Console.WriteLine($"Mel is {adj}!");
     }

   }
}
```