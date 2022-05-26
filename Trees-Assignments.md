### 1] C Program to Find the Number of Nodes in a Binary Tree
~~~#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree insert(tree root, int value)
{
    tree temp = NULL;
    if(root==NULL)
    {
        temp = (tree)malloc(sizeof(struct binary_tree));
        temp->left = temp->right = NULL;
        temp->data = value;
        root = temp;
        return root;
    }
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
            root->right = insert(root->right, value);
    return root;
}

int left_height(tree root)
{
    int ht = 0;
    while(root)
    {
        ht++;
        root = root->left;
    }
    return ht;
}

int right_height(tree root)
{
    int ht = 0;
    while(root)
    {
        ht++;
        root = root->right;
    }
    return ht;
}

int no_of_nodes(tree root)
{
    if(root==NULL)
        return 0;
    int lh = left_height(root);
    int rh = right_height(root);
    if(rh==lh)
        return (1<<lh)-1;
    return (1 + no_of_nodes(root->left) + no_of_nodes(root->right));
}

void display_inorder(tree root)
{
    if(root==NULL)
        return;
    display_inorder(root->left);
    printf("%d\t",root->data);
    display_inorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d, n_nodes;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nIn Order Display\n");
    display_inorder(root);
    n_nodes = no_of_nodes(root);
    printf("\n\nTotal No. Of Nodes = %d\n", n_nodes);
    return 0;
}
~~~
### 2]C Program to Find the Sum of All Nodes in a Binary Tree
~~~#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree insert(tree root, int value)
{
    tree temp = NULL;
    if(root==NULL)
    {
        temp = (tree)malloc(sizeof(struct binary_tree));
        temp->left = temp->right = NULL;
        temp->data = value;
        root = temp;
        return root;
    }
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
            root->right = insert(root->right, value);
    return root;
}

int sum_of_nodes(tree root)
{
    if (root == NULL)
        return 0;
    return (root->data + sum_of_nodes(root->left) + sum_of_nodes(root->right));
}

void display_inorder(tree root)
{
    if(root==NULL)
        return;
    display_inorder(root->left);
    printf("%d\t",root->data);
    display_inorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d, sum;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nIn Order Display\n");
    display_inorder(root);
    sum = sum_of_nodes(root);
    printf("\n\nSum Of all nodes = %d\n", sum);
    return 0;
}
~~~
### 3] C Program to Print Height and Depth of given Binary Tree
~~~#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree insert(tree root, int value)
{
    tree temp = NULL;
    if(root==NULL)
    {
        temp = (tree)malloc(sizeof(struct binary_tree));
        temp->left = temp->right = NULL;
        temp->data = value;
        root = temp;
        return root;
    }
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
            root->right = insert(root->right, value);
    return root;
}

int maxDepth(tree node) //Height of the tree is equal to max depth of the tree.
{
    if (node == NULL)
        return -1;
    else {
        // compute the depth of each subtree
        int lDepth = maxDepth(node->left);
        int rDepth = maxDepth(node->right);
        // use the larger one
        if (lDepth > rDepth)
            return (lDepth + 1);
        else
            return (rDepth + 1);
    }
}

void display_inorder(tree root)
{
    if(root==NULL)
        return;
    display_inorder(root->left);
    printf("%d\t",root->data);
    display_inorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d, h;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nIn Order Display\n");
    display_inorder(root);
    h = maxDepth(root);
    printf("\n\nHeight & Max Depth of the tree = %d\n", h);
    return 0;
}
~~~
### 4] C Program to Construct a Balanced Binary Tree using Sorted Array
~~~#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree newnode(int value)
{
    tree temp = (tree)malloc(sizeof(struct binary_tree));
    temp->left = temp->right = NULL;
    temp->data = value;
    return temp;
}

tree sortedArraytoBST(int arr[], int start, int end)
{
    if(start>end)
        return NULL;
    int mid = (start+end)/2;
    tree root = newnode(arr[mid]);
    root->left = sortedArraytoBST(arr,start,mid-1);
    root->right = sortedArraytoBST(arr,mid+1,end);
    return root;
}

void display_preorder(tree root)
{
    if(root==NULL)
        return;
    printf("%d\t", root->data);
    display_preorder(root->left);
    display_preorder(root->right);
}

int main()
{
    tree root = NULL;
    int n;
    int arr[10];
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    printf("Enter sorted array : ");
    for(int i=0; i<n; i++)
    {
        scanf("%d", &arr[i]);
    }
    root = sortedArraytoBST(arr,0,n-1);
    printf("\nPre Order Display\n");
    display_preorder(root);
    return 0;
}
~~~
### 5]C Program to Convert Binary Tree to Binary Search Tree
~~~#include <stdlib.h>

