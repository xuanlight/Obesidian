#翻转单链表
	常见的是三指针法。有两指针法，核心是使用头节点当做其中一个指针。但是不能节省很多空间复杂度，而且存在失误的隐患。三指针法如下：
	```c
#include <stdio.h>
#include <stdlib.h>

typedef struct LNode {
	int data;
	LNode* next;
}LNode;

typedef LNode* Linklist;

typedef Linklist* PLinklist;



Linklist Initlist(void){
	Linklist head = (Linklist)malloc(sizeof(LNode));
	
	if (head == NULL){
		fprintf(stderr, "Fail to allocate space!\n");
		return NULL;
	}

	return head;
}

void insertAthead(Linklist head, int val){
	Linklist newnode = Initlist();

	newnode->data = val;
	newnode->next = head->next;
	head->next = newnode;
}

void traverseList(Linklist head){
	Linklist curr = head->next;
	while (curr != NULL){
		printf("%d ", curr->data);
		curr = curr->next;
	}
	printf("\n");
}



// Method one (Normal)
// Three Pointer method

void reverseList(Linklist head){
	Linklist first, second, third;
	second = head->next;
	first = NULL;

	while (second != NULL){
		third = second->next;
		second->next = first;
		first = second;
		second = third;

	}

}
	
	
	
int main(void)
{
	Linklist head = Initlist();
	head->data = 0;
	insertAthead(head, 1);
	insertAthead(head, 2);
	insertAthead(head, 3);
	insertAthead(head, 4);
	insertAthead(head, 5);

	traverseList(head);
	reverse01(&head);
	traverseList(head);

	return 0;	

}	
	```
	+这里的三个指针，一个处理当前节点，一个存储翻转后链表的第一个数据节点，一个指向后来需要的一个节点。
	+避免出错的关键是，在翻转之后的链表的末尾，也就是第一个数据节点的`->next`指向了第二个没有改。所以需要再用`head->next = NULL`完全初始化一下才能成功
#翻转完全单环循环链表
#翻转含有线性尾巴的循环链表
	+第一步是检查是不是循环链表，使用快慢双指针法
	```c
	int isCirclelinklist(Linklist head){
	Linklist fast = head, slow = head;
	while (fast != NULL && fast->next != NULL){
		if (fast == slow || fast->next == slow){
			return 1;
		}
		fast = fast->next->next;
		slow = slow->next;
	}
	return 0;
	}
	// when is circle return 1
	```
	+第二部是含有环的链表的环大小次测量。可以想到在循环的快慢指针法就已经迭代成功到环里面里。因此可以设计一个函数，让单链表返回0值，含有环就返回环的大小。也就是可以这么设计函数：
	```c
	// measure size of looplinklist
	int sizeOflooplinklist(Linklist head)
	{
		
		if (head == NULL) {
			printf("Invalid."); 
			return -1;
		}
		Linklist fast = head->next, slow = head;
		
		
		while (fast != NULL && fast->next != NULL){
			if (fast == slow){
				
				int cnt = 1;
				fast = fast->next;
				while (fast != slow){
					cnt++;
					fast = fast->next;
				}
				
				return cnt;
				
			}
			else {
			fast = fast->next->next;
			slow = slow->next;
			}
		}
		return 0;
		
		
		
	}
	
	
	
	
	
	
	```
	
	
	+我们使用`Elemtype`去表示待定的数据类型
	+这个问题首先要找到循环节点，然后把循环节点打开，最后在完成单链表的翻转之后再环化。因此可以想到，除了三指针法的三个指针，还需要一个环化指针`cirptr`来处理最后的环化。
		+对于环化节点的处置，首先最简单能够想到的就是哈希表法。但是哈希表需要每一次找到新节点都和前面所有的值比对。也就是Time-O(n^2)。可以想到，如果知道了环的大小，就会让第一次遍历和第二次遍历环节点的时候正好相差一个环。因此使用等速双指针就可以实现环节点的高效定位。这样省去了对于所有前节点的遍历，优化为Time-O(n)。例如
		```c
		// use equal-speed two pointer
		void reverseLooplinklist(Linklist head){
			
			if (head == NULL || head->next == NULL){
				return;
			}
			
			Linklist front = head, behind = head;
			int loop = sizeOflooplinklist(head);
			for (int i = 0; i < loop; i++){
				front = front->next;
			}
			
			while (front != behind){
				front = front->next;
				behind = behind->next;
			}
			for (int i = 0; i < loop - 1; i++){
				front = front->next;
			}
			
			front->next = NULL;
			reverseLinklist(head);
			front->next;
			
		}
		```
		
		
	
	
	
	
	
	
	