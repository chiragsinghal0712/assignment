# assignment


#include <stdio.h>
int main() 
{
    int number, reversed;
    printf("Enter a 3-digit number: ");
    scanf("%d", &number);
    int hundreds = number / 100;
    int tens = (number / 10) % 10;
    int units = number % 10;
    reversed = (units * 100) + (tens * 10) + hundreds;
    printf("Reversed number: %d\n", reversed);
    return 0;
}
