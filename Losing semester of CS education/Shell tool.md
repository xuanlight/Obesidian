1. shell是什么
	1. 指令输入的方式有很多，包括图形交互界面GUI等等。而shell是最基本的交互方式，文字交互。
	2. shell的核心功能就是允许你执行程序并且获得某种半结构化的输出。
	3. shell的类别有很多。最基础的`Bourne Again SHell`是我们使用的shell工具。简称bash。这是最广泛使用的shell，他的语法和别的shell类似。
2. shell的一般文本接口：
	1. `missing:~$`表示主机名是missing，当前的工作目录是~（表示home）$表示你的身份不是root用户
3. shell的指令尝试
	1. date
	   xx years x month xxxx
	2. echo hello
	   hello
	3. pwd (print working directory)
	   *path*
	4.  path
	   absolute path -- whole path form C:/ or D:/ or usr:/
	   relative path -- relative to working directory ../next/sss.exe
	5. cd (change directory)
		1. `cd /home`
		2. `cd ./xxx` current directory
		3. `cd ../`parent directory
		4. `cd ..`back to parent directory
		5. `cd ~`back to home path
		6. `cd /`back to root 
	6. ls
	   list all files in working directory
		`ls -l` detailed information about files under working directory
	7. mv
	8. cp
	9. mkdir
	   创建新目录
	10. man
4. 关于文件
	1. 创建新文件：
		1. `touch `创建新文件
		2. `nano xx.c`系统的文本编辑器
		3. `vim xx.c`使用vim编辑器编辑
		4. `./xx.out`运行
		5. `rm`删除指令
			1. `rm FILENAME`delete file
			2. `rm -f DIRECNAME` delete
			3. `rm -r DIRECNAME`递归删除
			4. `rm -rf DIRECNAME`
		6. 
