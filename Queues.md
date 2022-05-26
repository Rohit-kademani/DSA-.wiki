### 1] Agricultural loans 
~~~#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct queue
{
    char type[10];
    char name[20];
    int amt;
    struct queue *next;
} *NODE;

NODE front = NULL;
NODE rear = NULL;

NODE getNode()
{
    NODE newNode;
    newNode=(NODE)malloc(sizeof(struct queue));
    if(newNode==NULL)
    {
        printf("Memory error\n");
        return NULL;
    }
    scanf("%s %s %d", newNode->name, newNode->type, &newNode->amt);
    newNode->next=NULL;
    return newNode;
}

void enqueue()
{
    NODE newnode = getNode();
    if(rear==NULL)
    {
        front=rear=newnode;
    }
    else
    {
        rear->next=newnode;
        rear=newnode;
    }
}

void displayAll()
{
    NODE cur = front;
    int flag = 0, count = 0;
    int s_amt = 0, l_amt = 0;
    if(front==NULL)
    {
        printf("Queue Empty\n");
        return;
    }
    printf("Short term Application details\n");
    while(cur!=NULL)
    {
        if(!(strcmp(cur->type,"short")) && cur->amt<=50000)
        {
            printf("%s %s %d\n", cur->name, cur->type, cur->amt);
            flag = 1;
            count++;
            s_amt += cur->amt;
        }
        cur = cur->next;
    }
    if(!flag)
        printf("Queue Empty\n");
    else
        printf("%d\n", s_amt);
    flag = 0;
    cur = front;
    printf("Long term Application details\n");
    while(cur!=NULL)
    {
        if(!(strcmp(cur->type,"long")) && cur->amt<=100000)
        {
            printf("%s %s %d\n", cur->name, cur->type, cur->amt);
            flag = 1;
            count++;
            l_amt += cur->amt;
        }
        cur = cur->next;
    }
    if(!flag)
        printf("Queue Empty\n");
    else
        printf("%d\n", l_amt);
    printf("%d\n", count);
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */   
    int n;
    scanf("%d", &n);
    for(int i=0; i<n; i++)
        enqueue();
    displayAll();
    return 0;
}
~~~
### 2] Venom 2
~~~#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct queue
{
    char name[20];
    int age;
    struct queue *next;
} *NODE, *NODE1;

NODE front = NULL;
NODE rear = NULL;

NODE1 f = NULL;
NODE1 r = NULL;

NODE getNode()
{
    NODE newNode;
    newNode=(NODE)malloc(sizeof(struct queue));
    if(newNode==NULL)
    {
        printf("Memory error\n");
        return NULL;
    }
    scanf("%s %d", newNode->name, &newNode->age);
    newNode->next=NULL;
    return newNode;
}

NODE1 getNode1(NODE cur)
{
    NODE1 n = (NODE1)malloc(sizeof(struct queue));
    if(n==NULL)
        return NULL;
    strcpy(n->name,cur->name);
    n->age = cur->age;
    n->next = NULL;
    return n;
}

void enqueue()
{
    NODE newnode = getNode();
    if(rear==NULL)
    {
        front=rear=newnode;
    }
    else
    {
        rear->next=newnode;
        rear=newnode;
    }
}

void enqueue1(NODE1 newnode)
{
    if(r==NULL)
    {
        f=r=newnode;
    }
    else
    {
        r->next=newnode;
        r=newnode;
    }
}

void display(int N, int k, char key[20])
{
    if(front==NULL)
    {
        printf("Queue empty\n");
        return;
    }
    int n = 0, sum1, sum2;
    NODE cur = front;
    NODE1 temp = NULL;
    while(cur!=NULL)
    {
        if(cur->age>=18 && cur->age<=25 && n<=k)
        {
            temp = getNode1(cur);
            enqueue1(temp);
            n++;
        }
        cur = cur->next;
    }
    sum1 = n*300;
    sum2 = (N-n)*300;
    temp = f;
    int i = 1;
    n=0;
    while(temp!=NULL)
    {
        printf("%s %d\n", temp->name, temp->age);
        if(!(strcmp(temp->name,key)))
            n = i;
        i++;
        temp = temp->next;
    }
    printf("%d\n", n);
    printf("%d\n", sum2);
    printf("%d\n", sum1);
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    int n, k;
    char key[20];
    scanf("%d %d", &n, &k);
    if(n==0)
    {
        printf("N should be greater than 0");
        return 0;
    }
    for(int i=0; i<n; i++)
        enqueue();
    scanf("%s", key);
    display(n,k,key);
    return 0;
}
~~~
### 3] Lifting of dumbels
~~~#include<stdlib.h>
#define MAX 20
typedef struct Q
{
  int rear;
  int front;
  int elements[MAX];
}Queue;

int full(Queue *m)
{
  if((m->rear+1)%MAX==m->front)
     return(1);
  return(0);
}

void enqueue(Queue *m)
{
  int x;
  scanf("%d",&x);
  if(m->rear==-1)
    m->rear=m->front=0;
  else
    m->rear=(m->rear+1)%MAX;
  m->elements[m->rear]=x;
}

