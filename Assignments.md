## Assignment 1
###  All the 19 programs of the Assignment 1 have been uploaded to the following drive link :
[232_01fe20bec080_Assignment](https://drive.google.com/drive/folders/1fGeP26r-rUnotCZghWtO5iK8NsCNTna-)


***

## Assignment 2
### 1] Book details
~~~typedef struct book
{
    int isbn;
    char b_name[10], author[15];
    float price;
}b;

void read_book_details(b *a, int n)
{
    printf("Enter book name, author, ISBN no and price : \n");
    for(int i=0; i<n; i++)
        scanf("%s %s %d %f", (a+i)->b_name, (a+i)->author, &(a+i)->isbn, &(a+i)->price);
}

void display_details(b *a, int n)
{
    printf("\nISBN no.\tBook Name\tAuthor\tPrice\n");
    for(int i=0; i<n; i++)
        printf("%d\t\t%s\t\t%s\t%.2f\n", (a+i)->isbn, (a+i)->b_name, (a+i)->author, (a+i)->price);
}

void book_sort(b *a, int n)
{
    b temp;
    for(int i=0; i<n-1; i++)
    {
        for(int j=0; j<n-1-i; j++)
        {
            if((a+j)->isbn>(a+j+1)->isbn)
            {
                temp = *(a+j);
                *(a+j) = *(a+j+1);
                *(a+j+1) = temp;
            }
        }
    }
    printf("\nBooks have been successfully sorted.\n");
}

void book_search(b *a, int n)
{
    int key, flag = 0, i;
    printf("\nEnter the isbn number : ");
    scanf("%d", &key);
    for(i=0; i<n; i++)
    {
        if(key==(a+i)->isbn)
        {
            flag = 1;
            break;
        }
    }
    if(flag)
        printf("\nBook has been found.\n%d\t\t%s\t\t%s\t%f\n", (a+i)->isbn, (a+i)->b_name, (a+i)->author, (a+i)->price);
    else
        printf("\nBook was not found.\n");
}

void store_details(FILE *f, b *a, int n)
{
    printf("\nISBN no.\tBook Name\tAuthor\tPrice\n");
    for(int i=0; i<n; i++)
        fprintf(f, "%d\t\t%s\t\t%s\t%.2f\n", (a+i)->isbn, (a+i)->b_name, (a+i)->author, (a+i)->price);
    printf("\nData has been stored successfully.\n");
}

void main()
{
    int n;
    FILE *f;
    f = fopen("book.txt", "w");
    printf("Enter the no. of book : ");
    scanf("%d", &n);
    b *a = (b*)malloc(n*sizeof(b));
    read_book_details(a,n);
    display_details(a,n);
    book_sort(a,n);
    display_details(a,n);
    store_details(f, a, n);
    book_search(a,n);
    free(a);
}
~~~
### 2] ODI rank
~~~typedef struct cricket_player
{
  char player_name[20];
  char team_name[20];
  int odi_rank;
}P;

void read(P *p,int n)
{
    printf("Enter player details\n");
    for(int i=0;i<n;i++)
    {
        printf("\nEnter player name : ");
        scanf("%s",(p+i)->player_name );
        printf("Enter team name : ");
        scanf("%s",(p+i)->team_name);
        printf("Enter ODI rank : ");
        scanf("%d",&(p+i)->odi_rank);
    }
}

void display(P *p,int n)
{
    printf("\nPlayer Name\t\tTeam Name\t\tODI Rank\n");
    for(int i=0;i<n;i++)
    {
        printf("%s\t\t\t%s\t\t\t%d\n", (p+i)->player_name, (p+i)->team_name, (p+i)->odi_rank);
    }
}

void sort_by_rank(P *p,int n)
{
    P temp;
    for(int i=0; i<n-1; i++)
    {
        for(int j=0; j<n-i-1; j++)
        {
            if((p+j)->odi_rank>(p+j+1)->odi_rank)
            {
                temp = *(p+j);
                *(p+j) = *(p+j+1);
                *(p+j+1) = temp;
            }
        }
    }
}

void save_file(FILE *f, P *p, int n)
{
    fprintf(f, "Player Name\t\tTeam Name\t\tODI Rank\n");
    for(int i=0;i<n;i++)
    {
        fprintf(f, "%s\t\t%s\t\t%d\n", (p+i)->player_name, (p+i)->team_name, (p+i)->odi_rank);
    }
    printf("\nFile has been saved successfully.\n");
}

void main()
{
    int n;
    printf("Enter the number of players : ");
    scanf("%d",&n);
    P *p = (P*)malloc(n*sizeof(P));
    FILE *f;
    f = fopen("odi_rank.txt", "w");
    if(f==NULL)
    {
        exit(0);
    }
    read(p,n);
    display(p,n);
    sort_by_rank(p,n);
    printf("\nDetails of players sorted based on increasing order of their rank.\n");
    display(p,n);
    save_file(f, p, n);
    fclose(f);
}
~~~
### 3] Metro token
~~~#include<string.h>

typedef struct metro
{
    int token_no;
    char from[25], to[25];
    float amt;
}M;

void read(M *m1, int n)
{
    for(int i=0; i<n; i++)
    {
        (m1+i)->token_no = i+1;
        printf("Enter the details of the passenger %d :\n", i+1);
        printf("From : ");
        scanf(" %s", (m1+i)->from);
        printf("To : ");
        scanf(" %s", (m1+i)->to);
        printf("Price : ");
        scanf("%f", &(m1+i)->amt);
    }
}

void display(M *m1, int n)
{
    for(int i=0; i<n; i++)
    {
        printf("\nThe details of the passenger %d :\n", i+1);
        printf("Token Number : %d\nFrom : %s\nTo : %s\nPrice : %.2f\n", (m1+i)->token_no,(m1+i)->from, (m1+i)->to, (m1+i)->amt);
    }
}

void display_start(M m1[50], int n)
{
    char start[25];
    printf("\nEnter the starting point : ");
    scanf(" %s", start);
    for(int i=0; i<n; i++)
    {
        if(!(strcmp(start,m1[i].from)))
        {
           printf("Token Number : %d\nFrom : %s\nTo : %s\nPrice : %.2f\n", m1[i].token_no, m1[i].from, m1[i].to, m1[i].amt);
        }
    }
}

void display_end(M *m1, int n)
{
    char end[25];
    printf("\nEnter the ending point : ");
    scanf(" %s", end);
    for(int i=0; i<n; i++)
    {
        if(!(strcmp(end,m1[i].to)))
        {
           printf("Token Number : %d\nFrom : %s\nTo : %s\nPrice : %.2f\n", m1[i].token_no, m1[i].from, m1[i].to, m1[i].amt);
        }
    }
}

void main()
{
    int n;
    printf("Enter the number of tokens - ");
    scanf("%d", &n);
    M *m1 = (M*)malloc(n*sizeof(M));
    read(m1,n);
    display(m1,n);
    display_start(m1,n);
    display_end(m1,n);
    free(m1);
}
~~~
### 4]Movie details
~~~#include<string.h>

typedef struct movie
{
    char name[25], producer[25], director[25], production_house[25];
    int year;
}M;

void read(M *m, int n)
{
    for(int i=0; i<n; i++)
    {
        printf("\nEnter the details of movie %d :\n", i+1);
        printf("Movie Name : ");
        scanf(" %s",(m+i)->name);
        printf("Producer : ");
        scanf(" %s",(m+i)->producer);
        printf("Director : ");
        scanf(" %s",(m+i)->director);
        printf("Release Year : ");
        scanf("%d", &(m+i)->year);
        printf("Production House : ");
        scanf(" %s",(m+i)->production_house);
    }
}

void sort(M *m, int n)
{
    M temp;
    for(int i=0; i<n-1; i++)
    {
        for(int j=0; j<n-1-i; j++)
        {
            if((m+i)->year>(m+j)->year)
            {
               temp = *(m+j);
               *(m+j) = *(m+j+i);
               *(m+j+1) = temp;
            }
        }
    }

    for(int i=0; i<n; i++)
    {
        printf("\nMovie %d\n", i+1);
        printf("Movie Name : %s\nProducer : %s\nDirector : %s\nRelease Year : %d\nProduction House : %s\n", (m+i)->name, (m+i)->producer, (m+i)->director, (m+i)->year, (m+i)->production_house);
    }
}

void director(M *m, int n)
{
    char d[15];
    printf("\nEnter the Director's name : ");
    scanf(" %s", d);
    for(int i=0; i<n; i++)
    {
        if(!(strcmp(d,(m+i)->director)))
        {
            printf("Movie Name : %s\nProducer : %s\nDirector : %s\nRelease Year : %d\nProduction House : %s\n", (m+i)->name, (m+i)->producer, (m+i)->director, (m+i)->year, (m+i)->production_house);
        }
    }
}

void p_house(M *m, int n)
{
    char p[15];
    printf("\nEnter the Production House : ");
    scanf(" %s", p);
    for(int i=0; i<n; i++)
    {
        if(!(strcmp(p,(m+i)->production_house)))
        {
            printf("Movie Name : %s\nProducer : %s\nDirector : %s\nRelease Year : %d\nProduction House : %s\n", (m+i)->name, (m+i)->producer, (m+i)->director, (m+i)->year, (m+i)->production_house);
        }
    }
}

int main()
{
    int n;
    printf("Enter the number of movies - ");
    scanf("%d", &n);
    M *m = (M*)malloc(n*sizeof(M));
    read(m,n);
    sort(m,n);
    director(m,n);
    p_house(m,n);
    return 0;
}
~~~
