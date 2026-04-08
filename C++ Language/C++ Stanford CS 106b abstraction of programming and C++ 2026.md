 #Lesson1 Introduction to abstraction of programming and C++
 1. Defining key terms:
	 1. __Computational Thinking__ is a __problem solving process__ a way of solving problems, designing systems, and understanding human behavior that draws on concepts fundamental to computer science...
	 2. __coding skills__ that improved through practice
2. GOALS:__building a thinking mode that understanding the world in a CS way__ 
3. ==What is __ABSTRACTION__ ?==  Definition :Design that __hides the details__ of how something works while still ==allowing the user to access complex functionality==
4. Moving through the _abstraction boundary_: From the user side __I don't know the details but i can use__ to the implement side __How can i design a abstraction tool pack__
5. abstract data structures (vectors maps etc) -->OOP(object-oriented programming) --> arrays dynamic memory management linked data structures
6. ![[Pasted image 20260404110801.png]]

#A1 Step into c++
1. C++ gives us access into lower-level computing resources (directly control over computer memory) (fully control over their program)
#Assignment_01-1 Soundex

c++的类对应的是一个业务实体，包含业务实体需要的规则，输入和输出。类的边界最多把一个业务实体拆成工具类和业务类。工具类负责静态事务

定义的是类级别的常量，而对于别的是实例级别的常量。这说明，所有的示例创生的时候，实例常量被反复创建了。正确的方法是：
注意const标识符

```cpp
class Soundex { private: // 声明：这是类的静态成员，所有对象共享 
static const std::array<int, 26> soundexMap; 
}; // 类外初始化：整个程序只初始化这一次 
const std::array<int, 26> Soundex::soundexMap = { 
0,1,2,... // 对应A-Z的映射 
};
```


最小权限原则：把能够隐藏的尽量隐藏
C++提倡纯函数，放弃依赖外部状态
C++的哲学有避免无效状态的出现。例如为了防止没有初始化就调用，可以：

```cpp
class Soundex { 
private: 
	std::string orig; // 原始名字 
public: // 构造函数：创建对象的时候，必须传名字，直接初始化
	Soundex(const std::string& name) : orig(name) { // 这里还可以加校验：如果name是空的，直接抛异常，不让创建无效对象 
		if(name.empty()) 
			throw std::invalid_argument("名字不能为空"); 
		} 
};
```
看看这一段代码。注意这里面的冒号！

C++的private只存关键数据，临时变量不要放在里面占空间。
例如：
```cpp
std::string Soundex::convertToNumbers(const std::string& upperName) {
		// 👇 临时变量，函数内的，用完就释放 
	std::string numbers; 
	for (char c : upperName) { 
		numbers += std::to_string(soundexMap[c - 'A']); 
	} 
	return numbers; // 把结果返回出去，临时变量销毁也没关系，结果已经复制走了 
}
```

在函数内部定义并返回，这样可以最大限度减少空间浪费

除此之外，在类里面的定义的函数默认是内联函数，在编译环节会比较慢，适合小函数
对于在类外面定义，类里面声明的函数，可以编译分离较少编译压力，适合大的复杂的函数