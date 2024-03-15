Welcome to the coding wiki!
1. POSITIVE OR NEGATIVE NUMBER IN C
#include <stdio.h>
 
void main()
{
    int number;
 
    printf("Enter a number \n");
    scanf("%d", &number);
    if (number >= 0)
        printf("%d is a positive number \n", number);
    else
        printf("%d is a negative number \n", number);
}

2. C Program to Find Sum of Digits of a Number
#include <stdio.h>
 
int main(void)
{
    int num, sum = 0, rem;
    printf("Enter a number: ");
    scanf("%d", &num);

    while (num != 0)
    {
        rem = num % 10;
        sum = sum + rem;
        num = num / 10;
    }
    printf("Sum of digits of the number is %d", sum);
    return 0;
}

3. TO CHECK WHETHER THE NUMBER IS PRIME NUMBER OR NOT
#include <stdio.h>
#include <stdlib.h>
 
void main()
{
    int num, j, flag;
 
    printf("Enter a number: \n");
    scanf("%d", &num);
 
    if (num <= 1)
    {
        printf("%d is not a prime number \n", num);
        exit(1);
    }
    flag = 0;
    for (j = 2; j <= num / 2; j++)
    {
        if ((num % j) == 0)
        {
            flag = 1;
            break;
   }
    }
    if (flag == 0)
        printf("%d is a prime number \n", num);
     else
        printf("%d is not a prime number \n", num);
}

4.To check whether a given number is an Armstrong number or not. 
#include <stdio.h>
#include <math.h>
 
void main()
{
    int number, sum = 0, rem = 0, cube = 0, temp;
 
    printf ("Enter a number:");
    scanf("%d", &number);
    temp = number;
    while (number != 0)  
    {
        rem = number % 10;  
        cube = pow(rem, 3); 
        sum = sum + cube;
        number = number / 10; 
    }
    if (sum == temp)
        printf ("The given number is an Armstrong number");
    else
        printf ("The given number is not an Armstrong number");
}

5. C program that converts a given number of days into equivalent years, weeks, and days
#include <stdio.h>
 
void main()
{
    int ndays, year, week, days;
 
    printf("Enter the number of days\n");
    scanf("%d", &ndays);
    year = ndays / 365;
    week =(ndays % 365) / DAYSINWEEK;
    days =(ndays % 365) % DAYSINWEEK;
    printf ("%d is equivalent to %d years, %d weeks and %d daysn",
            ndays, year, week, days);
}

6. C program t0 check whether a given year is a leap year or not
#include<stdio.h>
void main()
{
    int year;
 
    printf("Enter a year \n");
    scanf("%d", &year);
    if ((year % 400) == 0)
        printf("%d is a leap year \n", year);
    else if ((year % 100) == 0)
        printf("%d is a not leap year \n", year);
    else if ((year % 4) == 0)
        printf("%d is a leap year \n", year);
    else
        printf("%d is not a leap year \n", year);
}

7. C program to calculate the electricity bill based on the number of units consumed
#include <stdio.h>
int electricity_bill(int units)
{
    if (units <= 50)
    {
        return units * 30;
    }
    else if (units <= 100)
    {
        return (50 * 30) + (units - 50) * 35;
    }
    else if (units <= 150)
    {
        return (50 * 30) + (50 * 35) + (units - 100) * 40;
    }
    else
    {
        return (50 * 30) + (50 * 35) + (50 * 40) + (units - 150) * 50;
  }
}
int main()
{
    int units;
    printf("Enter the units: ");    
    scanf("%d", &units);
    printf("The electricity bill is: %d\n", electricity_bill(units));
    return 0;
}

8.C program that generates and prints the first 'n' Fibonacci numbers, where 'n' is a value entered by the user
#include <stdio.h>
 
