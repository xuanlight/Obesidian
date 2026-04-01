1. 用队列实现栈
	
	```c
	// queue definition
	typedef struct Qnode {
		int val;
		struct Qnode* next;
	}Qnode;
	
	typedef struct Queue {
		Qnode* front;
		Qnode* rear
		int size;
	}Queue;
	
	// function prototype
	Queue* initQueue(void);
	void enqueue(Queue* q, int val);
	int dequeue(void);
	bool isEmptyQueue(Queue* q);
	
	```
	
	使用队列实现栈，需要两个队列q1和q2。前者负责储存，后者负责中转数据。
	
	```c
	typedef struct Stack{
		Queue q1;
		Queue q2;
	}Stack;
	
	void initStack(Stack* s){
		initQueue(&s->q1);
		intiQueue(&s->q2);
	}
	
	// push in stack
	void push(Stack* s, int val){
		enqueue(&s->q1, val);
	}
	
	// pop out 
	int pop(Stack *s){
		if (s->q1.size == 0){
			return -1;// stack is empty
		}
		int val;
		while (s->q1.size > 1){
			val = dequeue(&s->q1);
			enqueue(&s->q2, val);
		}
		int topVal = dequeue(&s->q1){
			// reverse q1 and q2;
			Queue temp = s->q1;
			s->q1 = s->q2;
			s->q2 = temp;
			return topVal;
		}
	}
	
	// 获取栈顶元素
	int top(Stack* s) {
    if (s->q1.size == 0) {
        return -1; // 栈为空
    }
    while (s->q1.size > 1) {
        int val = dequeue(&s->q1);
        enqueue(&s->q2, val);
    }
    int topVal = dequeue(&s->q1); // 获取栈顶元素
    enqueue(&s->q2, topVal); // 将栈顶元素重新入队
    // 交换 q1 和 q2
    Queue temp = s->q1;
    s->q1 = s->q2;
    s->q2 = temp;
    return topVal;
}
//  判断栈是否为空     
int isEmpty(Stack* s) {
    return s->q1.size == 0;
}

// 获取栈的大小
int size(Stack* s) {
    return s->q1.size;
}

// 销毁栈
void destroyStack(Stack* s) {
    while (!isEmpty(s)) {
        pop(s);
    }
}

	```



	
	
	
	
	
	
	
	