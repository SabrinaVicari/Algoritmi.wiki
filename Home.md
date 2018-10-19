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

Algoritmo ricorsivo basato sulla strategia Dividi et impera.
Il tempo impiegato è O(nlogn).
````
MergeSort(l,h){
 if(l<h){
   mid=(l+h)/2;
   MergeSort(l,mid); // impiega un tempo T(n/2)
   MergeSort(mid+1,h); // impiega un tempo T(n/2)
   Merge(l,mid,h); //impiega un tempo n
 }
}   
````
## QuickSort
Utilizzo l'algoritmo partition 
````
Partition(l,h){
 pivot=A[l];
 i=l;
 j=h;
 while(i<j){

 do{
   i++;
 }while(A[i]<= pivot);
 
 do{
   j--;
 }while(A[j]>pivot);
 
 if(i<j)
   swap(A[i],A[j]);
 }
 swap(A[l],A[j]);
 return j;
}
````
Il Quicksort impiega nel caso migliore e medio un tempo O(nlogn) mentre per il caso peggiore è O(n^2)
````
QuickSort(l,h){
 if(l<h){
 j= Partition(l,h);
 QuickSort(l,j);
 QuickSort(j+1,h);
 }
}
````
## Strassen's Algorithm
Moltiplicazione matriciale  
````
MM(A,B){
 N=a.rows
 sia C una matrice n x n
 if(n==1)
  C11= a11 * b11
 else suddividi
 }