# Backtracking

# Pathfinding

# Genetic Algorithm
El algoritmo genetico es un tipo de algoritmo que simula la seleccion natural. En este se crea un algoritmo que va creando soluciones y clasificandoslas respecto a que tan buenas soluciones son. Cada grupo de soluciones es una generacion, y cada generacion dependera de la informacion de la generacion anterior. Cada Solucion en una generacion es conocida como individuo y la representacion de sus genes dentro de los sistemas informaticos se da por medio de bit, donde cada bit representa la aparicion de un gen especifico.
## Creacion de genes (Filas)
Dentro de Genetic Puzzle los individuos representan las posibles soluciones que tiene el ordenamiento. El ordenamiento de las sub imagenes se realizara por filas, por lo que cada Individuo tendra una cantidad de genes equivalente a la cantidad de filas en las que se dividio la imagen y cada gen sera compuesto por una representacion de filas*columnas, donde se pondran con un 1, representando que esta presente esa sub imagen en esa fila hasta un maximo segun la cantidad de columnas en que se subidividio la imagen.
La creacion de Filas se ejemplefica en la siguiente imagen:
[[https://github.com/LuisDiego1010/Proyecto_II_DII_Lets_Play-/blob/main/Wiki/Creacion%20aleatoria%20de%20una%20fila.png]]
En esta se crea un gen aleatorio. Para ello se detecta si donde quiere ubicar un 1 se halla un cero y se ubica por medio de operaciones de bit wise.
## Creacion de un individuo
El proceso de creacion de Filas se repite para todas las filas del individuo con expecion de la ultima. La ultima fila de todos los individuos tiene solo una posibilidad de exisitr sin que repita una subimagen ya que todas las otras posiciones en el genoma ya han sido tomadas. Esto se realiza por medio de un complemento. como ejemplo podemos considerar el algoritmo tal que:
[[https://github.com/LuisDiego1010/Proyecto_II_DII_Lets_Play-/blob/main/Wiki/Creacion%20de%20un%20individuo.png]]
En este codigo se crean todas las filas de un individuo de la primera generacion, por lo que es posible que se repitan genes en algunas filas. El lado del cliente tiene una correcion para que aunque se presenten repeticiones del gen se consideren la ultima representacion.
Para la creacion de la fila final se hace la creacion de una fila por herencia de una doble inversion del genotypo, lo que significa que la fila final adquerira los genes de los padres, los cuales además tienen los genes que le hacen falta al individuo.
 
