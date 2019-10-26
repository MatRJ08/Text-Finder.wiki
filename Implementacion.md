# Descripción de Estructuras de Datos desarrolladas

## Árbol binario de búsqueda

> Estructura de datos que permite almacenar nodos, los cuales tendrán referencia a dos hijos, uno izquierdo y uno derecho, siendo mediante una condición de menor o mayor establecida, el hijo izquierdo menor que el nodo y el hijo derecho mayor que el nodo, y posee un nodo que hace referencia al primer nodo de la lista(root). En los nodos de este árbol se guardan cada palabra de los documentos leídos, el nombre del documento del que provienen las palabras, la cantidad de veces que se repite y un arreglo con los indices de cada una de las repeticiones.

## Lista enlazada

> Estructura de datos que permite almacenar nodos, los cuales tendrán referencia a un nodo siguiente, y posee un nodo que hace referencia al primer nodo de la lista(head). Esta lista almacena tipo object y es utilizada en muchas ocaciones llegando a guardar, listas, arboles, enteros, labels, entre otros.

## Nodo (Abstracto)

> Estructura de datos que puede almacenar dato tipo object, esto le permite almacenar cualquier tipo de dato. 

## Nodo tipo lista (Clase hija de Nodo)

> Estructura de datos que permite referenciar a un nodo siguiente a este. Ademas se le puede asignar un "name" que servirá para designarle un nombre al dato guardado. Esto se agrega ya que para funcionalidad del programa a estos nodos pueden almacenar arboles binarios de búsqueda. Es el componente de las listas enlazadas.

## Nodo tipo árbol (Clase hija de Nodo)

> Estructura de datos que permite referenciar a un nodo hijo a la izquierda y otro a la derecha. Es el componente del árbol binario de búsqueda.

## Word

> Estructura de datos que almacena una palabra, el nombre del documento del que proviene la palabra, la cantidad de veces que se repite y un arreglo con los indices de cada una de las repeticiones. Es el componente de los nodos tipo árbol.

# Descripción de algoritmos desarrollados
## QuickSort

> Algoritmo que busca crear una división en la lista, con el fin de poder hacer  el problema más pequeño.
En este proyecto se implementa un método de partición de lista, y luego se llama recursivamente, en la partición se llama a sus respectivos métodos para obtener los datos que se encuentran privados y asi poder compararlos.
Se tuvo que aplicar a datos de tipo String.

## BubbleSort
> Se aplica el un algoritmo burbuja simple sobre una lista de **int**, se van comparando los elementos e intercambiando sus posiciones si estas se encuentran erróneas.

## RadixSort
> Por medio del uso de este algoritmo se analiza cada uno de los dígitos, Toma el digito menos significante, obteniendo una lista de llaves del 0-9. Se hace un stack del conteo de estos números y se coloca en su debida posición, Luego cambia de digito y vuelve a realizar el proceso.

## Añadir archivos a librería
> En primera instancia se usa un FileChooser para seleccionar el archivo que se desea añadir. Después de saber que archivo desea añadir, lo mueve a una carpeta library que contendrá todos los archivos de la librería. Si el archivo a mover ya existe en la carpeta de la librería, se actualiza el que ya se encuentra en esta. EL nombre del archivo se guarda en una lista enlazada "listaFiles" para saber quienes se encuentran en la librería y en un archivo txt, que servirá para almacenar la librería y que esta aparezca cada vez que se inicie la aplicación.

## Parser

> Este al ser invocado obtiene el nombre del archivo que se desea parsear. Al obtener la extencion busca que lector de archivos debe utilizar. Al leer el archivo lo divide por lineas de texto, luego separa cada linea en palabras, para poder guardar cada una en el árbol binario de búsqueda en forma de Word (estructura de datos mencionada arriba).

## Buscar palabras
> Este recorre una lista de arboles donde se encuentran todos los archivos parseados. Este recorre cada uno de los arboles, rigiéndose de que si la palabra buscada es mayor al nodo que esta visitando (con la condición de estar ordenado alfabéticamente, siendo "a" el menor y "z" el mayor) debe ir a la derecho, de lo contrario debe ir a la izquierda. Cuando encuentra la palabra obtiene el "name" del árbol y los indices en los cuales se encuentra. Estos datos obtenidos son almacenados en listas enlazadas para poder hacer referencia sobre ellos mas tarde. Cuando en el textFile del buscador hay una frase y no una palabra este divide el texto en palabras y hace una búsqueda individual.

## Buscar Frases
> Al iniciar este algoritmo separa el texto a buscar en palabras para poder buscarlas individualmente.Despues de tener cada palabra, recorre una lista de arboles donde se encuentran todos los archivos parseados. Este recorre cada uno de los arboles, rigiéndose de que si la palabra buscada es mayor al nodo que esta visitando (con la condición de estar ordenado alfabéticamente, siendo "a" el menor y "z" el mayor) debe ir a la derecho, de lo contrario debe ir a la izquierda. Al encontrar la palabra obtiene una lista todos los indices donde esta se encuentra y la almacena como nodo de otra lista. Cuando encontró todas las palabra, procede a verificar que estén juntas, para hacer esto utiliza la lista de las listas que contiene los indices donde se encuentran las palabras. Este verifica que para cada indice de la primera lista, se encuentren los indices siguientes que le deben corresponder a cada lista, esto mediante la siguiente condición, la segunda debe contener el indice+1, la tercera debe contener el indice+2 y así sucesivamente. Si el algoritmo no encuentra alguna de las palabras, deja de buscar sobre ese archivo y pasa al siguiente.

## Eliminar archivos

> Para poder eliminar un archivo completamente del programa este ejecuta un delete en dos listas que hacen referencia a los archivos y elimina el archivo "físico" mediante un comando de Windows.


