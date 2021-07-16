#include<stdlib.h>
int main()
{
int n;
printf("enter n");
scanf("%d",&n);
int sum=0;
while(n!=0)
{
{
    sum=sum+n%10;
}
n=n/10;
}
printf("the sum of digits in n is %d",sum);
return 0;
}
