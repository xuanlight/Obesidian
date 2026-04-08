- `atoi` (ASCII to Integer)
	- prototype `int atoi(chat*)`
	- function transform ASCII code into integer
- strncpy
	- 把特定的字符串片段复制而不是整个字符串全部复制
	- function prototype `char* strncpy(char* dest, const char* src, size_t n);`
	- 参数含义
		- dest: 目标字符数组（指针)，需要有足够的存储空间
		- src 被拷贝的字符串，const 保证不会被修改
		- n最大拷贝字符数
	- 从scr拷贝n个字符到dest
	- 如果src长度不够n，补\0
	- 返回dest，方便调用
	- 不会检查目标缓冲区大小，==需要保证dest容量大于n==
	- 原字符串必须是标准c字符串，也就是==必须以\0结尾==
	- 目标字符串==可能没有结束符==，会在strncpy之后才出现
	- 正确调用示例
		
		```c
		#include <stdio.h>
		#include <string.h>
		
		int main(void) {
			char* dest[10] = {0};
			char src = "Hello";
			strncpy(dest, src, 10);
			printf("s\n", dest);
			return 0;// print "Hello"
		}
		```
		
	- 但是有时候需要手动加结束符，因为复制会把原有的结束符==覆写掉==
	- 注意==src不需要一定是const类型==，只需要在调用函数的时候满足不被修改这个要求，因为C允许非const类型指针赋值给const类型指针