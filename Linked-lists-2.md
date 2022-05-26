### 1] Dll
~~~#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct node
{
    char data[25];
    struct node *prev;
    struct node *next;
}*NODE;

NODE getNode(char d[25])
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
        exit(0);
    //scanf("%d", &n->data);
    strcpy(n->data, d);
    n->next = NULL;
    n->prev = NULL;
    return n;
}

NODE insert_end(NODE head, char d[25])
{
    NODE temp = getNode(d);
    if(head==NULL)
        return temp;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = temp;
    temp->prev = cur;
    return head;
}

NODE delete(NODE head, char key[25])
{
    if(head==NULL)
        return head;
    NODE cur = head;
    while(cur!=NULL)
    {
        if(!(strcmp(cur->data,key)))
            break;
        cur = cur->next;
    }
    if(cur->next==NULL)
        cur->prev->next = NULL;
    else
    {
        cur->prev->next = cur->next;
        cur->next->prev = cur->prev;
    } 
    free(cur);
    return head;
}

void display(NODE head)
{
    if(head==NULL)
        printf("Linked list is empty.\n");
    else
    {
        NODE cur = head;
        //printf("Elements in the linked list : ");
        while(cur!=NULL)
        {
            printf("%s ", cur->data);
            cur = cur->next;
        }
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */ 
    NODE head = NULL;
    int n, q;
    char d[25];
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%s", d);
        head = insert_end(head,d);
    }
    scanf("%d", &q);
    for(int i=0; i<q; i++)
    {
        scanf("%s", d);
        head = delete(head, d);
    }
    display(head);
    return 0;
}
~~~
### 2]Reverse in groups 1
~~~#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct node
{
    int data;
    struct node *prev;
    struct node *next;
}*NODE;

NODE getNode(int d)
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
        exit(0);
    //printf("Enter a number : ");
    n->data = d;
    n->next = NULL;
    n->prev = NULL;
    return n;
}

NODE insert_end(NODE head, int d)
{
    NODE temp = getNode(d);
    if(head==NULL)
        return temp;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = temp;
    temp->prev = cur;
    return head;
}

NODE reverse_in_groups(NODE head, int k)
{
    if(head==NULL)
        return head;
    int c = 0;
    NODE cur = head, nxt = NULL, p = NULL;
    while(cur!=NULL && c<k)
    {
        nxt  = cur->next;
        cur->next = p;
        p = cur;
        cur = nxt;
        c++;
    }
    if (nxt !=  NULL)
       head->next = reverse_in_groups(nxt, k);
    return p;
}

void display(NODE head)
{
    if(head==NULL)
        printf("Linked list is empty.\n");
    else
    {
        NODE cur = head;
        while(cur!=NULL)
        {
            printf("%d ", cur->data);
            cur = cur->next;
        }
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */  
    NODE head = NULL;
    int n, k, d;
    scanf("%d %d", &n, &k);
    for(int i=0;i<n;i++)
    {
        scanf("%d", &d);
        head = insert_end(head, d);
    }
    head = reverse_in_groups(head, k);
    display(head);
    return 0;
}
~~~
### 3]Reverse 45 
~~~#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct node
{
    char data[25];
    struct node *prev;
    struct node *next;
}*NODE;

NODE getNode(char d[25])
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
        exit(0);
    //scanf("%d", &n->data);
    strcpy(n->data, d);
    n->next = NULL;
    n->prev = NULL;
    return n;
}

NODE insert_end(NODE head, char d[25])
{
    NODE temp = getNode(d);
    if(head==NULL)
        return temp;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = temp;
    temp->prev = cur;
    return head;
}

NODE delete(NODE head, char key[25])
{
    if(head==NULL)
        return head;
    NODE cur = head, temp = NULL;
    while(cur!=NULL)
    {
        if(!(strcmp(cur->data,key)))
            break;
        cur = cur->next;
    }
    if(cur->next==NULL)
        cur->prev->next = NULL;
    else
    {
        temp = cur->next;
        cur->prev->next = temp;
        cur->next->prev = cur->prev;
    }
    free(cur);
    return head;
}

void display(NODE head)
{
    if(head==NULL)
        printf("Linked list is empty.\n");
    else
    {
        NODE cur = head;
        //printf("Elements in the linked list : ");
        while(cur!=NULL)
        {
            printf("%s ", cur->data);
            cur = cur->next;
        }
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    NODE head = NULL;
    int n, q;
    char d[25];
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%s", d);
        head = insert_end(head,d);
    }
    scanf("%d", &q);
    for(int i=0; i<q; i++)
    {
        scanf("%s", d);
        head = delete(head, d);
    }
    display(head);
    return 0;
}
~~~
### 4] Sort A “K” Sorted Doubly Linked List
~~~#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct node
{
    int data;
    struct node *prev;
    struct node *next;
}*NODE;

NODE getNode(int d)
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
        exit(0);
    //printf("Enter a number : ");
    n->data = d;
    n->next = NULL;
    n->prev = NULL;
    return n;
}

NODE sort(NODE head, int k)
{
    if(head==NULL || head->next==NULL)
        return head;
    NODE temp1, temp2, temp3;
    for(NODE i = head->next; i!=NULL; i=i->next)
    {
        NODE j = i;
        while(j->prev!=NULL && j->prev->data>j->data)
        {
            temp1 = j->prev->prev;
            temp2 = j->prev;
            temp3 = j->next;
            j->prev->next = temp3;
            j->prev->prev = j;
            j->prev = temp1;
            j->next = temp2;
            if(temp1 != NULL)
                temp1->next = j;
            if(temp3 != NULL)
                temp3->prev = temp2;
        }
        if(j->prev == NULL)  //resetting the head if j->prev = NULL
            head = j;
    }
    return head;
}