typedef struct node
{
    int info;
    struct node* left, *right;
}*tree;

int data[100];
int i = 0;

tree createnode(int key)
{
    tree newnode = (tree)malloc(sizeof(struct node));
    newnode->info = key;
    newnode->left = NULL;
    newnode->right = NULL;
    return(newnode);
}

int count(tree n)
{
    int c = 1;
    if (n == NULL)
        return 0;
    else
    {
        c += count(n->left);
        c += count(n->right);
        return c;
    }
}

//Copies the nodes of Binary Tree in an array

void binarytoarray(tree root, int data[], int *ptr)
{
    if(root != NULL)
    {
    binarytoarray(root->left, data, ptr);
    data[*ptr] = root->info;
    (*ptr)++;
    binarytoarray(root->right, data, ptr);
    }
}

 // Copies the element of array to bst

void arraytobst(int *arr, tree root, int *index)
{
    if(root != NULL)
    {
        arraytobst(arr, root->left, index);
        root->info = arr[i++];
        arraytobst(arr, root->right, index);
    }
}

int compare(const void *a, const void *b)
{
    return *(int*)a-*(int*)b;
}

void inorder(struct node *root)
{
    if(root !=NULL)
    {
        inorder(root->left);
        printf("%d\t",root->info);
        inorder(root->right);
    }
}

 //Converts binary tree to bst

void binary_to_bst(tree root)
{
    int n, i;
    if (root == NULL)
        return;
    n = count(root);
    i = 0;
    binarytoarray(root, data, &i);
    qsort(&data, n, sizeof(data[0]), compare);
    i = 0;
    arraytobst(data, root, &i);
}

int main()
{
    int flag = 0;
    tree newnode = createnode(25);
    newnode->left = createnode(27);
    newnode->right = createnode(19);
    newnode->left->left = createnode(17);
    newnode->left->right = createnode(91);
    newnode->right->left = createnode(13);
    newnode->right->right = createnode(55);
    printf("Inorder traversal of Input Binary Tree is\n");
    inorder(newnode);
    binary_to_bst(newnode);
    printf("\nInorder traversal of the converted Binary Search Tree is\n");
    inorder(newnode);
    return 0;
}
~~~
### 6] C Program to Search for a Particular Value in a Binary Tree
~~~#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree insert(tree root, int value)
{
    tree temp = NULL;
    if(root==NULL)
    {
        temp = (tree)malloc(sizeof(struct binary_tree));
        temp->left = temp->right = NULL;
        temp->data = value;
        root = temp;
        return root;
    }
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
            root->right = insert(root->right, value);
    return root;
}

void search(tree root, int value)
{
    if(root==NULL)
        return;
    if(value==root->data)
        printf("The node with data = %d was found.", root->data);
    else if(value<root->data)
            search(root->left, value);
    else if(value>root->data)
            search(root->right, value);
}

void display_inorder(tree root)
{
    if(root==NULL)
        return;
    display_inorder(root->left);
    printf("%d\t",root->data);
    display_inorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\n\nIn Order Display\n");
    display_inorder(root);
    printf("\n\nEnter the search element : ");
    scanf("%d", &d);
    search(root,d);
    return 0;
}
~~~
### 7]C Program to Perform Insertion in a BST
~~~#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree insert(tree root, int value)
{
    tree temp = NULL;
    if(root==NULL)
    {
        temp = (tree)malloc(sizeof(struct binary_tree));
        temp->left = temp->right = NULL;
        temp->data = value;
        root = temp;
        return root;
    }
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
            root->right = insert(root->right, value);
    return root;
}

void search(tree root, int value)
{
    if(root==NULL)
        return;
    if(value==root->data)
        printf("The node with data = %d was found.", root->data);
    else if(value<root->data)
            search(root->left, value);
    else if(value>root->data)
            search(root->right, value);
}

void display_inorder(tree root)
{
    if(root==NULL)
        return;
    display_inorder(root->left);
    printf("%d\t",root->data);
    display_inorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nInsertion Successful.\n");
    return 0;
}
~~~
### 8]C Program to Perform Deletion in a BST
~~~#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree insert(tree root, int value)
{
    tree temp = NULL;
    if(root==NULL)
    {
        temp = (tree)malloc(sizeof(struct binary_tree));
        temp->left = temp->right = NULL;
        temp->data = value;
        root = temp;
        return root;
    }
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
            root->right = insert(root->right, value);
    return root;
}

