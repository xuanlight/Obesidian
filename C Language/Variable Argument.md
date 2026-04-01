#headfile 
	```c
	#include <stdarg.h>
	```

#type 
	-functions with variable arguments
		-definition
		function is usually defined as
		`int Function(int count, ...)`
		and inside this function,  for example, to find the sum,
		```c
		{
			total = 0;
			va_list ap;
			va_start(ap, count);
			for (int i = 0, i < count; i++){
				total += va_arg(ap, int);
			}
			va_end(ap);
			return total;
		}
		```
		-va_list is the total list of variable arguments. And va_start start traversal,va_arg(ap, type)rule out the type of variable arguments, va_end(ap)finish and clean up
	+in macro definition
		+`__VA_ARG__`provide variable arguments in macro.