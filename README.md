# Waterpark-Entry-Bill
C program:
#include<stdio.h>
int main()
{
 
    printf("                        *JIGGLE PARK*");
    printf("\n =====================================================================");
   char name[30];
    printf("\nName:");
    scanf("%s",&name );

int Id;
    printf("\n\nId: ");
    scanf("%d",&Id);
    
int Telephone;

    printf ("\n\nTelephone:");
    scanf("%d",&Telephone);
    
    int Day,Month,Year;
    printf("\n\nDate(DD/MM/YYYY): ");
    scanf("%d/%d/%d",&Day,&Month,&Year);
    
    int age;
    printf("\n\n Enter your age:    "  );
    scanf("%d",&age);
     printf("\n =====================================================================");
if ( age <=18)

{
printf("\nYou are underage\nEntry fees=200");
}
else 
{
    printf("\nYou are an adult\nEntry fees=500\n");
}

return 0;
}
