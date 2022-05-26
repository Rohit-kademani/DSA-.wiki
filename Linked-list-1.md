### 1] Insert a Node at the Tail of a Linked List
~~~/*
 * For your reference:
 *
 * SinglyLinkedListNode {
 *     int data;
 *     SinglyLinkedListNode* next;
 * };
 *
 */
SinglyLinkedListNode* insertNodeAtTail(SinglyLinkedListNode* head, int data) 
{
    SinglyLinkedListNode* temp = create_singly_linked_list_node(data);
    if(head==NULL)
        return temp;
    SinglyLinkedListNode* cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = temp;
    return head;
}
~~~
### 2] Insert a node at a specific position in a linked list
~~~ * Complete the 'insertNodeAtPosition' function below.
 *
 * The function is expected to return an INTEGER_SINGLY_LINKED_LIST.
 * The function accepts following parameters:
 *  1. INTEGER_SINGLY_LINKED_LIST llist
 *  2. INTEGER data
 *  3. INTEGER position
 */

/*
 * For your reference:
 *
 * SinglyLinkedListNode {
 *     int data;
 *     SinglyLinkedListNode* next;
 * };
 *
 */

SinglyLinkedListNode* insertNodeAtPosition(SinglyLinkedListNode* llist, int data, int position) 
{
    int i=0;
    SinglyLinkedListNode* temp = create_singly_linked_list_node(data);
    if(llist==NULL)
        return temp;
    else if(llist->next == NULL)
    {
        temp->next = llist;
        llist = temp;
        return llist;
    }
    else
    {
        SinglyLinkedListNode* cur = llist;
        SinglyLinkedListNode* prev = llist;
        while(cur!=NULL)
        {
            if(i==position)
                break;
            i++;
            prev = cur;
            cur = cur->next;
        }   
        temp->next = cur;
        prev->next = temp;
        return llist;
    }
}
~~~
### 3]Insertion a node at head of the linked lists 
~~~
/*
 * For your reference:
 *
 * SinglyLinkedListNode {
 *     int data;
 *     SinglyLinkedListNode* next;
 * };
 *
 */
SinglyLinkedListNode* insertNodeAtHead(SinglyLinkedListNode* llist, int data) 
{
    SinglyLinkedListNode* temp = create_singly_linked_list_node(data);
    if(llist == NULL)
        return temp;
    temp->next = llist;
    llist = temp;
    return llist;
}
~~~
[Linked list_HR](www.hackerrank.com/lists-1646823391)