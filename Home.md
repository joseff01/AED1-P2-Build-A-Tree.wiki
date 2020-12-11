# Proyecto#2 
Ingeniería en Computadores

CE-1103: Algoritmos y Estructuras de Datos

Profesor: Jose Isaac Ramirez

Integrantes:

Jose Antonio Retana Corrales 2020144743

Mariana Navarro Jiménez 2020103902

Ignacio Vargas Campos

Marcelo Truque Montero 202426017

Grupo: 2

11 Diciembre 2020

## Descripción del problema

Se debe  desarrollar un juego al estilo de Super Smash Bros que tendrá una modalidad 4v4. Cada jugador tiene un puntaje y un árbol asociado a sí mismo, para ganar puntos se deben completar los retos estipulados por el juego, los cuales tratan de construir un árbol de un tipo y altura establecido por el reto. El jugador cuenta con tiempo limitado para completar el reto, y en caso de que no se cumpla con el objetico, gana los puntos el jugador que haya estado más cerca de ello. El juego tiene dos cronómetros, uno mide el tiempo restante para completar el reto en pantalla, y el otro muestra el tiempo restante para la finalización del juego, una vez terminado este último tiempo, se hace un conteo de la cantidad de puntos para determinar un ganador. Existen cuatro posibles árboles que pueden construitir: 

1. Binary Search Tree (BST)
2. AVL Tree
3. Splay Tree
4. B Tree

Los nodos de cada árbol caerán de manera aleatoria por el mapa y además cuentan con una forma geométrica en específico para cada árbol. Si se recoge una forma geométrica que no corresponde con el tipo de árbol, este se reiniciará automáticamente. Además los jugadores tendrán a su disposición pequeños poderes que caerán, igual que los nodos, aleatoriamente sobre el mapa. Estos poderes consisten en:
1. Shield: Es un escudo
2. Force push: Permite empujar a un contrincante con fuerza hasta cierta distancia
3. Air-Jump: Si el jugador cae por el precipicio y activa este poder, puede saltar muy alto desde el aire y salvarse de la caída

## Diagrama de Clases

## Descripción de las estructuras de datos desarrolladas

### Árbol Binario de Búsqueda
El árbol binario de búsqueda es una estructura de datos jerárquica que contempla una relación binaria de mayor menor para cada nodo. Cada nodo tendrá un hijo izquierdo que corresponderá a otros nodos con valores menores a sí y uno derecho que tendrá valores mayores a sí. Un nodo puede no tener ningún nodo adscrito, o solo uno de los dos. Todo árbol binario de búsqueda cuenta con una raíz la cuál es el punto más alto y además el punto de acceso al árbol. En este caso contará con una función que resetea al árbol. Eñ árbol binario de búsqueda cuenta con una eficiencia de O(n) para el peor de los casos y de O(log(n)) en promedio
### Árbol AVL
El árbol AVL es una estructura jerárquica similar al Árbol binario de búsqueda, sin embargo esta estructura se asegura de estar balanceada con cada inserción, y contrario al BSTree las alturas de los nodos del AVL se inicializan con una altura 1.El auto-ordenamiento de este árbol se da gracias a la diferencia entre las alturas de los nodos hijos, la cuál debe de estar entre -1,0,1. Si es mayor se deben de efectuar rotaciones sobre el árbol que lo balanceen. Por ello entre sus métodos, aparte de la inserción, se encuentran los métodos de rotación de nodos. Además, al igual que el árbol binario contará con un método reset que se encargará de borrar el árbol por completo. A diferencia del BSTree su eficiencia será O(log(n)) tanto en el pero de sus casos como en el promedio.

### Árbol Splay
El árbol Splay cumple con algunas de las características del árbol AVL. Su principal característica es el cambio de raíz constante al último elemento insertado o buscado. Su utilidad se basa en la utilización seguida de un dato en particular, el cual convendría tener como primer elemento en la lista, en caso de que se vaya a usar con frecuencia otro elemento diferente, se cambiará dicho elemento a la raíz, de modo que será siempre fácil de acceder. Aunque su balance será dependiente de las inserciones y búsquedas efectuadas en un el árbol, tiene tendencia a auto-balancearse, ya que utiliza rotaciones para efectuar el cambio de raíz. El árbol contendrá un método para resetearse y además el método splay que se encarga de hacer el cambio de raíz pertinente a una inserción o búsqueda. El Splay tradicionalmente no lleva un registro de su altura, sin embargo vista la necesidad de conocer este valor, se implementó un método que recorre el árbol y registra la altura máxima. Con respecto a la eficiencia, al igual que el AVL será tanto para su pero caso como para el promedio O(log(n)).

### Árbol B
EL árbol B es una estructura jerárquica, que a diferencia de los descritos anteriormente, no es un árbol binario. El árbol B es capaz de contener entre sus "nodos" (los cuales pasarán a llamarse hojas), más de un hijo y dentro de una hoja también podrá contener más de un valor. Una particularidad de este árbol es que su crecimiento se da hacia arriba y no hacia abajo. Cada hoja contiene una arreglo con los valores contenidos dentro de la hoja  y además otro que contendrá "ramas", que serán puntos de acceso para hojas inferiores. Las hojas contienen valores que se ordenan de menor a mayor, y además dados los valores -a y -b la rama ubicada entre estos valores debe de contener valores correspondientes al intervalo ]a,b[  Además el árbol B contiene una característica de más, debe de tener un orden "m" el cuál determina la máxima cantidad de llaves que puede contener cada hoja. Una hoja no puede contener más de "m" llaves ni más de "m-1" valores. Si la cantidad de ramas supera el orden "m", debe de generarse una partición en el valor medio de la hoja y elevar dicho valor hoja superior. Un árbol B no puede existir si no se le definió un orden, y este es constante (nunca cambiará) a lo largo del código. Al igual que los árboles anteriores, tiene un método de reset para borrar el árbol. Su eficiencia es de O(log(n)) para su peor caso y también para el promedio de casos.

## Descripción detallada de los algoritmos

## Lecciones Aprendidas