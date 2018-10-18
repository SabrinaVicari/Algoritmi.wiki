# Algoritmi
## Merge
Dati due array ordinati A (di lunghezza m) e B (di lunghezza n) viene creato un terzo array C contenente i due array in ordine. 
Il tempo che occorre è O(m+n).
````
Merge(A,B,m,n){

i=0;
j=0;
k=0;

while(i<=m && j<=n){
 if(A[i]<B[J])
   C[k++]=A[i++];
 else
   C[k++]=B[j++];
}

for(;i<=m;i++)
 C[k++]=A[i];

for(;j<=n;j++)
 C[k++]=B[j];
}
````
**MergeSort**
