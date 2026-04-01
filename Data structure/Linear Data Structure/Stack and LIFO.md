#栈
- 数据对象D 相同类型
- 数据关系R 体现线性关系
- 栈底元素无前驱，栈顶元素无后继
- 操作受限：只能在栈顶操作

空栈：栈不包含任何元素的状态
定义函数（时间复杂度O（1））
	`pop`函数
	`push`函数
	满栈（不可调用push）
	判满
	判空
	创建

实现：
	*顺序存储（数组）* RECOMMENDED!!
		连续内存空间 -内存空间充足
		随机访问能力强 -追求访问速度
		容量需要预先确定 - 元素数量可以预估
	*链式存储（数组）*
		离散内存节点 -内存空间受限
		动态分配释放 -频繁增减操作
		容量理论无上限 -元素数量变化大
	


设计哲学：
	目标清晰，操作有目的性。

定序入栈的种类：
	example 1-2-3
	1. in 1-2-3 out 3-2-1
	2. in 1 out 1 in 2-3 out 3-2
	3. in 1-2 out 2-1 in 3 out 3
	4. in 1-2 out  2 in 3 out 3-1
	5. in 1 out 1 in 2 out 2 in 3 out 3
	卡特兰数

栈的标准定义
	顺序存储
	```cpp
	#include <stdio.h>
	#include <stdlib.h>
	
	#define MAX_SIZE 100
	
	int stack[MAX_SIZE];
	int p = 0;
	int pop(void){
		return stack[p--];
	}
	
	void push(int n){
		if (p = MAX_SIZE){
		std::cerr<<"Fail to store." << std::cendl;
		}
		stack[p++] = n;
	}
	
	
	```

- 例子 -括号匹配




















