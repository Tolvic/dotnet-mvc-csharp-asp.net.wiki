## Debugging

**Print debugging**
Add Console.WriteLine(); to sections of the code to ensure that the code is performing as expected.
	
**Breakpoints**
Breakpoints mark a point in your code where execution will stop (execution will stop at the beginning of the line). Breakpoints can be added by clicking in the gutter on the left hand side of your code. Run the code as normal and when the breakpoint is reached you can view the values of the variables at the breakpoint by hovering over them.
	
**Local**
You can also view the current value of all variables in the Locals window at the bottom of the window. You can also change the value of any variable at a breakpoint by double-clicking on the value field.
	
**Watch**
You can specify which variables to watch in the Watch window at the bottom of the page. You can also change the value of any variable at a breakpoint by double-clicking on the value field.
	
**Step Over**
From the debug menu you can select "step over" or use the keyboard shortcut F10 (may be different for Macs) to run just the next line and stop again.
	
**Call Stack**
The call stack window shows the current hierarchy of called functions. E.g. function A calls function B which then calls function C.
	
**Immediate**
The immediate window allows you to execute custom lines of code within the current state (at the breakpoint) of the application. This is the equivalent of using the Console in Chrome Dev Tools.