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

<!---Cuadratica-->
+ Mejor caso : Ω (n2)
+ Promedio : O (n2)
+ Peor de los casos : O (n2)

>Es importante recordar que la notación, ya sea O, Ω o Θ, expresa el **crecimiento asintótico de una función**, no tiene nada que ver intrínsecamente con los algoritmos en sí mismo.

```https://www.youtube-nocookie.com/embed/tIYMCYooo3c```

##  QuickSort

<iframe width="560" height="315" src="https://www.youtube-nocookie.com/embed/tIYMCYooo3c" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>


Es un algoritmo de ordenamiento que requiere **O(n^2)** operaciones para ordenar una lista de *N* elementos.

Su funcionamiento es el siguiente:
1.   Buscar el mínimo elemento de la lista
2.  Intercambiarlo con el primero
3.   Buscar el siguiente mínimo en el resto de la lista
4.  Intercambiarlo con el segundo

Y en general:

-   Buscar el mínimo elemento entre una posición  _i_  y el final de la lista
-   Intercambiar el mínimo con el elemento de la posición  _i_

**Complejidad computacional:**

+ Mejor caso : Ω(n log(n)) <!---Logaritmica-->
+ Promedio : Θ(n log(n)) <!---casi lineal -->
+ Peor de los casos : O(n^2) <!---cuadrática-->


##  Big O Complexity

<kbd>
<img src="https://he-s3.s3.amazonaws.com/media/uploads/ece920b.png" width="100%"/>
</kbd>
