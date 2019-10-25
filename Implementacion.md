# Descripción de Estructuras de Datos desarrolladas

# Descripción de algoritmos desarrollados
## QuickSort

> Algoritmo que busca crear una división en la lista, con el fin de poder hacer  el problema más pequeño.
En este proyecto se implementa un método de partición de lista, y luego se llama recursivamente, en la partición se llama a sus respectivos métodos para obtener los datos que se encuentran privados y asi poder compararlos.
Se tuvo que aplicar a datos de tipo String.

## BubbleSort
> Se aplica el un algoritmo burbuja simple sobre una lista de **int**, se van comparando los elementos e intercambiando sus posiciones si estas se encuentran erróneas.

## RadixSort
> Por medio del uso de este algoritmo se analiza cada uno de los dígitos, Toma el digito menos significante, obteniendo una lista de llaves del 0-9. Se hace un stack del conteo de estos números y se coloca en su debida posición, Luego cambia de digito y vuelve a realizar el proceso.

## Añadir archivos a libreria
> En primera instancia se usa un FileChooser para seleccionar el archivo que se desea añadir. Despues de saber que archivo desea añadir, lo mueve a una carpeta library que contendra todos los archivos de la libreria. Si el archivo a mover ya existe en la carpeta de la libreria, se actualiza el que ya se encuentra en esta. EL nombre del archivo se guarda en una lista enlazada "listaFiles" para saber quienes se encuentran en la libreria y en un archivo txt, que servira para almacenar la libreria y que esta aparezca cada vez que se inicie la aplicacion.
