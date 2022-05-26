## Different Types Of Insertion for Binary Search Tree
### 1] Typedef pointer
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
    printf("\nPre Order Display\n");
    display_preorder(root);
    printf("\n\nIn Order Display\n");
    display_inorder(root);
    printf("\n\nPost Order Display\n");
    display_postorder(root);
    printf("\n\nEnter the search element : ");
    scanf("%d", &d);
    search(root,d);
    delete_tree(root);
    return 0;
}
~~~
### Single pointer
~~~#include <stdlib.h>

struct node {
  int key;
  struct node *left, *right;
};

struct node *newNode(int item)
{
  struct node *temp = (struct node *)malloc(sizeof(struct node));
  temp->key = item;
  temp->left = temp->right = NULL;
  return temp;
}

void inorder(struct node *root)
{
    if(root != NULL)
    {
      inorder(root->left);
      printf("%d -> ", root->key);
      inorder(root->right);
    }
}

struct node *insert(struct node *node, int key)
{
  if (node == NULL)
    return newNode(key);
  if (key < node->key)
    node->left = insert(node->left, key);
  else
    node->right = insert(node->right, key);
  return node;
}

struct node *minValueNode(struct node *node)
{
  struct node *current = node;
  while (current && current->left != NULL)
    current = current->left;
  return current;
}

struct node *deleteNode(struct node *root, int key)
{
  if (root == NULL)
    return root;
  if (key < root->key)
    root->left = deleteNode(root->left, key);
  else if (key > root->key)
    root->right = deleteNode(root->right, key);
  else
  {
    if (root->left == NULL)
    {
      struct node *temp = root->right;
      free(root);
      return temp;
    }
    else if (root->right == NULL)
    {
      struct node *temp = root->left;
      free(root);
      return temp;
    }
    struct node *temp = minValueNode(root->right);
    root->key = temp->key;
    root->right = deleteNode(root->right, temp->key);
  }
  return root;
}


int main() {
  struct node *root = NULL;
  int n, d;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        root = insert(root,d);
    }
  printf("Inorder traversal: ");
  inorder(root);
  printf("\nAfter deleting 10\n");
  root = deleteNode(root, d);
  printf("Inorder traversal: ");
  inorder(root);
}
~~~
### 3] Double pointer
~~~#include<stdlib.h>
#include<stdio.h>

struct bin_tree {
int data;
struct bin_tree * right, * left;
};
typedef struct bin_tree node;

void insert(node ** tree, int val)
{
    node *temp = NULL;
    if(!(*tree))
    {
        temp = (node *)malloc(sizeof(node));
        temp->left = temp->right = NULL;
        temp->data = val;
        *tree = temp;
        return;
    }
    if(val < (*tree)->data)
        insert(&(*tree)->left, val);
    else if(val > (*tree)->data)
        insert(&(*tree)->right, val);
}

void print_preorder(node * tree)
{
    if (tree)
    {
        printf("%d ",tree->data);
        print_preorder(tree->left);
        print_preorder(tree->right);
    }

}

void print_inorder(node * tree)
{
    if (tree)
    {
        print_inorder(tree->left);
        printf("%d ",tree->data);
        print_inorder(tree->right);
    }
}

void print_postorder(node * tree)
{
    if (tree)
    {
        print_postorder(tree->left);
        print_postorder(tree->right);
        printf("%d ",tree->data);
    }
}

void deltree(node * tree)
{
    if (tree)
    {
        deltree(tree->left);
        deltree(tree->right);
        free(tree);
    }
}

node* search(node ** tree, int val)
{
    if(!(*tree))
    {
        return NULL;
    }
    if(val < (*tree)->data)
        search(&((*tree)->left), val);
    else if(val > (*tree)->data)
        search(&((*tree)->right), val);
    else if(val == (*tree)->data)
    {
        return *tree;
    }
}

void main()
{
    node *root;
    node *tmp;
    //int i;

    root = NULL;
    int n, d;
    printf("Enter the number of ele : ");
    scanf("%d",&n);
    for(int i=0; i<n; i++)
    {
        scanf("%d", &d);
        insert(&root,d);
    }

    printf("\nPre Order Display\n");
    print_preorder(root);

    printf("\n\nIn Order Display\n");
    print_inorder(root);

    printf("\n\nPost Order Display\n");
    print_postorder(root);

    printf("\n\nEnter the search element : ");
    scanf("%d", &d);
    tmp = search(&root, d);
    if (tmp)
    {
        printf("Searched node=%d\n", tmp->data);
    }
    else
    {
        printf("Elment Not found in tree.\n");
    }
    deltree(root);
}
~~~
