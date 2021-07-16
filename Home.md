c code for finding lcm of two of two numbers:

#include <stdio.h>

int main()
{
int a,b,lcm;
printf("enter two numbers");
scanf("%d %d",&a,&b);

lcm=1;
while(1)
{
    if(lcm % a==0 && lcm % b==0)
 {
    printf("the lcm of %d and %d is %d",a,b,lcm);
    break;
 }

{
    ++lcm;
}
}
 return 0;
}
