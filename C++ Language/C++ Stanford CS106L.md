#Lesson1
-GOALS
	-familiar with modern C ++ language style
	-syntax is not required(NOT as IDE -- stack overflow)
	-
-UNIQUE of C++
	-fast (when well written)
	-simple instruction
	-complete control over your program
	-funny fact --`asm`// assembly language is valid
-WEAKNESS OF C++
	-No objects or classes(类) 
	-Difficult to write generic or templated code
	-Tedious to write large programs
-DESIGN PHILOSOPHY OF C++
	-Allow the programmer full control, responsibility, and choice if they want it
	-Express ideas and intent directly in code
	-Enforce safety at compiler time whenever possible
	-Do not waste time or space
	-Compartmentalize messy constructions

+Example -hello world
	```
	#include <iostream.h>
	#include <stdlib>
	
	int main(int argc, char* argv)
	{
		std::cout << "Hello world" << std::endl;
		return 0;
	}
	```
	





#Lesson2
1. Stream
	1. 流的基本意义是把外部信号转换成为string，因为string才是可处理的
	2. `<sstream>` ==需要添加命令== `using namespace std;`
	3. `ostringstream oss("ssss")`输出流
		1. oss像是一个暂存器，可以把流存好，然后在调用的时候cout直接调用
		   
		   ```cpp
		   #include <sstream>
		   #include <iostream>
		   
		   using namespace std;
		   
		   int main(void) {
			   ostringstream oss; // create oss object
			   
			   // input data
			   oss << "Hello, ";
			   oss << 2025; // numbers don't need ""
			   oss << true; // bool is also valid
			   
			   string result = oss.str();
			   cout << result << endl; // output Hello, 2025 1
			   return 0;
			   
		   }
		   
		   ```
		   这是最常用的写法。当然，还有另一种写法
		   
		   ```cpp
		   ostringstream oss("Hello 2026");
		   cout << oss.str() << endl;
		   
		   ```
		   值得注意的是，当反复利用同一个oss的时候，当已经cout，那么指针回到oss开头，但是第一次使用的内容==没有被覆写掉==。所以在第二次使用的时候cout会被污染！
		   
		   但是有一种方法可以规避这个问题，就是使用`oss(stringstream::ate)`其中ate表示at the end，从尾部开始继续添加。这样第一次内容在cout之后不会被覆写掉或者混杂，而是和第二次一起出现
		   
		   除此之外，oss也可以实现格式化输入输出。这需要借助新的lib
		   
		   ```cpp
		   #include <iomanip> // refers to in and out manipulate
		   
		   
		   ```
		
		
		
	1. 关于`using namespace std;`
		1. 意义是省事，避免调用标准库的时候反复使用`std::`这样会比较复杂
		2. 适合场合：小代码，练习题。==不适合大型项目==（因为常常会和外置的冲突，很难纠错）
		3. 尽量避免全局使用，头文件不要用，或者限制作用域