void search(tree root, int value)
{
    if(root==NULL)
        return;
    if(value==root->data)
        printf("The node with data = %d was found.", root->data);
    else if(value<root->data)
            search(root->left, value);
    else if(value>root->data)
            search(root->right, value);
}

void display_inorder(tree root)
{
    if(root==NULL)
        return;
    display_inorder(root->left);
    printf("%d\t",root->data);
    display_inorder(root->right);
}

void display_preorder(tree root)
{
    if(root==NULL)
        return;
    printf("%d\t", root->data);
    display_preorder(root->left);
    display_preorder(root->right);
}

void display_postorder(tree root)
{
    if(root==NULL)
        return;
    display_postorder(root->left);
    display_postorder(root->right);
    printf("%d\t", root->data);
}

void delete_tree(tree root)
{
    if(root!=NULL)
    {
        delete_tree(root->left);
        delete_tree(root->right);
        free(root);
    }
}

int main()
{
    tree root = NULL;
    int n, d;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\n\nIn Order Display\n");
    display_inorder(root);
    delete_tree(root);
    printf("\nDeletion Successful.");
    return 0;
}
~~~
### 9]C Program to Search for an Element in a Binary Search Tree
### 10]C Program to Perform Search in a BST
### 11] C Program to Search an Element in a Tree Recursively
~~~#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree insert(tree root, int value)
{
    tree temp = NULL;
    if(root==NULL)
    {
        temp = (tree)malloc(sizeof(struct binary_tree));
        temp->left = temp->right = NULL;
        temp->data = value;
        root = temp;
        return root;
    }
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
            root->right = insert(root->right, value);
    return root;
}

void search(tree root, int value)
{
    if(root==NULL)
        return;
    if(value==root->data)
        printf("The node with data = %d was found.", root->data);
    else if(value<root->data)
            search(root->left, value);
    else if(value>root->data)
            search(root->right, value);
}

void display_inorder(tree root)
{
    if(root==NULL)
        return;
    display_inorder(root->left);
    printf("%d\t",root->data);
    display_inorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\n\nIn Order Display\n");
    display_inorder(root);
    printf("\n\nEnter the search element : ");
    scanf("%d", &d);
    search(root,d);
    return 0;
}
~~~
### 12] C Program To Find the Smallest and Largest Elements in the Binary Search Tree
~~~#include<stdio.h>
#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree insert(tree root, int value)
{
    tree temp = NULL;
    if(root==NULL)
    {
        temp = (tree)malloc(sizeof(struct binary_tree));
        temp->left = temp->right = NULL;
        temp->data = value;
        root = temp;
        return root;
    }
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
            root->right = insert(root->right, value);
    return root;
}

int smallestValue(tree root)
{
    tree cur = root;
    while(cur->left != NULL)
        cur = cur->left;
    return (cur->data);
}

int largestValue(tree root)
{
    tree cur = root;
    while(cur->right != NULL)
        cur = cur->right;
    return (cur->data);
}

void display_inorder(tree root)
{
    if(root==NULL)
        return;
    display_inorder(root->left);
    printf("%d\t",root->data);
    display_inorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d, s, l;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nIn Order Display\n");
    display_inorder(root);
    s = smallestValue(root);
    l = largestValue(root);
    printf("\n\nSmallest = %d\nLargest = %d\n", s, l);
    return 0;
}
~~~
### 13] C Program to Check whether a Tree is a Binary Search Tree
~~~#include <stdlib.h>

typedef struct node
{
    int data;
    struct node* left, *right;
}*tree;

tree createnode(int key)
{
    tree newnode = (tree)malloc(sizeof(struct node));
    newnode->data = key;
    newnode->left = NULL;
    newnode->right = NULL;
    return(newnode);
}

void inorder(struct node *root)
{
    if(root !=NULL)
    {
        inorder(root->left);
        printf("%d\t",root->data);
        inorder(root->right);
    }
}

int isBST(tree root)
{
    if(root==NULL)
        return 1;
    if(root->left != NULL && root->left->data > root->data)
        return 0;
    if(root->right != NULL && root->right->data < root->data)
        return 0;
    if(!isBST(root->left) || !isBST(root->right))
        return 0;
    return 1;
}