void main()
{
    int fib1 = 0, fib2 = 1, fib3, num, count = 0;
 
    printf("Enter the value of num \n");
    scanf("%d", &num);
    printf("First %d FIBONACCI numbers are ...\n", num);
    printf("%d\n", fib1);
    printf("%d\n", fib2);
    count = 2; 
    while (count < num)
    {
        fib3 = fib1 + fib2;
        count++;
        printf("%d\n", fib3);
        fib1 = fib2;
        fib2 = fib3;
   }
}

9.C program calculates the factorial of a given number entered by the user
#include <stdio.h>
void main()
{
    int fact = 1, n;
    printf("Enter the number: \n");
    scanf("%d", &n);
    if (n <= 0)
    fact = 1;
    else
    {
        for (int i = 1; i <= n; i++)
        {
            fact = fact * i;
        }
    }
    printf("Factorial of %d = %5d\n", n, fact);
}

10.C program that generates a diamond pattern made of asterisks 
#include <stdio.h>
 
int main()
{
    int number, i, k, count = 1;
 
    printf("Enter number of rows: \n");
    scanf("%d", &number);
    count = number - 1;
    for (k = 1; k <= number; k++)
    {
        for (i = 1; i <= count; i++)
            printf(" ");
        count--;
        for (i = 1; i <= 2 * k - 1; i++)
            printf("*");
        printf("\n");
     }
     count = 1;
     for (k = 1; k <= number - 1; k++)
     {
         for (i = 1; i <= count; i++)
             printf(" ");
         count++;
         for (i = 1 ; i <= 2 *(number - k)-  1; i++)
   printf("*");
         printf("\n");
      }
      return 0;
}

11.C program converts a binary number entered by the user into its equivalent decimal representation
#include <stdio.h>
 
void main()
{
    int  num, binary_val, decimal_val = 0, base = 1, rem;
 
    printf("Enter a binary number(1s and 0s) \n");
    scanf("%d", &num); 
    binary_val = num;
    while (num > 0)
    {
        rem = num % 10;
        decimal_val = decimal_val + rem * base;
        num = num / 10 ;
        base = base * 2;
    }
    printf("The Binary number is = %d \n", binary_val);
    printf("Its decimal equivalent is = %d \n", decimal_val);
}

12.C program is designed to convert a temperature value from Fahrenheit to Celsius
#include <stdio.h>
int main()
{
    double Fahrenheit, Celsius;
 
    printf ("Enter the Temperature in Fahrenheit: ");
    scanf ("%lf", & Fahrenheit);
 
    Celsius = (Fahrenheit - 32) * 5/9;
    printf ("The Temperature in Celsius is: %.2lf\n", Celsius);
    return 0;
}

13. C program converts a temperature value from Celsius to Fahrenheit
#include <stdio.h>
 
int main()
{
    double Fahrenheit;
    double Celsius;
 
    printf ("Enter the Temperature in Celsius: ");
    scanf ("%lf", &Celsius);
 
    Fahrenheit = (9 * Celsius) / 5 + 32;
 
    printf ("The Temperature in Fahrenheit is: %.2lf\n", Fahrenheit);
 
    return 0;
}

14. C program that demonstrates the usage of unions
#include <stdio.h>
 
void main()
{
    union sample
    {
        int   m;
        float n;
        char  ch;
    };
    union sample u;
 
    printf("The size of union = %d\n", sizeof(u));
    u.m = 25;
    printf("%d %f %c\n", u.m, u.n, u.ch);
    u.n = 0.2;
    printf("%d %f %c\n", u.m, u.n, u.ch);
    u.ch = 'p';
    printf("%d %f %c\n", u.m, u.n, u.ch);
}

15.C program that calculates the square root of a number entered by the user and then prints both the original number and its square root
#include <stdio.h>
int main()
{
    double n;
    printf("Enter number: ");
    scanf("%lf",&n);
    double square_root=sqrt(n);
    printf("Number is %0.2lf and its square root is: %0.2lf",n,sqrt(n));
 
    return 0;
}

