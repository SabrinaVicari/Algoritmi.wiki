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
# Hashing
Il tempo per cercare un elemento nella tavola hash è nel caso peggiore O(n) mentre nel caso medio O(1).
## Indirizzamento diretto
Funziona bene quando l'universo delle chiavi è molto piccolo, si utilizza una tavola a indirizzamento diretto(array) dove ogni posizione corrisponde a una chiave nell'universo U. Se l'universo delle chiavi è troppo grande memorizzare la tavola è impossibile (considerando la normale memoria di un calcolatore).
````
Direct_Address_Search(T,k){
return T[k]
}

Direct_Address_Insert(T,x){
T[x.key]=x;
}

Direct_Address_Delete(T,x){
T[x.key]=NULL;
}
````
## Tavole hash
Con l'hashing l'elemento è memorizzato nella cella h(k), viene utilizzata una funzione hash h per calcolare la cella dalla chiave k. La dimensione della tavola hash è più piccola di |U|, quindi il problema che si poneva prima con le tavole a indirizzamento diretto non è più presente. Il compito della funzione hash è di ridurre l'intervallo degli indici, quindi la dimensione dell'array. **Tuttavia può accadere che due chiavi vengano memorizzate nella stessa cella (COLLISIONE)**. Non è possibile evitare collisioni poichè U > m, per diminuire la probabilità che ci siano occorre usare una funzione apparentemente casuale.

### Risoluzione collisioni tramite CONCATENAMENTO
Tutti gli elementi associati a una stessa cella sono posti in una lista concatenata.
````
Chained_Hash_Insert(T,x){
inserisce x in testa alla lista T[h(x.key)] 
}

Chained_Hash_Search(T,k){
ricerca elemento con chiave k nella lista T[h(k)]
}

Chained_Hash_Delete(T,x){
cancella x dalla lista T[h(x.key)]
}
````
Nel caso peggiore la ricerca è uguale  a O(n). Supponiamo che **un elemento abbia la stessa probabilità di essere mandato in una qualsiasi delle m celle, indipendentemente dalla cella cui viene mandata qualsiasi altra chiave** questa ipotesi è detta **hashing uniforme semplice**.

## Funzioni hash
### Caratteristiche
Una buona funzione hashing soddisfa l'ipotesi dell'hashing uniforme semplice. La maggior parte delle funzioni hash suppone che l'universo delle chiavi sia l'insieme di numeri naturali, quindi se una chiave non è un numero naturale si trova un metodo per interpretarla come tale.
* **Metodo della Divisione** h(k) = k mod m, si prende il resto tra la chiave k e m la dimensione della tavola hash. Se utilizziamo questo metodo evitiamo valori come la potenza di 2.
* **Metodo della Moltiplicazione** h(k) = |m(k A mod 1)| dove k A mod 1 rappresenta kA - |kA|. In questo modo il valore di m non è critico come nel metodo della divisione. Scegliamo m come una potenza di 2, A è un valore simile a (rad5 - 1)/2.
* **Hashing Universale** viene scelta casualmente una funzione hash in una classe di funzioni, così facendo l'algoritmo può comportarsi diversamente ogni volta che viene eseguito anche con lo stesso input, questo garantisce buone prestazioni nel caso medio.
### Progettare una classe universale di funzioni hash

## Indirizzamento aperto
Tutti gli elementi vengono memorizzati nella tavola hash stessa, il vantaggio è il non utilizzo di puntatori, che libera parte della memoria consentendo la presenza di più celle, riducendo il numero di collisioni e accelerando le operazioni di ricerca.
````
Hash_insert(T,k){
i=0;
repeat;
 j=h(k,i);
 if(T[j]==NULL)
   T[j]=k;
   return j;
 else i=i+1
until i==m
error "overflow della tavola hash"
}

Hash_Search(T,k){
i=0;
repeat;
 j=h(k,i);
 if(T[j]==k)
   return j;
 i=i+1
until T[j]==NULL or i==m
return NULL;
}

