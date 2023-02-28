Welcome to the Sandiya-S---Aashik wiki!

1. C program : program to demonstrate the use of operators
2. Same program but by using functions for each operation (must get input from user and return the answers)


Program 1:
#include <stdio.h>
int main()
{
    int a,b;
    int* ptr;
    scanf("%d %d",&a,&b);
    ptr=&b;
    printf(" Unary Operators:\nMinus operator: %d\npost and pre increment=%d & %d\npost decrement and pre decrement=%d & %d\n",-(a),b++,++a,b--,--a);
    if(!(a<b))
    printf("Not operator\n");
    printf("Address of b:%p\nsize of operator:%ld\n",ptr,sizeof(b));
    printf("Binary Operators:\n");
    if(a==b)
    printf("Equal to operator\n");
    else if(a!=b)
    printf("Not Equal to operator\n");
    if(a>=b)
    printf("Greater than or equal to operator\n");
    if(a<=b)
    printf("Less than or equal to operator\n");
    printf("Logical operator:\nAnd operator:%d\nOr operator:%d\n",(a||b),(a&&b));
    printf("Arithmetic operators:\nSum:%d\n Diff: %d\n Product:%d\n Div: %d\n",a+b,a-b,a*b,a/b);
    printf("Ternary operator:\n");
    (a>=b) ? printf("%d\n",a+b):printf("%d\n",a-b);
    return 0;
}
    
    
    

Program 2:

#include <stdio.h>

int unary(int a,int b)
{
    int* ptr;
    ptr=&b;
    printf(" Unary Operators:\nMinus operator: %d\npost and pre increment=%d & %d\npost decrement and pre decrement=%d & %d\n",-(a),b++,++a,b--,--a);
    if(!(a<b))
    printf("Not operator\n");
    printf("Address of b:%p\nsize of operator:%ld\n",ptr,sizeof(b));
    return 0;
}
int binary(int a,int b)
{
    printf("Binary Operators:\n");
    if(a==b)
    printf("Equal to operator\n");
    else if(a!=b)
    printf("Not Equal to operator\n");
    if(a>=b)
    printf("Greater than or equal to operator\n");
    if(a<=b)
    printf("Less than or equal to operator\n");
    printf("Logical operator:\nAnd operator:%d\nOr operator:%d\n",(a||b),(a&&b));
    printf("Arithmetic operators:\nSum:%d\n Diff: %d\n Product:%d\n Div: %d\n",a+b,a-b,a*b,a/b);
    return 0;
}
int ternary(int a, int b)
{
    printf("Ternary operator:\n");
    (a>=b) ? printf("%d\n",a+b):printf("%d\n",a-b);
    return 0;
}
int main()
{
    int n,m;
    printf("Enter integers:\n");
    scanf("%d %d",&n,&m);
    unary(n,m);
    binary(n,m);
    ternary(n,m);
    return 0;
}
    

