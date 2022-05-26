### 1]Stacks Q1
~~~#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct stack
{
    int data;
    struct stack *next;
} *NODE;

NODE getNODE(int item)
{
    NODE n = (NODE)malloc(sizeof(struct stack));
    if(n==NULL)
    {
        printf("Node is not created.\n");
        exit(0);
    }
    n->data = item;
    n->next = NULL;
    return n;
}

NODE push(NODE top, int item)
{
    NODE temp = getNODE(item);
    if(top==NULL)
        return temp;
    NODE cur = top;
    while(cur->next != NULL)
        cur = cur->next;
    cur->next = temp;
    return top;
}

NODE pop(NODE top)
{
    if(top==NULL)
    {
        printf("Shelf is empty.\n");
    }
    else
    {
        NODE tmp = top;
        top = top->next;
        //printf("%d\n", tmp->data);
        free(tmp);
    }
    return top;
}

void display_stack(NODE top)
{
    if(top==NULL)
    {
        printf("Stack is empty.\n");
    }
    else
    {
        NODE cur = top;
        int n, r, s;
        while(cur != NULL)
        {
            n = cur->data;
            s = 0;
            while(n!=0)
            {
                r = n%10;
                s = s*10 + r;
                n = n/10;
            }
            printf("%d ", s);
            cur = cur->next;
        }
        printf("\n");
    }
}


int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */  
    int n, data, n_pop;
    NODE top = NULL;
    scanf("%d", &n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &data);
        top = push(top,data);
    }
    scanf("%d", &n_pop);
    for(int i=0; i<n_pop; i++)
        top = pop(top);
    display_stack(top);
    return 0;
}
~~~
### 2] Stacks Q2
~~~#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct stack
{
    int data;
    struct stack *next;
} *NODE;

NODE getNODE(int item)
{
    NODE n = (NODE)malloc(sizeof(struct stack));
    if(n==NULL)
    {
        printf("Node is not created.\n");
        exit(0);
    }
    n->data = item;
    n->next = NULL;
    return n;
}

NODE push(NODE top, int item)
{
    NODE temp = getNODE(item);
    if(top==NULL)
        return temp;
    NODE cur = top;
    while(cur->next != NULL)
        cur = cur->next;
    cur->next = temp;
    return top;
}

NODE pop(NODE top)
{
    if(top==NULL)
    {
        printf("Shelf is empty.\n");
    }
    else
    {
        NODE temp = top, prev = NULL;
        while(temp->next!=NULL)
        {
            prev = temp;
            temp = temp->next;   
        }
        prev->next = NULL;
        free(temp);
    }
    return top;
}