int main()
{
    int flag = 0;
    tree newnode = createnode(25);
    newnode->left = createnode(27);
    newnode->right = createnode(19);
    newnode->left->left = createnode(17);
    newnode->left->right = createnode(91);
    newnode->right->left = createnode(13);
    newnode->right->right = createnode(55);
    printf("Inorder traversal of Input Binary Tree is\n");
    inorder(newnode);
    flag = isBST(newnode);
    if(flag)
        printf("\nTree is a BST.");
    else
        printf("\nTree is not a BST.");
    return 0;
}
~~~
### 14] C Program to Perform Left Rotation on a Binary Search Tree
~~~#include<stdio.h>
#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    int height;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree insert(tree root, int value)
{
    tree temp = NULL;
    if(root==NULL)
    {
        temp = (tree)malloc(sizeof(struct binary_tree));
        temp->left = temp->right = NULL;
        temp->data = value;
        root = temp;
        return root;
    }
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
            root->right = insert(root->right, value);
    return root;
}

int height(tree node)
{
    if(node==NULL)
        return 0;
    return 1+max(height(node->left), height(node->right));
}

int max(int a, int b)
{
    return(a > b)? a : b;
}

tree leftRotate(tree x)
{
    tree y = x->right;
    tree z = y->left;
    if(y==NULL || z==NULL)
        return x;
    y->left = x;
    x->right = z;
    x->height = height(x);
    y->height = height(y);
    return y;
}

void display_preorder(tree root)
{
    if(root==NULL)
        return;
    printf("%d\t", root->data);
    display_preorder(root->left);
    display_preorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nPre Order Display\n");
    display_preorder(root);
    root = leftRotate(root);
    printf("\nPre Order Display after Left Rotation\n");
    display_preorder(root);
    return 0;
}
~~~
### 15]C Program to Perform Right Rotation on a Binary Search Tree
~~~#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    int height;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree insert(tree root, int value)
{
    tree temp = NULL;
    if(root==NULL)
    {
        temp = (tree)malloc(sizeof(struct binary_tree));
        temp->left = temp->right = NULL;
        temp->data = value;
        root = temp;
        return root;
    }
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
            root->right = insert(root->right, value);
    return root;
}

int height(tree node)
{
    if(node==NULL)
        return 0;
    return 1+max(height(node->left), height(node->right));
}

int max(int a, int b)
{
    return(a > b)? a : b;
}

tree rightRotate(tree x)
{
    tree y = x->left;
    tree z = y->right;
    if(y==NULL || z==NULL)
        return x;
    y->right = x;
    x->left = z;
    x->height = height(x);
    y->height = height(y);
    return y;
}

void display_preorder(tree root)
{
    if(root==NULL)
        return;
    printf("%d\t", root->data);
    display_preorder(root->left);
    display_preorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nPre Order Display\n");
    display_preorder(root);
    root = rightRotate(root);
    printf("\nPre Order Display after Right Rotation\n");
    display_preorder(root);
    return 0;
}
~~~
### 16] C Program to find the Lowest Common Ancestor of a given Binary Search Tree
~~~#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree insert(tree root, int value)
{
    tree temp = NULL;
    if(root==NULL)
    {
        temp = (tree)malloc(sizeof(struct binary_tree));
        temp->left = temp->right = NULL;
        temp->data = value;
        root = temp;
        return root;
    }
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
            root->right = insert(root->right, value);
    return root;
}

tree lca(tree root, int n1, int n2)
{
    if(root==NULL)
        return NULL;
    if(root->data > n1 && root->data > n2)
        return lca(root->left, n1, n2);
    if(root->data < n1 && root->data < n2)
        return lca(root->right, n1, n2);
    return root;
}

void display_preorder(tree root)
{
    if(root==NULL)
        return;
    printf("%d\t", root->data);
    display_preorder(root->left);
    display_preorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d, n1, n2;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nPre Order Display\n");
    display_preorder(root);
    printf("\nEnter two value of n1 & n2 : ");
    scanf("%d %d", &n1, &n2);
    tree t = lca(root,n1,n2);
    printf("LCA of %d & %d is %d",n1,n2,t->data);
    return 0;
}
~~~
### 17] C Program to Implement AVL Tree
~~~ #include<stdlib.h>

typedef struct avl_tree
{
    int data;
    int height;
    struct avl_tree *left;
    struct avl_tree *right;
}*tree;

int height(tree node)
{
    if(node==NULL)
        return 0;
    return 1+max(height(node->left), height(node->right));
}

int max(int a, int b)
{
    return(a > b)? a : b;
}

int getBalanceFactor(tree n)
{
    if(n==NULL)
        return 0;
    return (height(n->left) - height(n->right));
}