void count(Queue *m,int k1,int k2)
{
  int i,count1=0,count2=0;
  for(i=m->front;i!=m->rear;i=(i+1)%MAX)
  {
    if(m->elements[i]%k1==0 && m->elements[i]>m->elements[i+1])
      count1=count1+m->elements[i];
    if(m->elements[i]%k2==0 && m->elements[i]>m->elements[i+1])
      count2=count2+m->elements[i];
  }
  if((m->elements[i]%k1==0) && (m->elements[i]>m->elements[m->front]))
    count1=count1+m->elements[i];
  if(m->elements[i]%k2==0 && m->elements[i]>m->elements[m->front])
    count2=count2+m->elements[i];
  printf("%d\n%d",count1,count2);
  if(count1>count2)
    printf("\nThe winner is King");
  if(count1<count2)
    printf("\nThe winner is Sultan");
}

int main()
{
  Queue q;
  q.front=-1;
  q.rear=-1;
  int N,M,k1,k2,i;
  scanf("%d%d",&N,&M);
  if(M<=1)
  {
    printf("Minimum number of players should be 2");
    exit(0);
  }
  scanf("%d%d",&k1,&k2);
  for(i=0;i<N;i++)
  {
    if(full(&q))
      printf("queue is full");
    else 
      enqueue(&q);
  }
  count(&q,k1,k2);
  return 0;
}
~~~
### 4] Round robin cpu schielding
~~~#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct process {
    int name;
    int time;
    struct process * next;
} * e;

e f=NULL;
e r=NULL;

void read()
{
    int n;
    scanf("%d",&n);
    for(int i=0;i<n;i++){
    e temp = (e)malloc(sizeof(struct process));
    
        scanf("%d%d",&temp->name,&temp->time);
        if(f==NULL){
            f=r=temp;
        }
        else{
            r->next = temp;
            r=temp;
        }
    }
    
}

void display(){
    int t,m;
    char T[5],M[5];
    scanf("%s%d%s%d",T,&t,M,&m);
    t=t*m;
    e cur=f;
    while(cur!=r->next){
        cur->time-=t;
        cur=cur->next;
    }

    int flag=0;
    cur=f;
    while(cur!=r->next)
    {
        if(cur->time>0){
            printf("%d %d\n",cur->name,cur->time);
            flag=1;
        }
        cur=cur->next;

    }
    if(flag==0)
        printf("Queue Empty\n");
    cur=f;
    flag=0;
    printf("Ready Queue\n");
    int a[50];
    int l=0;
    int cnt=0;
    while(cur!=r->next)
    {
        if(cur->time<=0){
            a[l]=cur->name;
            cnt++;
            l++;
            flag=1;
        }
        cur=cur->next;

    }
    if(flag==0)
        printf("Queue Empty");
    
    for(l=cnt-1;l>=0;l--){
        printf("%d 0\n",a[l]);
    }
}

int main(){
    read();
    display();
    return 0;
}
~~~
### 5] Mobile recharge application
~~~#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

typedef struct queue
{
    char type[10];
    long int num;
    int amt;
    struct queue *next;
} *NODE;

NODE front = NULL;
NODE rear = NULL;

NODE getNode()
{
    NODE newNode;
    newNode=(NODE)malloc(sizeof(struct queue));
    if(newNode==NULL)
    {
        printf("Memory error\n");
        return NULL;
    }
    scanf("%ld %d %s", &newNode->num, &newNode->amt, newNode->type);
    newNode->next=NULL;
    return newNode;
}

void enqueue()
{
    NODE newnode = getNode();
    if(rear==NULL)
    {
        front=rear=newnode;
    }
    else
    {
        rear->next=newnode;
        rear=newnode;
    }
}

void displayAll()
{
    NODE cur = front;
    int flag = 0;
    int s_amt = 0, l_amt = 0;
    if(front==NULL)
    {
        printf("Queue Empty\n");
        return;
    }
    printf("Postpaid Requests\n");
    while(cur!=NULL)
    {
        if(!(strcmp(cur->type,"postpaid")))
        {
            printf("%ld %d %s\n", cur->num, cur->amt, cur->type);
            flag = 1;
            s_amt += cur->amt;
        }
        cur = cur->next;
    }
    if(!flag)
        printf("Queue Empty\n");
    printf("%d\n", s_amt);
    flag = 0;
    cur = front;
    printf("Prepaid Requests\n");
    while(cur!=NULL)
    {
        if(!(strcmp(cur->type,"prepaid")))
        {
            printf("%ld %d %s\n", cur->num, cur->amt, cur->type);
            flag = 1;
            l_amt += cur->amt;
        }
        cur = cur->next;
    }
    if(!flag)
        printf("Queue Empty\n");
    printf("%d\n", l_amt);
}

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */
    int n;
    scanf("%d", &n);
    for(int i=0; i<n; i++)
        enqueue();
    displayAll();
    return 0;
}
~~~
[Queues_HR](https://www.hackerrank.com/ds-evaluation)