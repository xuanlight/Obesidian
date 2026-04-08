1. queue
	1. definition 队列是一种针对于先进先出的数据结构。一个队列有头结点，尾节点两个必备量。如果合适可以还有大小量。
	2. 在C语言里没有自带的队列。==可以用链表来实现队列==。例如：
	   
	```c
	typedef struct Qnode {
		int val;
		struct Qnode* next;
	}Qnode;
	
	typedef struct Queue {
		Qnode* front;
		Qnode* rear
		int size;
	}Queue;
	
	// Initialize queue
	void initQueue(Queue* q){
		q->front = q->rear = NULL;
		q->size = 0;
	}
	
	// enqueue
	void enqueue(Queue* q, int val){
		Qnode* newNode = (Qnode*)malloc(sizeof(Qnode));
		newNode->val = val;
		newNode->next = NULL;
		if (q->rear = NULL) {
			q->front = q->rear = newNode;
		} else {
			q->rear->next = newNode;
			q->rear = newNode;
		}
		q->size++;
		
	}
	
	// dequeue
	int dequeue(Queue* q){
		if (q->front == NULL){
			return -1;// queue is blank queue
		}
		Qnode* temp = q->front;
		int val = temp->val;
		q->front = q->front->next;
		if (q->front == NULL){
			q->rear = NULL;
		}
		free(temp);
		q->size--;
		return val;
	}
	```
	
	这里是基本的队列操作。实际环境里还有==销毁队列，清空队列，判空队列，遍历队列==的这四种操作。一般代码如下：
	
	```c
	// destroy
	void DestroyQueue(Queue* q){
		QNode* curr = q->front;
		QNode* temp = curr;
		while (!curr){
			curr = curr->next;
			free(temp);
			temp = curr;
		}
		return;
	}
	
	// clean queue
	void cleanqueue(Queue* q){
		while (!q->front){
			dequeue(q);
		}
	}
	
	```

#Circle_Queue循环队列

一般使用数组实现。

- 定义
  
  ```c
  #include <stdio.h>
  
  typedef struct circleQueue {
	  int size;
	  Elemtype* array;
	  Elemtype* end1, end2;
  }
  
  // empty
  end1 == end2;
  
  // full
  end1 + 1 - end2 == 0 (MOD SIZE);
  
  
  ```
  

