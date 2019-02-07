<kbd>
<img src="https://upload.wikimedia.org/wikipedia/commons/f/fe/Quicksort.gif" width="100%"/>
</kbd>
 

Los algoritmos de ordenamiento nos permite reorganizar información de una manera especial basándonos en un criterio de ordenamiento.

### ¿Por que ordenar datos?

- Es mucho mas eficiente trabajar con datos cuando la información esta ordenada.
- Reduce significativamente la complejidad de los problemas y es una técnica que reduce la complejidad de búsqueda.
 
### ¿Qué podemos ordenar?

Podemos ordenar cualquier dato que sea comparable, por ejemplo:

- Números
- Meses
- Nombres

### ¿Como ordenamos objetos?

Es decir como podemos libros, alumnos, ciudades, etc. Podemos ordenar cualquier cosa que tenga algún identificador o dato que sea comparable.

##  Selection Sort

Es un algoritmo de ordenamiento que requiere **O (n2)** operaciones para ordenar una lista de *N* elementos.

Su funcionamiento es el siguiente:
1.   Buscar el mínimo elemento de la lista
2.   Intercambiarlo con el primero
3.   Buscar el siguiente mínimo en el resto de la lista
3.  Intercambiarlo con el segundo

Y en general:

-   Buscar el mínimo elemento entre una posición  _i_  y el final de la lista
-   Intercambiar el mínimo con el elemento de la posición  _i_

**Complejidad computacional:**
<!---Cuadratica-->
+ Mejor caso : Ω (n2)
+ Promedio : O (n2)
+ Peor de los casos : O (n2)

>Es importante recordar que la notación, ya sea O, Ω o Θ, expresa el **crecimiento asintótico de una función**, no tiene nada que ver intrínsecamente con los algoritmos en sí mismo.

##  QuickSort

Es un algoritmo de clasificación eficiente  **O (N log N)** , que sirve como un método sistemático para colocar los elementos de una matriz en orden.

> La eficiencia algorítmica es una propiedad de un algoritmo que se relaciona con la cantidad de recursos computacionales utilizados por el algoritmo.
> 
> Los recursos computacionales más simples son el tiempo de cálculo , la cantidad de pasos necesarios para resolver un problema y el espacio de memoria

Su funcionamiento es el siguiente:

-   Elegir un elemento del arreglo de elementos a ordenar, al que llamaremos  **pivote**.
-   Resituar los demás elementos de la lista a cada lado del pivote, de manera que a un lado queden todos los menores que él, y al otro los mayores. Los elementos iguales al pivote pueden ser colocados tanto a su derecha como a su izquierda, dependiendo de la implementación deseada. En este momento, el pivote ocupa exactamente el lugar que le corresponderá en la lista ordenada.
-   La lista queda separada en dos sublistas, una formada por los elementos a la izquierda del pivote, y otra por los elementos a su derecha.
-   Repetir este proceso de forma recursiva para cada sublista mientras éstas contengan más de un elemento. Una vez terminado este proceso todos los elementos estarán ordenados.

**Complejidad computacional:**

+ Mejor caso : Ω(n log(n)) <!---Logaritmica-->
+ Promedio : Θ(n log(n)) <!---casi lineal -->
+ Peor de los casos : O(n^2) <!---cuadrática-->


##  Big O Complexity

<kbd>
<img src="https://he-s3.s3.amazonaws.com/media/uploads/ece920b.png" width="100%"/>
</kbd>
