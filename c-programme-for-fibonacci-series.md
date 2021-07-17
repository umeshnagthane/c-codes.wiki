#include<stdio.h>
int main()
{
    int a=0,b=1,c,n,i,fib;
    printf("enter the number of terms in an fibonacci series:" );
    scanf("%d",&n);
    for(i=0;i<n;i++)
    {
    c=a+b;
    printf(" %d",c);
    a=b;
    b=c;
    }
    
    return 0;
}