void display_stack(NODE top)
{
    if(top==NULL)
    {
        printf("Stack is empty.\n");
    }
    else
    {
        NODE cur = top;
        while(cur != NULL)
        {
            printf("%d ", cur->data);
            cur = cur->next;
        }
        printf("\n");
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */    
    NODE top1 = NULL;
    NODE top2 = NULL;
    int n1, n2, d;
    scanf("%d", &n1);
    scanf("%d", &n2);
    for(int i=0; i<n1; i++)
    {
        scanf("%d", &d);
        top1 = push(top1, d);
    }
    for(int i=0; i<n2; i++)
    {
        scanf("%d", &d);
        top2 = push(top2, d);
    }
    scanf("%d", &n1);
    scanf("%d", &n2);
    for(int i=0; i<n1; i++)
        top1 = pop(top1);
    for(int i=0; i<n2; i++)
        top2 = pop(top2);
    display_stack(top2);
    display_stack(top1);
    return 0;
}
~~~
### 3] Stacks q3
~~~#include<stdio.h>
#include<stdlib.h>
#define max 100
typedef struct asteroids
{
    int top;
    int data[max];
}stack;

void push(stack *c);
void pop(stack*c);
int IsEmpty(stack *c);
void detect(stack *a , stack *b);

int main()
{
    stack a,b;
    int n,i;
    a.top=-1;
    b.top=-1;
    scanf("%d",&n);
      for(i=0;i<n;i++)
    {
        push(&a);
    }
        for(i=0;i<n;i++)
    {
        push(&b);
    }
        detect (&a,&b);
        return 0;
}

void push(stack *s)
{
    s->top++;
     scanf("%d",&s->data[s->top]);
}

void pop(stack *s)
{
    s->top--;
}

int IsEmpty(stack *s)
{
    if(s->top==-1)
    {
      return 1;
    }
    else{return 0;}
}

void detect(stack *a , stack *b)
{
  int m=0,n=0;
  while(IsEmpty(a)!=1  &&  IsEmpty(b)!=1)
  {
    if(a->data[a->top]==0)
    {
      pop(a);
    }
   else if(b->data[b->top]==0)
   {
     pop(b);
   }
   else if(a->data[a->top]>0  &&  b->data[b->top]>0)
   {
     pop(a);
     pop(b);
     n++;
     printf("0 ");
   }
   else if(a->data[a->top]<0  &&  b->data[b->top]<0)
   {
     pop(a);
     pop(b);
     n++;
     printf("0 ");
   }
   else
   {
     pop(a);
     pop(b);
     m++;
     printf("1 ");
   }
 } 
 printf("\n%d",m);
 printf("\n%d",n);
}
~~~
### 4] Stacks Q4
~~~#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct stack
{
    int data;
    struct stack *next;
} *NODE;

NODE push(NODE top, int item)
{
    NODE tmp = (NODE)malloc(sizeof(struct stack));
    if(tmp==NULL)
    {
        printf("Memory error.\n");
        exit(0);
    }
    tmp->data = item;
    if(top==NULL)
        tmp->next = NULL;
    else
        tmp->next = top;
    return tmp;
}

NODE pop(NODE top)
{
    if(top==NULL)
    {
        printf("Shelf is empty.\n");
    }
    else
    {
        NODE tmp = top;
        top = top->next;
        //printf("%d\n", tmp->data);
        free(tmp);
    }
    return top;
}

void display(NODE top, int k)
{
    if(top==NULL)
    {
        printf("Stack is empty.\n");
    }
    else
    {
        NODE cur = top;
        int cw=0, cl=0;
        while(cur != NULL)
        {
            if(cur->data % k == 0)
            {
                printf("W "); 
                cw++;
            }
            else
            {
                printf("L ");  
                cl++;
            }
            cur = cur->next;
        }
        printf("\n%d\n%d", cw, cl);
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */ 
    int n, k, d;
    NODE top = NULL;
    scanf("%d %d", &n, &k);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        top = push(top, d);
    }
    display(top, k);
    return 0;
}
~~~
### 5] Stacks Q5
~~~#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct stack
{
    int data;
    struct stack *next;
} *NODE;

NODE push(NODE top, int item)
{
    NODE tmp = (NODE)malloc(sizeof(struct stack));
    if(tmp==NULL)
    {
        printf("Memory error.\n");
        exit(0);
    }
    tmp->data = item;
    if(top==NULL)
        tmp->next = NULL;
    else
        tmp->next = top;
    return tmp;
}

NODE pop(NODE top)
{
    if(top==NULL)
    {
        printf("Shelf is empty.\n");
    }
    else
    {
        NODE tmp = top;
        top = top->next;
        //printf("%d\n", tmp->data);
        free(tmp);
    }
    return top;
}

void inc(NODE top, int k,int v, int d)
{
    if(top==NULL)
    {
        printf("Stack is empty.\n");
    }
    else
    {
        NODE cur = top;
        int i =0;
        while(cur != NULL)
        {
            if(i>=(d-k))
                cur->data += v;
            printf("%d ", cur->data);
            i++;
            cur = cur->next;
        }
        printf("\n");
    }
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */  
    int n_push, n_pop, k, v, d;
    NODE top = NULL;
    scanf("%d", &n_push);
    scanf("%d", &n_pop);
    scanf("%d", &k);
    scanf("%d", &v);
    for(int i=0; i<n_push; i++)
    {
        scanf("%d", &d);
        top = push(top, d);
    }
    for(int i=0; i<n_pop; i++)
        top = pop(top);
    d = n_push - n_pop;
    inc(top, k, v, d);
    return 0;
}
~~~
### 6]Stacks Q6
~~~#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct game 
{
    int data;
    struct game *next;
}*node;

node push(node top,int num)
{
    node newnode=(node)malloc(sizeof(struct game));
    if(newnode==NULL)
    {
        printf("memoryless");
        exit(0);
    }
    newnode->data=num;
    if(top==NULL)
        newnode->next=NULL;
    else
        newnode->next=top;
    return newnode;
}

node pop(node top)
{
    if(top==NULL)
    {
        printf("underflow");
    }
    else
    {
        node temp=top;
        top=top->next;
        free(temp);
    }
    return top;
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */    
    node top1=NULL,top2=NULL;
    int n,num;
    scanf("%d",&n);
    for(int i=0;i<n;i++)
    {
        scanf("%d",&num);
        top1=push(top1,num);
    }
    for(int i=0;i<n;i++)
    {
        scanf("%d",&num);
        top2=push(top2,num);
    }
    int num1,num2;
    node cur1=top1,cur2=top2;
    while(cur1!=NULL&&cur2!=NULL)
    {
        num1=cur1->data;
        num2=cur2->data;
        if(num1>num2)
        {
            printf("1 ");
            cur2=pop(cur2);
        }
        if(num1<num2)
        {
            printf("2 ");
            cur1=pop(cur1);
        }
        if(num1==num2)
        {
            printf("0 ");
            cur1=pop(cur1);
            cur2=pop(cur2);
        }
    }
    return 0;
}
~~~
[Stacks_HR](www.hackerrank.com/stack-evaluation)