````
Per la funzione di delete il problema è che non è possibile marcare la cella vuota con la costante NULL perchè visto che è vuota si potrebbe credere che dopo non sono presenti altre chiavi, una soluzione è registrarvi il valore speciale DELETED, lo svantaggio di questa è che il tempo di ricerca dipende anche da queste celle con all'interno DELETED.
La situazione ideale si chiama **hashing uniforme** (la chiave ha la stessa probabilità di avere come sequenza di ispezione una qualsiasi delle m permutazioni di 0...m-1)
### Tecniche per calcolare sequenze di ispezione richieste dall'indirizzamento aperto
* **Ispezione lineare**: h(k,i) = (h'(k)+ h*i) mod m. L'algoritmo procede cerca sempre di inserire nella cella libera successiva, se è occupata in quella dopo e così via. Facile da implementare, ma presenta un problema noto come **addensamento primario** ossia, si formano lunghe file di celle occupate che aumentano il tempo medio di ricerca.
* **Ispezione quadratica**: h(k,i) = (h'(k)+h*i^2) mod m. L'algoritmo inserisce ogni h * i^2 questo elimina il problema di addensamento primario. Si può generare **addensamento secondario**. Un altro problema è che la sequenza risultante non è una permutazione, si potrebbero visitare caselle già viste.
* **Doppio hashing** h(k,i)= (h1(k) + i * h2(k)) mod m. Ho due funzioni prima ispezione (h1) e offset delle ispezioni successive (h2), ci sono massimo m^2 ispezioni distinte. La permutazione è completa se h2(k) è primo con m.
````
int scan (item k, boolean insert){ //cerco k, insert-->considero se sto inserendo o no
 int c<-m; //serve per conservare posizione primo elemento deleted, metto m per indicare che non ce ne sono
 int i<-0; //indice di ispezione serve per DELETED ma anche per controllare di fare il ciclo max m volte
 int j<-H(k); //funzione
 while (K[j]!= k && K[j]!= NULL && i<m) do{ //Il ciclo continua finchè non trovo il valore cercato esco dal ciclo se ho trovato la chiave o trovato posizione NULL o DELETED
  if (K[j] = DELETED && c=m) then // se trovo valore DELETED e non ne avevo ancora trovati 
    c<-j; // la posizione è aggiornata al nuovo elemento DELETED trovato
  j<-(j+H'(k)) mod m; // calcolo prossima casella da guardare sommo continuamente H'(k)
  i<-i+1; //incremento indice di ispezione
 }
 if (insert && K[j] != k && c<m then) //Se devo inserire, non ho trovato la chiave, ma ho trovato valore DELETED metto in j la posizione c(dove ho DELETED) 
   j<-c;
 return j;
}

Item lookup(Item k){
 int i<-scan(k,false);// la scan mi ritorna la posizione della chiave
 if K[i] = k then //se la posizione contiene la chiave k
   return V[i]// ritorno chiave
 else
   return NULL
}

insert (item k, item v){
 int i<-scan(k, true);// la scan mi ritorna la posizione della chiave
 if K[i] = NULL || K[i] = DELETED || K[i]=k then // Se K[i] ha NULL DELETED o ho trovato la chiave che sto cercando
   K[i]<-k; //inserisco chiave in i
   V[i]<-v; //inserisco chiave in i
 else
   //errore tab hash piena
}

remove(item k){
 int i<-scan(k, false);
 if(K[i]=k) then
   K[i]<-DELETED
}
````

# Alberi
## DFS (visità in profondità)
Con stack, visita ricorsivamente ogni sottoalbero
````
dfs(tree t){
  //pre_order visit
  dfs(t.left())
  //in_order visit
  dfs(t.right())
  //post_order visit
}

int count(Tree t){
if (t==null)
   return 0;
else 
   int left =count(t.left());
   int right = count(t.right());
   return left+right+1;
}

int printExp(Tree t){
 if (t.left()==null && t.right()==null)
   print t.read()
 else
   print (
   printExp(t.left())
   print t.read()
   printExp(t.right())
   print )
}
````
## BFS (visità in ampiezza)
Con queue, visito ogni livello
````
bfs(tree t){
Queue q<--queue() //genero coda
q.enqueue(t) //inserisco radice
while (!(q.isempty())){// finchè coda non vuota
 tree u<--q.dequeue() // estraggo nodo da coda
 //visito per livelli nodo u
 print u
 u<--u.leftmostChild() //visito figli
 while u ! null {
   q.enqueue(u)
   u<--u.rightSibiling()
 }
}
}
````
 