tree leftRotate(tree x)
{
    tree y = x->right;
    tree z = y->left;
    y->left = x;
    x->right = z;
    x->height = height(x);
    y->height = height(y);
    return y;
}

tree rightRotate(tree x)
{
    tree y = x->left;
    tree z = y->right;
    y->right = x;
    x->left = z;
    x->height = height(x);
    y->height = height(y);
    return y;
}

tree newnode(int value)
{
    tree node = (tree)malloc(sizeof(struct avl_tree));
    node->data = value;
    node->height = 0;
    node->left = node->right = NULL;
    return node;
}

tree insert(tree root, int value)
{
    tree node = newnode(value);
    if(root==NULL)
        return node;
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
        root->right = insert(root->right, value);
    else
        return root;

    root->height = height(root);
    int bFactor = getBalanceFactor(root);

    if(bFactor>1 && value<root->left->data)
        return rightRotate(root);
    if(bFactor<-1 && value>root->right->data)
        return leftRotate(root);
    if(bFactor>1 && value>root->left->data)
    {
        root->left = leftRotate(root->left);
        return rightRotate(root);
    }
    if(bFactor<-1 && value<root->right->data)
    {
        root->right = rightRotate(root->right);
        return leftRotate(root);
    }
    return root;
}

void display_inorder(tree root)
{
    if(root==NULL)
        return;
    display_inorder(root->left);
    printf("%d\t",root->data);
    display_inorder(root->right);
}

void display_preorder(tree root)
{
    if(root==NULL)
        return;
    printf("%d\t", root->data);
    display_preorder(root->left);
    display_preorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nPre Order Display\n");
    display_preorder(root);
    printf("\n\nIn Order Display\n");
    display_inorder(root);
    return 0;
}
~~~
### 18] C Program to Check if a Given Binary Tree is an AVL Tree or Not
~~~#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree insert(tree root, int value)
{
    tree temp = NULL;
    if(root==NULL)
    {
        temp = (tree)malloc(sizeof(struct binary_tree));
        temp->left = temp->right = NULL;
        temp->data = value;
        root = temp;
        return root;
    }
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
            root->right = insert(root->right, value);
    return root;
}

int isAVL(tree ptr)
{
        int h_l, h_r, diff;
        if(ptr == NULL)
                return 1;
        h_l = height(ptr->left);
        h_r = height(ptr->right);
        diff = h_l>h_r ? h_l-h_r : h_r-h_l;
        if( diff<=1 &&  isAVL(ptr->left) && isAVL(ptr->right) )
                return 1;
        return 0;
}

int height(tree ptr)
{
        int h_left, h_right;

        if (ptr == NULL) /*Base Case*/
                return 0;

        h_left =  height(ptr->left);
        h_right = height(ptr->right);

        if (h_left > h_right)
                return 1 + h_left;
        else
                return 1 + h_right;
}

void display_preorder(tree root)
{
    if(root==NULL)
        return;
    printf("%d\t", root->data);
    display_preorder(root->left);
    display_preorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d, flag = 0;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nPre Order Display\n");
    display_preorder(root);
    flag = isAVL(root);
    if(flag)
        printf("\n\nAVL\n");
    else
        printf("\n\nNot AVL\n");
    return 0;
}
~~~
###19] C Program to Count Number of Leaf Nodes in a Tree
~~~#include<stdlib.h>

typedef struct binary_tree
{
    int data;
    struct binary_tree *left;
    struct binary_tree *right;
} *tree;

tree insert(tree root, int value)
{
    tree temp = NULL;
    if(root==NULL)
    {
        temp = (tree)malloc(sizeof(struct binary_tree));
        temp->left = temp->right = NULL;
        temp->data = value;
        root = temp;
        return root;
    }
    if(value<root->data)
        root->left = insert(root->left, value);
    else if(value>root->data)
            root->right = insert(root->right, value);
    return root;
}

int getLeafCount(tree node)
{
  if(node == NULL)
    return 0;
  if(node->left == NULL && node->right==NULL)
    return 1;
  else
    return (getLeafCount(node->left)+ getLeafCount(node->right));
}

void display_preorder(tree root)
{
    if(root==NULL)
        return;
    printf("%d\t", root->data);
    display_preorder(root->left);
    display_preorder(root->right);
}

int main()
{
    tree root = NULL;
    int n, d;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
    printf("\nPre Order Display\n");
    display_preorder(root);
    d = getLeafCount(root);
    printf("\n\nLeaf Count = %d\n", d);
    return 0;
}
~~~




