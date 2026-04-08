#Linux 
1. account operation
	1. Load in
		1. `passwd`==修改密码==
		2. `sudo apt update && sudo apt upgrade`升级软件包
	2. Setting windows terminal
	3. Open WSL project in Windows 文件管理器
		1. `explorer.exe .`
	4. Store WSL project file 
		1. Linux root directory
		   `\\wsl$\<DistroName>\home\<UserName>\Project`
	5. 回收桶补丁
		1. `trash-put FILENAME`移动到回收站
		2. `trash-list`查看回收站
		3. `trash-restore`恢复文件
		4. `trash-empty`清空回收站
	6. GDB调试工具
		1. 入口：`gcc -g main.c -o main`之后接上`gdb main`
		2. 基本命令：
			1. `list NUM` or `l NUM`列出源代码，默认是10行
			2. `start`开始调试，默认是在main函数入口间断
			3. `info locals`或者简化成`i locals`表示查看当前栈帧局部变量的值
			4. `next`或者简化成`n`表示继续运行下一行。注意输出和下一行代码是会被覆写的。所以==输出一定要接换行符==，否则会被下一行代码的显示覆盖到。
			5. `backtrace`或者简化成`bt`查看各级函数调用以及参数
			6. `step`或者是`s`进入函数调用查看函数调用体内的数据发生情况
			7. `set var`设置变量的值
			8. `frame NUM`或者`f NUM`表示调整并选择栈帧
		3. 断点调试
			1. `display VARIABLE NAME` 在 每一次停下来的时候显示当前的sum值。使用`undisplay 1`（这里sum的编号是1）来处理。
			2. `break` 或者简写为`b`表示在运行到当前行的时候在此行添加一个断点
			3. `continue`简写为`c`连续运行直到断点
			4. 