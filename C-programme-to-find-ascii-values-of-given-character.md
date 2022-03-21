#include <stdio.h>

int main()
{
    char ch;
    printf("enter ch:");
    scanf("%c",&ch);
    if(ch>=65 && ch<=90 || ch>=97 && ch<=122)
    
    {
        printf("the ascii values of character is:%d",ch);
    }
    else
    {
        printf("the character is not alphabet");
    }

    return 0;
}