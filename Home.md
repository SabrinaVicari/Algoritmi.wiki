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
 else suddividi A B C 
  C11= MM(A11,B11)+ MM(A12,B21);
  C12= MM(A11,B12)+ MM(A12,B22);
  C21= MM(A21,B11)+ MM(A22,B21);
  C22= MM(A21,B12)+ MM(A22,B22);
return C
 }
````
## Counting Sort
A è l'array di input quello da ordinare, B quello di output che sarà ordinato, C è l'array medio che serve per ordinare A. k è uguale al numero massimo presente nell'array A. Impiega un tempo O(n)
````
CountingSort(A,B,k){
 //Sia C[0..k] un nuovo array
 for(i=0 to k)
   C[i]=0;
 for(j=1 to A.length)
   C[A[j]]=C[A[j]]+1
   //Ora C[i] contiene il numero di elementi uguali a i
  for(i=1 to k)
    C[i]=C[i]+C[i-1];
    //C[i] contiene il numero di elementi minori o uguali a i
  for(j=A.length)downto 1
    B[C[A[j]]]=A[j];
    C[A[j]]=C[A[j]]-1;
}
````
## Radix Sort
Per ordinare le schede perforate. Vengono ordinate secondo la cifra meno significativa, combinate in un unico mazzo.
````
Radix_Sort(A,d)
for i=1 to d
 //usa ordinamento stabile per ordinare array A sulla cifra i

````
## BucketSort
Tempo di esecuzione medio O(n), è un algoritmo veloce perchè fa un'ipotesi sull'input 
````
BucketSort(A){
 //sia B[0...n-1] un nuovo array
 n=A.length
 for(i=0 to n-1)
   //crea una lista vuota B[i]
 for(i=1 to n)
   //inserisce A[i] nella lista B[nA[i]]
 for(i=0 to n-1)
   //ordina la lista B[i] con insertion_sort
 //concatena ordinatamente le liste B[0],B[1],...,B[n-1]
}
````
# Greedy Method
Esiste una sola soluzione ottimale per un problema, se input è fattibile viene incluso nella soluzione
````
Greedy(a,n){
 for i=1 to n do{
  x=Select(a);
  Fattibile(x) then
   Soluzione=Soluzione + x;
  }
}
````
# Heap
Un heap può essere min-heap o max-heap. La proprietà del min-heap è che la radice contiene il valore minore, nel max-heap il valore di un nodo è al massimo il valore di suo padre. 
## Max_Heapify
Si assume che A[i] possa essere più piccolo dei suoi figli violando la proprietà del max_heap, con questo algoritmo la proprietà viene rispettata. Il tempo di esecuzione è O(lgn).
````
Max_Heapify(A,i){
 l=Left(i);
 r=right(i);
 if (l<=A.heap_size && A[l]>A[i])
  massimo=l;
 else 
  massimo=i;
 if (r<=A.heap_size && A[r]>A[massimo])
  massimo=r;
 if (massimo=!i)
  scambia(A[i],A[massimo]);
  Max_Heapify(A.massimo);
{
````
## Costruire un heap
Utilizzo Max_Heapify per convertire array A[1...n] con A.length in max_heap. Il tempo di esecuzione è O(nlogn). 
````
Build_Max_Heap(A){
 A.heap_size=A.length;
 for i=[A.length/2] down to 1
  Max_Heapify(A,i);
}
````
## HeapSort
Il tempo di esecuzione è O(nlogn).
````
HeapSort(A){
 Build_Max_Heap(A)
 for i=A.length down to 2{
   scambia(A[1], A[i]);
   A.heapsize=A.heapsize-1;//cancello dall'heap ultimo elemento
   Max_Heapify(A,1);
 }
}
````
## Maximum
Restituisce elemento con chiave più grande.
````
Maximum(S){
 return A[i];
}
````
## Extract_Max
Rimuove e restituisce l'elemento di S con chiave più alta. Il tempo di esecuzione è O(lgn).
````
Extract_Max(S){
 if (A.heap_size<1)
  errore
 max=A[1];
 A[1]=A[A.heap_size];
 A.heap_size=A.heap_size-1;
 Max_Heapify(A,1);
 return max;
}
````
## Heap_Increase_Key
Aumenta il valore della chiave dell'elemento x a un nuovo valore k che si suppone sia almeno grande quanto il valore corrente della chiave di x. Il tempo di esecuzione è O(lgn).
````
Heap_Increase_Key(A,i,key){
 if(key<A[i])
  errore
 A[i]=key
 while(i>1 && A[Parent(i)]<A[i])
  scambia (A[i],A[Parent(i)])
  i=Parent(i);
}
````
