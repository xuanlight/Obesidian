+Problem 1找到相交链表的相交节点
	题面：
	给定两个单链表的头节点 `headA` 和 `headB` ，请找出并返回两个单链表相交的起始节点。如果两个链表没有交点，返回 `null` 。
	图示两个链表在节点 `c1` 开始相交**：**

[![](https://assets.leetcode.cn/aliyun-lc-upload/uploads/2018/12/14/160_statement.png)](https://assets.leetcode.cn/aliyun-lc-upload/uploads/2018/12/14/160_statement.png)
	题目数据 **保证** 整个链式结构中不存在环。
	**注意**，函数返回结果后，链表必须 **保持其原始结构** 
	
	+My solution:找到两个链表的大小，让头指针走出差步骤，然后同步前进。
	```

	int sizeOflinklist(struct ListNode* head){
	    int cnt = 0;
	
	    while (head != NULL){
	
	        cnt++;
	
	        head = head->next;
	
	    }
	
	    return cnt;
	
	}
	  
	struct ListNode *getIntersectionNode(struct ListNode *headA, struct ListNode *headB) {
	    int lenA = sizeOflinklist(headA);
	
	    int lenB = sizeOflinklist(headB);
	
	
	    struct ListNode* Aptr = headA;
	
	struct ListNode* Bptr = headB;
	
	    if (lenA > lenB){
	
	        for (int i = 0; i < lenA - lenB; i++){
	
	            Aptr = Aptr->next;
	
	        }

    }

    else if (lenA < lenB){

        for (int i = 0; i < lenB - lenA; i++){

            Bptr = Bptr->next;

        }

    }

  

    while (Aptr != Bptr){

        Aptr = Aptr->next;

        Bptr = Bptr->next;

        if (Aptr == NULL){

            return NULL;

        }

    }

    return Aptr;
}
	```
	+进阶：双指针法
	struct ListNode *getIntersectionNode(struct ListNode *headA, struct ListNode *headB) {
    if (headA == NULL || headB == NULL) return NULL;
    struct ListNode *pA = headA, *pB = headB;
    while (pA != pB) {
        pA = pA ? pA->next : headB;
        pB = pB ? pB->next : headA;
    }
    return pA;
	}
	```
	
	
	
	+虚拟头结点`dummy`的应用__如果head就是不存储信息，就替代了dummy。
-链表的排序
	-归并排序
	对于链表而言，由于链表是节点，不是数据，是不可复制的，所以归并排序需要把链表拆成节点，作为最小单位参与运算。因此需要特别注意`head->next == tail`的条件下，特别的有`head->next = NULL;return head;`这样的处理。
	时间复杂度是nlogn，
	当自顶向下归并，空间复杂度是O(n),是栈调用的深度！！
	为了进一步优化，实际采用自底向上的归并。但是为了不要逐一保存节点，我们把空间复杂度转化成时间复杂度，实际的效果就是使用curr和长度标识len来逐步截取，合并然后归还。每断开一次，就合并回来，实际上就让整个链表没有断过。这里把需要存储的O(n)空间合并到了时间复杂度O(nlogn)内部
	实际代码实现：
	
+Problem 3 重排链表
[https://leetcode.cn/problems/LGjMqU/description/]
这个问题的核心是要节点变换
	标准解法就是把链表拆成前后两个子链，然后把后一个子链翻转，然后合并两个子链。
	这里不写出完整代码
	另一个思路是让后半部分成环，然后在环的节点移动指针来缩小环编织新的链。好处是不用断链，坏处是不能逆向移动很影响向前溯源，这一层产生了一个n的时间复杂度。因此前一个方法是更合适的。

+找到环节点！
这个问题首先还是用快慢指针法进入环。然后通过数学计算发现，当速度比是1:2的时候，满足入环前距离a = 相撞节点距离环节点距离c，然后在具体节点体现为a = c -1,于是把快节点前置到链表首，把慢节点前进1，然后就可以让他们相撞在入环节点。
代码这里省略了
