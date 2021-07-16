#include<stdlib.h>
int main()
{
int n;
printf("enter n");
scanf("%d",&n);
int sum=0;
for(int i;i<=n;++i)
{
    sum+=i;
}
printf("the sum of digits in n is %d",sum);
return 0;
}