16. C program calculates the simple interest and total amount based on the principal amount, rate of interest, and time provided by the user
#include<stdio.h>
int main()
{
    float principal, rate, time;
 
    printf("Enter the principal amount: ");
    scanf("%f",&principal);
    printf("Enter the rate of interest: ");
    scanf("%f",&rate);
    printf("Enter the time: ");
    scanf("%f",&time);
 
    float  simple_interest, amount;
    simple_interest = ((principal*rate*time)/100);
    amount = simple_interest + principal;
 
    printf("Simple Interest = %f \nAmount = %f",simple_interest, amount);
    return 0;
}

17. C program calculates the sum of an Arithmetic Progression series
#include <math.h>
 
int main()
{
     int a, d, n, i, tn;
     int sum = 0;
 
     printf("Enter the first term value of the A.P. series: ");
     scanf("%d", &a);
     printf("Enter the total numbers in the A.P. series: ");
     scanf("%d", &n);
     printf("Enter the common difference of A.P. series: ");
     scanf("%d", &d);
     sum = (n * (2 * a + (n - 1)* d ))/ 2;
     tn = a + (n - 1) * d;
     printf("Sum of the A.P series is: ");
     for (i = a; i <= tn; i = i + d )
     {
          if (i != tn)
               printf("%d + ", i);
          else
               printf("%d = %d ", i, sum);
     }
     return 0;
}

18.C program calculates the area of a triangle given the base and height entered by the user
#include <stdio.h>
void main()
{
    float base,height;
    printf("Enter Base and Height: ");
    scanf("%f %f",&base,&height);
    float area = (base * height) / 2;
    printf("Area of Triangle is %0.2f",area);
}

19.C program calculates the area of a trapezium 
#include <stdio.h>
 
int main()
{
    float a, b, h;
    float area;
 
    printf("Enter the value for two bases & height of the trapezium: \n");
    scanf("%f%f%f", &a, &b, &h);
    area = 0.5 * (a + b) * h ;
    printf("Area of the trapezium is: %.3f", area);
    return 0;
}

20.C program calculates the sum of all elements in an array using pointer
#include <stdio.h>
#include <malloc.h>
 
void main()
{
	int i, n, sum = 0;
	int *a;
 
     	printf("Enter the size of array A \n");
	scanf("%d", &n);
 
        a = (int *) malloc(n * sizeof(int));
 
        printf("Enter Elements of the List \n");
	for (i = 0; i < n; i++) 
        {
		scanf("%d", a + i);
	}

 
        for (i = 0; i < n; i++)
        {sum = sum + *(a + i); 
               
	}
 
        printf("Sum of all elements in array = %d\n", sum);
        return 0;
}

21. C Program to Swap Two Numbers
#include <stdio.h>
void swap(float *ptr1, float *ptr2)
{
    float temp;
    temp = *ptr1;
    *ptr1 = *ptr2;
    *ptr2 = temp;
}
 
int main(void)
{float m, n;
    printf("Enter the value of M (accepted decimal values): ");
    scanf("%f", &m);
    printf("Enter the value of N (accepted decimal values): ");
    scanf("%f", &n);   
    printf("Before swapping : M = %5.2f\tN = %5.2f\n", m, n);
    swap(&m, &n);
    printf("After swapping : M  = %5.2f\tN = %5.2f\n", m, n);
}

22.C Program to Find the Largest Number Among Three Numbers
#include <stdio.h>
 
int main()
{
    int a, b, c;
    printf("Enter three numbers: \na: ");
    scanf("%d", &a);
    printf("b: ");
    scanf("%d", &b);
    printf("c: ");
    scanf("%d", &c);
    if (a > b && a > c)
        printf("Biggest number is %d", a);
    if (b > a && b > c)
        printf("Biggest number is %d", b);
    if (c > a && c > b)
        printf("Biggest number is %d", c);
    return 0;
}

23.Sum of First N Natural Numbers in C
#include <stdio.h>
 
