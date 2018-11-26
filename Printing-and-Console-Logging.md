## WriteLine
The WriteLine command writes whatever is passed in brackets following the command to the console. In the following example, 'Hello World' will be printed to the console.
```
using System;

class MainClass {
 public static void Main () {
   Console.WriteLine ("Hello World");
 }
}
```

## ReadLine
The ReadLine command tells a console application to wait for input from the user. When used, the console window will allow you to enter text. Press Enter to close it.

ReadLine is like gets in Ruby.

The ReadLine command is useful when printing to the conosle as without it the application would just end and close the window with the output before anyone could see it.

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace ConsoleApp1
{
    class Program
    {
        static void Main(string[] args)
        {
                Console.WriteLine("Hello, world!");
                Console.ReadLine();
        }
    }
}

```