NODE insert_end(NODE head, int d)
{
    NODE temp = getNode(d);
    if(head==NULL)
        return temp;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = temp;
    temp->prev = cur;
    return head;
}

void display(NODE head)
{
    if(head==NULL)
        printf("Linked list is empty.\n");
    else
    {
        NODE cur = head;
        while(cur!=NULL)
        {
            printf("%d ", cur->data);
            cur = cur->next;
        }
        printf("%d", -1);
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */ 
    NODE head = NULL;
    int t, k;
    signed int d;
    scanf("%d", &t);
    scanf("%d", &k);
    while(1)
    {
        scanf("%d", &d);
        if(d==-1)
            break;
        head = insert_end(head,d);
    }
    head = sort(head,k);
    display(head);
    return 0;
}
~~~
### 5] Rotate Dll
~~~#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct node
{
    int data;
    struct node *prev;
    struct node *next;
}*NODE;

NODE getNode(int d)
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
        exit(0);
    //printf("Enter a number : ");
    n->data = d;
    n->next = NULL;
    n->prev = NULL;
    return n;
}

NODE insert_end(NODE head, int d)
{
    NODE temp = getNode(d);
    if(head==NULL)
        return temp;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = temp;
    temp->prev = cur;
    return head;
}

NODE rotate(NODE head)
{
    if(head==NULL || head->next==NULL)
        return head;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = head;
    head->prev = cur;
    head = head->next;
    head->prev->next = NULL;
    head->prev = NULL;
    return head;
}

void display(NODE head)
{
    if(head==NULL)
        printf("Linked list is empty.\n");
    else
    {
        NODE cur = head;
        while(cur!=NULL)
        {
            printf("%d ", cur->data);
            cur = cur->next;
        }
        printf("\n");
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    NODE head[50] = {NULL};
    int t, k[50];
    signed int d;
    scanf("%d", &t);
    for(int i=0; i<t; i++)
    {
        while(1)
        {
             scanf("%d", &d);
             if(d==-1)
                break;
             head[i] = insert_end(head[i], d);
        }
        scanf("%d", &k[i]);
    }
    for(int i=0; i<t; i++)
    {
        for(int j=0; j<k[i]; j++)
            head[i] = rotate(head[i]);
        display(head[i]);   
    }
    return 0;
}
~~~
### 6] Delete all the even nodes from a Doubly Linked List
~~~#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct node
{
    int data;
    struct node *prev;
    struct node *next;
}*NODE;

NODE getNode(int d)
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
        exit(0);
    //printf("Enter a number : ");
    n->data = d;
    n->next = NULL;
    n->prev = NULL;
    return n;
}

NODE insert_end(NODE head, int d)
{
    NODE temp = getNode(d);
    if(head==NULL)
        return temp;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = temp;
    temp->prev = cur;
    return head;
}

NODE delete_even(NODE head)
{
    if(head==NULL)
        return head;
    NODE cur = head, temp = NULL;
    while(cur!=NULL)
    {
        temp = cur;
        cur = cur->next;
        if(temp->data%2==0)
        {
            if(temp->next==NULL)
                temp->prev->next  = NULL;
            else
            {
                temp->next->prev = temp->prev;
                temp->prev->next = temp->next;
            }
            free(temp);
        }
    }
    return head;
}

void display(NODE head)
{
    if(head==NULL)
        printf("Linked list is empty.\n");
    else
    {
        NODE cur = head;
        while(cur!=NULL)
        {
            printf("%d ", cur->data);
            cur = cur->next;
        }
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    NODE head = NULL;
    signed int d;
    while(1)
    {
        scanf("%d", &d);
        if(d==-1)
            break;
        head = insert_end(head, d);
    }
    head = delete_even(head);
    display(head);
    return 0;
}
~~~
### 7] DLL_L
~~~#include<stdlib.h>

typedef struct node
{
    int data;
    struct node *prev;
    struct node *next;
}*NODE;


NODE getNode(int d)
{
    NODE n = (NODE)malloc(sizeof(struct node));
    if(n==NULL)
        exit(0);
    //printf("Enter a number : ");
    n->data = d;
    n->next = NULL;
    n->prev = NULL;
    return n;
}

NODE insert_end(NODE head, int d)
{
    NODE temp = getNode(d);
    if(head==NULL)
        return temp;
    NODE cur = head;
    while(cur->next!=NULL)
        cur = cur->next;
    cur->next = temp;
    temp->prev = cur;
    return head;
}

NODE addNode(NODE head, int pos, int data)
{
    int flag = 0, i=0;
    NODE temp = getNode(data);
    if(head==NULL)
        return head;
    NODE cur = head;
    while(cur->next!=NULL)
    {
        if(i==pos+1)
        {
            flag = 1;
            break;
        }
        cur = cur->next;
        i++;
    }
    i++;
    if(i==pos+1)
    {
        cur->next = temp;
        temp->prev = cur;
    }
    if(flag)
    {
        temp->next = cur;
        temp->prev = cur->prev;
        cur->prev->next = temp;
        cur->prev = temp;
    }
    return head;
}

void display(NODE head)
{
    if(head==NULL)
        printf("Linked list is empty.\n");
    else
    {
        NODE cur = head;
        while(cur!=NULL)
        {
            printf("%d ", cur->data);
            cur = cur->next;
        }
    }
}

int main()
{
    int n, x, p;
    scanf("%d", &n);
    NODE head = NULL;
    for(int i=0; i<n; i++)
    {
        scanf("%d", &x);
        head = insert_end(head, x);
    }
    scanf("%d", &p);
    scanf("%d", &x);
    head = addNode(head,p,x);
    display(head);
    return 0;
}
~~~
[Dll_HR](www.hackerrank.com/reverse-1649154899)