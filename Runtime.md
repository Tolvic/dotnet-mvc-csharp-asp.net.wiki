Runtime describes software/instructions that are executed _while_ a program is running (especially the instructions that you have not explicitly written yourself, but are necessary for code to be executed).

So these are the four generic stages of code from start to finish:
1. Source code (written by the developer).
2. Intermediate code (kind of a half-way stage between the source code and the machine code)
3. Machine code (the code that a computer can actually understand, usually consisting of binary or hexadecimal instructions)
4. Microcode (the underlying implementation of the machine code instructions, dependant on processors)

Compile time usually refers to the stage between 1. and 2. above (source code and intermediate code)
Runtime typically refers to the translation of intermediate code to machine code.

These terms are usually used to refer to different types of errors, which happen at different points in the codes' execution. A compile time error is usually a problem such as incorrect syntax or a missing file reference that prevents the program from successfully compiling. A compile time error usually indicates what line of the source code is causing the problem. A runtime error usually refers to bugs that occur while the program is running, such as features that don't work, unexpected program behaviour, or program crashes.