int main()
{
    int n;
    printf("Enter number:");
    scanf("%d",&n);
    int sum=0;
    for(int i=1;i<=n;i++)
    sum += i;
    printf("sum of first %d numbers is: %d",n,sum);
    return 0;
}

24.C Program to Add Two Numbers
 
#include <stdio.h>
 
int main()
{
    int a,b;
    printf("Enter Two Numbers: ");
    scanf("%d %d",&a,&b);
    int sum=a+b;
    printf("Sum of %d and %d is: %d ",a,b,sum);
 
    return 0;
}

25.C Program to Find Quotient and Remainder
#include <stdio.h>
 
int main()
{
    int a,b;
    printf("Enter Dividend: ");
    scanf("%d",&a);
    printf("Enter Divisor: ");
    scanf("%d",&b);
    int quotient = a/b;
    int remainder = a%b;
    printf("Quotient is : %d\nRemainder is: %d",quotient,remainder);
    return 0;
}

26.C Program to Find Square Root of a Number
#include <stdio.h>
int main()
{
    double n;
    printf("Enter number: ");
    scanf("%lf",&n);
    double square_root=sqrt(n);
    printf("Number is %0.2lf and its square root is: %0.2lf",n,sqrt(n));
    return 0;
}

27.C Program to Find Area of Rhombus
#include <stdio.h>
int main()
{
    float diagonal1, diagonal2;
    float area;
 
    printf("Enter diagonals of the given rhombus: \n ");
    scanf("%f%f", &diagonal1, &diagonal2);
    area = 0.5 * diagonal1 * diagonal2;
    printf("Area of rhombus is: %.3f \n", area);
    return 0;
}

28.C Program to Find the Number of Elements in an Array

    #include <stdio.h>
    #include <stdlib.h>
    #include <unistd.h>
 
    int main()
    {
        int array[] = {15, 50, 34, 20, 10, 79, 100};
        int n; 
        n = sizeof(array);
        printf("Size of the given array is %d\n", n/sizeof(int));
        return 0;
    }
29.C Program to Find Missing Numbers in Array
#include <stdio.h>
 
void main()
{
    int n, i, j, c, t, b;
 
    printf("Enter size of array : ");
    scanf("%d", &n);
    int array[n - 1];     /* array size-1 */
    printf("Enter elements into array : \n");
    for (i = 0; i < n - 1; i++)    
        scanf("%d", &array[i]);
    b = array[0];
    for (i = 1; i < n - 1; i++)
        b = b ^ array[i];
    for (i = 2, c = 1; i <= n; i++)
        c = c ^ i; 
    c = c ^ b;  
    printf("Missing element is : %d \n", c);
}

30.C program to Compare Two Strings
#include <stdio.h>
 
int main ()
{
	int count1 = 0, count2 = 0, flag = 0, i;
	char string1[30], string2[30];
 
	printf ("Enter the First string\n");
	gets (string1);
 
	printf ("Enter the Second string\n");
	gets (string2);
 
	while (string1[count1] != '\0')
		count1 ++;
 
	while (string2[count2] != '\0')
		count2 ++;
 
	i = 0;
 
	while (string1[i] == string2[i] && string1[i] != '\0')
       {
		i ++;
	}
 
	if (string1[i] > string2[i])
		printf ("First string is greater than Second string\n");
	else if (string1[i] < string2[i])
		printf("Second string is greater than First string\n");
	else
		printf ("Both strings are EQUAL\n");
 
	return 0;
}

31.Sum of Natural Numbers using Recursion in C
#include <stdio.h>
void display_sum(int);
 
int main()
{
    int num;
 
    printf("Enter the Nth number: ");
    scanf("%d", &num);
    display_sum(num);
    return 0;
}
 
void display_sum(int num)
{
    static int sum = 0;
 
    if (num == 0)
    {
        printf("Sum of first N numbers is %d\n", sum);
        return;
    }
    else
    {
        sum += num;
        display_sum(--num);
    }
}
