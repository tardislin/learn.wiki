# CLR：
CLR(公共语言运行库,**Common Language Runtime**)和Java虚拟机一样也是一个运行时环境，是一个可由多种编程语言使用的运行环境。CLR的核心功能包括：内存管理、程序集加载、安全性、异常处理和线程同步，可由面向CLR的所有语言使用。并保证应用和底层操作系统之间必要的分离。CLR是**.NET Framework(开发平台)**的主要执行引擎。

***
## CLR的执行模式
**将源代码编译成托管模块(managed module)**
managed module 是一个可移植执行体(PE32/PE32+ protable executeable)文件  
managed 程序集总是利用 DEP(data execution prevention)和 ASLR(address space layout randomization)来增强整个系统的安全性。     
Intermediate language 中间语言 汇编器    
编译源代码文件的过程：C#源代码文件 ———— C#编译器 ———— managed module(中间语言和元数据)




