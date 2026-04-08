1. indent工具的使用
	1. indent可以把代码格式化成某一种风格
	2. 使用`$ indent -kr -i8 main.c`
		1. kr是指使用K&R风格
		2. i8指缩进8个空格长度
2. gdb调试工具
3. 简单的汇编程序与x86系统
```S
 .section .data
data_items: 		#These are the data items
 .long 3,67,34,222,45,75,54,34,44,33,22,11,66,0

 .section .text
 .globl _start
_start:
 movl $0, %edi  	# move 0 into the index register
 movl data_items(,%edi,4), %eax # load the first byte of data
 movl %eax, %ebx 	# since this is the first item, %eax is
			# the biggest

start_loop: 		# start loop
 cmpl $0, %eax  	# check to see if we've hit the end
 je loop_exit
 incl %edi 		# load next value
 movl data_items(,%edi,4), %eax
 cmpl %ebx, %eax 	# compare values
 jle start_loop 	# jump to loop beginning if the new
 			# one isn't bigger
 movl %eax, %ebx 	# move the value as the largest
 jmp start_loop 	# jump to loop beginning

loop_exit:
 # %ebx is the status code for the _exit system call
 # and it already has the maximum number
 movl $1, %eax  	#1 is the _exit() syscall
 int $0x80
```

这个程序在一组数里
`.long`声明一组数，占32字节
类似的声明还有`.byte`声明占8字节`.acsii`取值为相应的ASCII码值
edi寄存器保存数组的当前位置

4. 关于寻址：需要一个开始的地址，一个基地址，一个倍数和一个索引。基地址和索引index是存储在寄存器里的。
5. ELF文件：elf文件格式是一个开放标准。各种UNIX系统的可执行文件都采用ELF格式。elf有三种类型：
	1. 可重定位文件
	2. 可执行文件
	3. 共享库
6. 汇编器的操作如图。![[Pasted image 20260406150601.png]]
7. 注意这里面的一句话*汇编器把不同的**section**合并成几个**segment***一般这两个术语都会翻译成**段**但是其实这两个概念有区别。在了解的时候应该注意区分。
8. 从左边看，是==链接器的视角==。ELF header会描述体系结构和操作系统等基本信息，对于program header在链接中不发挥作用，所以在图中是ignored标志。section header table标记了各个section的位置，所以有不同的箭头，表示可以在这一段访问里面的文件。
9. 从右边看，是==加载器的视角==。在终端准备运行这个文件的时候，操作系统找到这个文件，加载器负责把它从磁盘读到内存，解析文件格式，把代码数据放到正确位置，处理动态数据库（.so .dll)然后跳转到程序入口让程序开始运行。
10. 注意==**section header table 和 program header table 不需要按照图中位置出现，只是为了画图所以一个在首一个在尾**== 


# C语言本质
11. 关于extern和static关键字：在多个c程序要被链接在一起的时候，使用extern的函数声明是表示是相接的。虽然函数是默认相接的，但是变量不是，所以对于变量必须加上extern关键字，才会在.global和别的.data分配同一块空间。==具体使用而言==，在main访问stack的变量，那在main里要`extern in top`表示在外部找到这个变量继承使用。
12. 如果使用static，则表示具有internal Linkage。比如如果想阻止外界使用extern标识符来访问目前的文件，用于保护数据，那就可以使用static关键字变成internal Linkage的。**==可以发现，其实这就是封装的思想==**
13. 关于头文件：重复的代码是应该避免的。为了防止硬编码，在处理多文件的时候，可以自己写一个头文件。比如要调用stack的文件，那创建一个stack.h在里面写：
	```c
	#ifndef STACK_H
	#define STACH-H
	extern void push(char);
	extern char pop(void);
	extern int is_empty(void);
	#endif
	```
在这个情况下，应该写`#include "stack.h"`使用双引号。因为gcc首先查找-I选项目录。然后查找系统的头文件目录。对于用双引号的，则是首先找main函数所在目录。
注意，要是stack在子目录下。例如子目录s，那命令行要这么写：`gcc -c main.c -Is`这里就是说在子目录s里找。（-I是说子目录，后面接上名字，这里叫s）
14. 这里的ifndef和endif把关键字包起来了。这样做就是，加入已经定义了我们的宏，那第二次定义宏就会变成空文件。这样在main不小心多定义了一行宏的时候，就自动避免了重复定义宏。因为重复定义宏的bug很隐蔽，所以应该尽量避免这样的问题出现导致跑不动程序。而且，要是不同的宏里面不小心一个套一个，这个宏里面有另一个宏，不小心忘了里面还有一个宏，在最外面定义了这个宏，就会很尴尬地发现找不到错误。

#预处理和宏
15. 预处理的步骤：
	1. 把三联符换成单字符（在最新的gcc已经关闭了这个步骤）
	2. 把用\ 续行的代码连成一行
	3. 把注释替换为一个空格
	4. 剩下的代码行称为逻辑代码行。然后预处理器把逻辑代码行划分成token和空白字符。这里的token称为预处理token。
	5. 识别预处理指示，完成。
	6. 找出字符常量或者字符串中的转义序列，用相应的字节来替换它。比如把`\n`替换成字节0x0a
	7. 把相邻的字符串链接寄来
	8. 去掉空白字符，交给C编译器做语法解析
#函数类型和函数指针
16. 在C语言可以定义指向函数的指针。但是那具体是什么呢？
```c
#include <stdio.h>

void say_hello(const char *str)
{
	printf("Hello, %s\n", str);
}

int main(void) {
	void (*f)(const char *) = say_hello;
	f("Guys");
	return 0;
}
```

这里有一个很标准的C定义函数指针的范例。
这里函数指针在一开始写声明，只表示是指向那一类的函数的指针，而不是别的参数类型和返回值的函数的函数的指针。

关于函数指针，例如`typedef int F(void)`然后`F f, g;`相当于`int f(void)`
可以`F *e(void)`但是==不能==`F h(void)`

关于复杂声明：注意抽丝剥茧。`(*fp)`是指针！


# 函数接口
17. 函数接口的类型多样。一定要习惯查看MAN PAGE。在命令行界面使用命令man来调用函数的MAN PAGE
18. 关于动态分配的内存：malloc和free
	1. 程序中需要动态分配一个内存应该怎么办呢？可以定义一个缓冲区数组。这种方法不够灵活，因为有些内存大小只有在运行的时候再知道有多大。

7