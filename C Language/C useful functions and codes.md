- `atoi` (ASCII to Integer)
	- prototype `int atoi(chat*)`
	- function transform ASCII code into integer
- queue and stack transformation
	- queue -> stack
	
		```c
		// queue definition
		
		typedef struct ListNode{
			int val;
			struct ListNode* next;
		}ListNode, *LinkList;
		
		typedef struct Queue{
			ListNode* head;
			ListNode* tail;
			int size;
			
		}Queue;
		
		
		
		
		
		```
	