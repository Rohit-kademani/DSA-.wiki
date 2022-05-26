### 1] Delete a node
~~~ * Complete the 'deleteNode' function below.
 *
 * The function is expected to return an INTEGER_SINGLY_LINKED_LIST.
 * The function accepts following parameters:
 *  1. INTEGER_SINGLY_LINKED_LIST llist
 *  2. INTEGER position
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

SinglyLinkedListNode* deleteNode(SinglyLinkedListNode* llist, int position)
{
    SinglyLinkedListNode* cur = llist;
    if(0==position)
    {
        cur = llist;
        llist = llist->next;
        free(cur);
        return llist;
    }
    SinglyLinkedListNode* prev = llist;
    int i=0, flag=0;
    while(cur != NULL)
    {
        if(i==position)
        {
            flag = 1;
            break;
        }
        prev = cur;
        cur = cur->next;
        i++;
    }
    if(flag)
    {
        prev->next = cur->next;
        free(cur);
    }
    return llist;
}
~~~
### 2] Delete duplicate-value nodes from a sorted linked list
~~~ * Complete the 'removeDuplicates' function below.
 *
 * The function is expected to return an INTEGER_SINGLY_LINKED_LIST.
 * The function accepts INTEGER_SINGLY_LINKED_LIST llist as parameter.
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

SinglyLinkedListNode* removeDuplicates(SinglyLinkedListNode* llist) 
{
    SinglyLinkedListNode* cur = llist;
    SinglyLinkedListNode* cur1;
    SinglyLinkedListNode* duplicate;
    while(cur!=NULL && cur->next!=NULL)
    {
        cur1 = cur;
        while(cur1->next != NULL)
        {
            if(cur->data == cur1->next->data)
            {
                duplicate = cur1->next;
                cur1->next = cur1->next->next;
                free(duplicate);
            }
            else
                cur1 = cur1->next;
        }
        cur = cur->next;
    }
    return llist;
}
~~~
### 3] Append and delete 
~~~#include <assert.h>
#include <ctype.h>
#include <limits.h>
#include <math.h>
#include <stdbool.h>
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

char* readline();
char* ltrim(char*);
char* rtrim(char*);

int parse_int(char*);

/*
 * Complete the 'appendAndDelete' function below.
 *
 * The function is expected to return a STRING.
 * The function accepts following parameters:
 *  1. STRING s
 *  2. STRING t
 *  3. INTEGER k
 */

/*
 * To return the string from the function, you should either do static allocation or dynamic allocation
 *
 * For example,
 * char* return_string_using_static_allocation() {
 *     static char s[] = "static allocation of string";
 *
 *     return s;
 * }
 *
 * char* return_string_using_dynamic_allocation() {
 *     char* s = malloc(100 * sizeof(char));
 *
 *     s = "dynamic allocation of string";
 *
 *     return s;
 * }
 *
 */
char* appendAndDelete(char* s, char* t, int k) 
{
    int i, j, x=0, n1 = strlen(s), n2 = strlen(t);
    if(n1>n2) 
        i=n1;
    else 
        i=n2;
    for(j=0; j<i; j++)
    {
       if(*(s+j)==*(t+j))
            x++;
        else
            break;
    }
    if(k>=n1+n2)
        return "Yes\n";
    if(k>=(n1+n2-2*x) && (k-(n1+n2-2*x))%2==0)
        return "Yes\n";
    return "No\n";
}

int main()
{
    FILE* fptr = fopen(getenv("OUTPUT_PATH"), "w");

    char* s = readline();

    char* t = readline();

    int k = parse_int(ltrim(rtrim(readline())));

    char* result = appendAndDelete(s, t, k);

    fprintf(fptr, "%s\n", result);

    fclose(fptr);

    return 0;
}

char* readline() {
    size_t alloc_length = 1024;
    size_t data_length = 0;

    char* data = malloc(alloc_length);

    while (true) {
        char* cursor = data + data_length;
        char* line = fgets(cursor, alloc_length - data_length, stdin);

        if (!line) {
            break;
        }

        data_length += strlen(cursor);

        if (data_length < alloc_length - 1 || data[data_length - 1] == '\n') {
            break;
        }

        alloc_length <<= 1;

        data = realloc(data, alloc_length);

        if (!data) {
            data = '\0';

            break;
        }
    }

    if (data[data_length - 1] == '\n') {
        data[data_length - 1] = '\0';

        data = realloc(data, data_length);

        if (!data) {
            data = '\0';
        }
    } else {
        data = realloc(data, data_length + 1);

        if (!data) {
            data = '\0';
        } else {
            data[data_length] = '\0';
        }
    }

    return data;
}

char* ltrim(char* str) {
    if (!str) {
        return '\0';
    }

    if (!*str) {
        return str;
    }

    while (*str != '\0' && isspace(*str)) {
        str++;
    }

    return str;
}

char* rtrim(char* str) {
    if (!str) {
        return '\0';
    }

    if (!*str) {
        return str;
    }

    char* end = str + strlen(str) - 1;

    while (end >= str && isspace(*end)) {
        end--;
    }

    *(end + 1) = '\0';

    return str;
}

int parse_int(char* str) {
    char* endptr;
    int value = strtol(str, &endptr, 10);

    if (endptr == str || *endptr != '\0') {
        exit(EXIT_FAILURE);
    }

    return value;
}
~~~
### 4] Reverse a linked lists 
~~~/*
 * Complete the 'reverse' function below.
 *
 * The function is expected to return an INTEGER_SINGLY_LINKED_LIST.
 * The function accepts INTEGER_SINGLY_LINKED_LIST llist as parameter.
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

SinglyLinkedListNode* reverse(SinglyLinkedListNode* llist) 
{
    if((llist == NULL)||(llist->next == NULL))
        return llist;
    else
    {
        SinglyLinkedListNode* prev = llist;
        SinglyLinkedListNode* cur = llist->next;
        llist->next = NULL;
        while(cur!=NULL)
        {
            SinglyLinkedListNode* next = cur->next;
            cur->next = prev;
            prev = cur;
            cur = next;
        }
        return prev;
    }
}
~~~
[Linked list_HR3](www.hackerrank.com/del-1647003535)