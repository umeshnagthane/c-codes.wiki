#include<stdio.h>
int main()
{
    int year;
    printf("enter year");
    scanf("%d",&year);
    
    if (year%4==0 && year!=2000)
    {
        printf("year is leap year");
    
    }
    else if(year==2000)
    {
        printf("year is neither leap year it is exception");
    }
    
    else
    {
        printf("the year is not leap year");
        
    }
    return 0;
}