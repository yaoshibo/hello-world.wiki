Welcome to the hello-world wiki!
#include<stdio.h>
#include<stdlib.h>
#include<math.h>
int main()
{
    int n,i,j,k;
    scanf("%d",&n);
    for(i=-(2*n-1);i<=2*n-1;i++){
        for(j=-(2*n-1);j<=2*n-1;j++){
            if(i==0&&j==0){
                putchar(' ');
            }
            else if(abs(i)%2!=0&&abs(j)<=abs(i)){
                putchar('@');
            }
            else if(abs(j)%2!=0&&abs(i)<=abs(j)){
                putchar('@');
            }
            else{
                putchar(' ');
            }
        }
        putchar('\n');
    }


    return 0;
}
 
