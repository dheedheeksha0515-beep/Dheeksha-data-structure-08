# Dheeksha-data-structure-08
#include <stdio.h>

int main(){
    int num[5]={170,45,75,90,802};
    int i,j,temp;

    for(i=0;i<4;i++){
        for(j=i+1;j<5;j++){
            if(num[i] > num[j]){
                temp=num[i];
                num[i]=num[j];
                num[j]=temp;
            }
        }
    }

    printf("Sorted Numbers:\n");
    for(i=0;i<5;i++)
        printf("%d ",num[i]);

    return 0;
}
Sorted Numbers:
45 75 90 170 802
