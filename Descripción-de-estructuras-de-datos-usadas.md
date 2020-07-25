## Estructura de dato árbol binario  
Árbol simple en donde se tiene la referencia principal a la raíz, esta a la vez es un nodo y cada nodo tiene una referencia para valores menores al propio y otro para mayores o iguales. Utilizamos compareTo implementado en los Strings de las clases usuarios, en su email para realizar esto. Cada nodo de igual forma contiene un objeto de tipo usuario llamado data donde almacena la información, en el programa se pueden insertar valores y buscar referencias.

## Estructura de dato árbol AVL    
Este árbol a diferencia del árbol binario no permite que se sobre cargue en una rama o nodo. Realiza rotaciones para mantener el árbol balanceado, las rotaciones pueden ser derecha-izquierda desde un nodo dado, izquierda-derecha, izquierda-izquierda o derecha-derecha. Auxiliarmente debe utilizar una función de factor de equilibrio.
Utilizamos el árbol AVL para almacenar información de las recetas.

## Estructura de dato árbol Splay  
Un Árbol Splay es un Árbol Binario que en cada acceso a sus datos, este gira para colocar como raíz el último dato accesado, es decir, en una búsqueda, el elemento a retornar queda como raíz. Lo mismo sucede en una inserción, pues el último elemento accesado es el insertado. Es importante considerar que en una eliminación, queda como raíz el elemento que estaba antes del que se elimina. El objetivo de cada giro es lograr que los datos más accesados queden lo más cerca posible de la raíz para lograr mejores tiempos de búsqueda.
Utilizamos un árbol Splay para guardar las empresas de la aplicación.

