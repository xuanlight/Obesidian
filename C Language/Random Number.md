```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
```
-fake random
	-random function is a fake random function which is written as
	`int r = a + rand() % (b - a + 1)`
	include all integer between a and b (including a and b)
	-random function naturally produce number between 0 and MAX_RANDOM(depend on compiler and environment)
+random seed(srand function)
	+random seed is an integer produced from time. And therefore it's a real random number.
	+random seed is usually written as followed
	```c
	int main(){
	srand((unsigned int)time(NULL));
	// random number between 1 to 10
	for (int i = 0; i < 5; i++){
		int r = 1 + rand() % 10;
			printf("%d ", r);
		}
		return 0;
	}
	```
	This random seed will produce different seed to produce random number.