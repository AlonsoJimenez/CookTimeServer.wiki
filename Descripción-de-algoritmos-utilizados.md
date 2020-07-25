## Algoritmo de ordenamiento Insertion Sort  
Insertion sort busca el punto donde la lista a ordenar no sigue el orden requerido, cuando llega ahí realiza swap hasta llegar al punto donde se ubique de manera ordenada.
En el programa utilizamos insertion sort para agregar las recetas dependiendo del valor numérico de esta que puede ser dificultad, calificación, o bien fecha de publicación.

## Algoritmo de ordenamiento Radix sort  
Radix sort en el programa ordena recetas dependiendo en su dificultad. Radix a diferencia de otros algoritmos no considera los valores numéricos como objetos atómicos, separa estos valores en listas dependiendo de la repetición de dígitos y las recoloca de nuevo en la lista. Para ello, Radix internamente hace uso de otro algoritmo de ordenamiento llamado Counting Sort, que es extremadamente eficiente ordenando números de un solo dígito, con el resultado del Counting Sort, Radix es capaz de en cada pasada ir ordenando los datos por cada uno de sus dígitos hasta llegar al mayor de ellos. 

## Algoritmo de ordenamiento Bubble Sort  
Bubble sort ordena con un programa sumamente simplificado en el que analiza cada casilla de la lista si esta en su posición rodeada por uno mayor y uno menos, sino cambia su posición por medio de swap hasta encontrar dicha posición, el algoritmo se repite hasta analizar cada valor.
En el programa Bubble sort ordena recetas en base a su fecha de publicación.

## Algoritmo de ordenamiento Quick sort  
El Quick sort utiliza un llamado pivote y compara extremos de este para saber si es necesario cambiar valores y referencias de estos extremos. Utiliza el pivote para recolocarlos, es decir compara los valores en base a este. Sigue con las siguientes referencias acercándose al pívot y en el momento que las referencias se crucen se llama recursivamente el algoritmo dividido por su propio pívot en dos.
Quick sort ordena en el programa recetas en base a su calificación utilizando el compareTo implementado en la clase String


