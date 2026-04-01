#链表类型
	#单链表
	-Definition
	```c
	typedef struct LNode{
		// data
		LNode* next;
	}LNode, *Linklist;
	typedef Linklist* PLinklist;
	```
	-Initiate
	```c
	Linklist initList(void){
		Linklist head = (Linklist)malloc(sizeof(LNode));
		 if (head == NULL){
			 fprintf(stderr, "Fail to allocate space!\n");
			 return NULL;
		 }
		 head->next = NULL;
		 return head;
	}
	```
	-Destroy
	```c
	void destroyList(PLinklist plist){
	Linklist curr = *plist;
	while (curr != NULL){
		Linklist temp = curr;
		curr = curr->next;
		free(curr);
	}
	free(*plist);
	}
	```
	-Tail pointer
	```c
	struct Lnode{
		// data
		LNode* next;
		LNode* tail;
	}
		```
	-Insert new node 
	```c
	void insertNewnode(Elemtype data, int location)
	{
		LNode* new_node = (Linklist)malloc(LNode);
		new_node->data = Elemtype data;
		LNode* curr;
		for (int i = 0; i < location; i++){
			curr = curr->next;
		}
		// order quest
		
		new_node->next = curr->next;
		curr->next = new_node;
		
		
	}
	// 一般把某个节点的指针用LNode，对于首元节点的指针用Linklist
	```
	
	
	#双向链表
	#循环链表
		no null pointer, the tail is linked with head node
		
		
		

	