# binary-search
#include <stdio.h>
int main(){
    
    
    int a[100],key,n,mid,low,high,i,j,temp,count=0;
    printf("enter number of elements you want ");
    scanf("%d",&n);
    printf("enter the data");
    for(i=0;i<n;i++){
        scanf("%d",&a[i]);
    }
    
    for(i=0;i<n;i++){
        for(j=i+1;j<n;j++){
            if(a[i]>a[j])
                {
                    temp=a[i];
                    a[i]=a[j];
                    a[j]=temp;
                }
            
        }
    }
    printf("sorted array :");
    printf("\n");
    for(i=0;i<n;i++){
        printf("%d ",a[i]);
    }printf("\n");
    printf("enter the element you want to search");
    scanf(" %d",&key);
        low=a[0];
    high=a[n-1];
    mid=low+(high-low)/2;
    if(key<a[mid]){
        for(i=low;i<=mid;i++){
            if(key==a[i])
            count++;
        }
        if(count>0)
        printf("\nyes it is present");
        else
        printf("sorry");
    }
    else if(key>a[mid]){
        for(i=mid;i<=high;i++){
            if(key==a[i])
            count++;
        }
        if(count>0)
         printf("\nyes it is present");
         else
         printf("sorry");
    }
    else 
    printf("\nyes it is present");
        return 0;
}
