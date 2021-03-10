***
![](https://i.imgur.com/9NtsTNP.png)
***
# Proyecto#2 
Ingeniería en Computadores

CE-1103: Algoritmos y Estructuras de Datos

Profesor: Jose Isaac Ramirez

Integrantes:

Jose Antonio Retana Corrales 2020144743

Mariana Navarro Jiménez 2020103902

Ignacio Vargas Campos 2019053776

Marcelo Truque Montero 2020426017

Grupo: 2

11 Diciembre 2020

## Azure Devops

[Planificación y Administración del proyecto](https://dev.azure.com/JoseAntonioInc/AED1-P2-Build-A-Tree/_workitems/recentlyupdated/)
 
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
* Cliente (Python):
***
![](https://cdn.discordapp.com/attachments/685192648839004220/787122407449296896/Build_Tree_Diagram_2.png)
***
* Server (Java):
***
![](https://cdn.discordapp.com/attachments/685192648839004220/787121943173791754/Build_Tree_Diagram.png)
***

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

1. Cliente (Python):

* Menú: Es la clase inicial de python, esta se encarga de conectar el cliente con el el servidor y crea una instancia de Gameplay. Mediante esta clase se crean botones que le permiten al jugador iniciar el juego y escoger la cantidad de jugadores que van a participar en el juego. 
 
* Gameplay: Es la clase principal del juego. Esta clase crea diferentes intancias de la cantidad de jugadores escogidas y envia informacion a las clases Node y PowerUps para verificar que el jugador colisiona con los nodos o poderes, los cuales alteran lso resultados del juego. Ademas, establece los controles con los que se mueven los jugadores y establece la imagen del fondo de la ventana. Por medio de esta se crean **messageJson** donde el jugador recive los mensajes enviados por el servidor. Ademas, crea  **recieveMessageThread**, el cual, por medio de un nuevo thread, le envia los mensajes al servidor.Se crea una una nueva instancia de Player.
 
* Player: Esta se encarga de crear las diversas instancias del jugador y le otroga las caracteristicas principales al personaje. Esta clase contiene los metodos relacionados con el jugador, los cuales le permiten moverse, saltar y verificar las colisiones con otras plataformas y otros jugadores. A travez de los diversos flags que pertenecen a los atributos de la clase,  se le asignan los poderes a los jugadores.

2. Server (Java):

*  Main: Es la clase inicial del servidor, el cual se encarga de de realizar las configuraciones iniciales de sockets, como los es crear el BufferedReader y el PrintWriter para que se reciban y envíen mensajes. Este espera a que el cliente lo llame para empezar el juego y crear una instancia del **ChallengeSelectionAlgorithm** 

* ChallengeSelectionAlgorithm: Es la clase principal del servidor, es el que se encarga de crear y mandar la información de los challenges y los nodos al cliente. Este crea instancias de **Timer** y **ListeningAlgorithm** para gestionar los timers y para escuchar al cliente, respectivamente. También es el que almacena los árboles de cada jugador, por lo que utiliza las clases hijas de la clase abstracta _Tree._

* ListeningAlgorithm: Este se encarga de escuchar al cliente, esperando a que le mande los nodos recolectados por los jugadores para que se actualicen o eliminen y que se verifique si se completa el challenge activo, para que llame a **ChallengeSelectionAlgorithm**, cree un nuevo challenge, mande un mensaje de subir puntos al cleinte y que se reseteen los árboles, así como modificar a **Timer** para que se reinicie el timer del challenge.

* Timer: Se encarga de mandar al cliente los mensajes del timer del juego y del challenge actual. Si el tiempo de challenge se acaba, este llama a **ChallengeSelectionAlgorithm** para que cree un nuevo challenge y resetee los árboles. Este también se encarga de que se termine el juego al terminar el tiempo de juego.


## Lecciones Aprendidas
- La comunicación mediante Sockets entre un lenguaje y otro al principio presentó una dificultas por la poca compresión acerca el tema que teníamos. Además la idea no era solo montar una comunicación entre las dos partes, sino hacerlo de manera elegante y versátil. Sin embargo fue una dificultad relativamente fácil, de sobrepasar, pues requirió investigación sobre el tema y su solución no presentó mayores complicaciones.

- Otra dificultad se dio en la velocidad de envío de mensajes del servidor versus la velocidad de recepción de la interfaz. Esto, puesto que, el servidor de java estaba enviando mensajes más rápido de lo que Python era capaz de procesarlo, por lo que en ocasiones en vez de interpretar dos mensajes diferentes, los tomaba como uno comprimido. Su solución fue bastante sencilla, pues bastó con una pequeña pausa antes del envío del mensaje para que Python tuviera el tiempo suficiente para leerlos e interpretarlos. 

- La "conversión" de un árbol a un JSON fue una de las dificultades que más investigación llevó específicamente sobre la biblioteca Jackson la cuál era la encargada de comprimir un árbol en un archivo JSON. Después de un amplio estudio de la biblioteca antes mencionada, se implementaron algunas amenidades que da dicha biblioteca aportaba tales y como los tags, y se solucionó.

- La interpretación de un archivo JSON, que contiene un árbol, para la generación de una representación gráfica de dicho árbol presentó dificultades. Generalmente en forma de errores donde no se colocaba bien un nodo, o la falta de nodos. Para la solución requirió una reestructuración y un replanteamiento amplio de cómo se iba a llevar al cabo el código. Después de tomar ciertas consideraciones se logró hacer un método efectivo que es capaz de plasmar gráficamente un árbol dado en nodos. 

- De manera parecida a la solución anterior, entre las cosas aprendidas está el manejo de la eficiencia en la interfaz gráfica, pues es necesario un código corra con fluidez y para ello se requirió un estudio de pygame y algunas de las mejores prácticas con esta biblioteca.

- Durante la creación del árbol B, hubieron dificultades menores con casos específicos donde se requería hacer más de una partición en una inserción, ya que dos hojas alcanzaban su orden. Esto fue fácilmente solucionado mediante un cambio de logística donde la partición no se hacía inmediata me en la inserción, sino que se creó un método encargado de comparar la hoja y el orden y hacer particiones de ser necesario. Además la actualización de la raíz cuando existe una partición sobre esta también requirió un método aparte.

- El árbol AVL tuvo una pequeña dificultad, donde no se generaba de manera correcta. Se descubrió que esto se daba debido a un error en la administración de las alturas de cada nodo, por lo que se tuvo que independizar la altura del nodo de un árbol AVL (la cuál se inicializa en 1) de la altura que utilizaban los otros árboles y además revisar en las rotaciones que se estuviera haciendo una correcta actualización de las alturas de cada nodo.

- El árbol Splay tuvo ciertas dificultades ya que en el caso de la rotación zig zig, no efectuaba la última rotación y por ende el nodo raíz no era el último nodo necesario. La solución de este problema requirió la depuración del código para cada caso de rotación (zig zig, zig zag zag zag...). Tras la depuración se encontró que la condición que se debía cumplir para efectuar la última rotación, tenía un problema de formulación, por lo que no se efectuaba la rotación necesaria para una correcta construcción del árbol.

