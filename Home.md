***
![](https://i.imgur.com/9NtsTNP.png)
***
# Proyecto 1

Ingeniería en Computadores

Profesor: Luis Diego Noguera Mena

Integrantes:

Deylan Sandoval

Marcelo Truque Montero 2020426017

Grupo 1

24/9/2021

## Jira

[Planificación y Administración del proyecto](https://team-1631656380330.atlassian.net/jira/software/projects/PICB/boards/1)

## Descripción del problema

Se requiere replicar al juego Crazy Breakout desarrollado por Steve Wozniak en 1976. El juego consiste en una pelota que debe de golpear bloques, para ello el jugador cuenta con una barra para evitar que la pelota caiga al fondo. El objetivo principal es eliminar todos los bloques, conforme pasa el tiempo se agregan mas pelotas y estas aumentan de velocidad. Cada vez que se pierde una pelota la barra disminuye, el jugador pierde cuando no tenga más pelotas o cuando la barra disminuya al mínimo. Adicionalmente se cuenta con distintos tipos de bloque, cada uno tiene una vida, puntaje y características diferentes. Los tipos de bloques y sus características se listan a continuación:

1. Común: 
* Vida=1
* Puntos=10
2. Doble:
* Vida=2
* Puntos=15
3. Triple:
* Vida=3
* Puntos=20
4. Profundos
* Vida=0 (no se destruyen)
* Puntos=0
* Si se golpean aumentan el nivel de profundidad del jugador
5. Internos
* Vida=1
* Puntos=30
* Solo pueden ser destruidos si el cliente tiene activado el modo profundo
Además un bloque tiene una probabilidad determinada de contener una sorpresa que cambiará algunas dinámicas del juego en sí. Las sorpresas se listan a continuación:

1. Aumento Velocidad
* Aumenta la velocidad de las bolas que estén en juego
2. Disminución de velocidad
* Disminuye la velocidad de las bolas que estén en juego
3. Aumento de la barra
* Aumenta la longitud de la barra del jugador
4. Disminución de la barra
* Disminuye la longitud de la barra del jugador

El juego debe desarrollarse en dos bloques principales, uno servidor que manejará toda la logística y uno cliente que será con el que interactúa el usuario directamente.

## Diagrama de Clases

![](http://imgfz.com/i/Cu8SnQG.png)

## Descripción de las Estructuras de Datos desarrolladas

### Listas enlazadas

Se implementaron mediante el uso de arrays, ordena elementos enlazandolos entre sí, en este caso para acceder a ellos simplemente basta con indicar la posición a la que se desea acceder y se devuelve el valor guardado. 

### Matriz

Se implementó una matriz para archivar los bloques, con esto se sobre entiende que la matriz conitiene los diferentes tipos de bloques. UNa matriz ser puede entender como una lista de listas, de manera similar a las listas enlazadas, para acceder a un elemento se debe de indicar en que columna y fila está el elemento al que se desea acceder.

## Descripción de los algorítmos utilizados

1. Cliente

2. Server
* Creador de Matriz de Bloques
Es un algoritmo que se encarga de crear la matriz que contiene a los bloques, de manera aleatoria elige los tipos de bloques, cuando se crea un bloque profundo, se asegura de que todos los que están directamente por encima de él sean bloques internos. 

* Algoritmo para definir sorpresa
Es un algoritmo que define la probabilidad de un bloque de que contener una sorpresa y también cuaal contendrá. Para ello genera un numero aleatorio del 1-4, si el núumero es igual a 1, (probabilidad del 25%) el bloque contendrá una sorpresa, despu{es se generará de nuevo un número del 1-4,dependiendo del digito en que resulte tendrá una determinada sorpresa.

* Comunicador con el cliente
Es un algoritmo que está a la espera permanente de un mensaje del cliente, después una clase determinada del jugador se encargará de interpretar estos mensajes. Hechos los cambios en el servidor en base a la información obtenida del cliente, enviará un mensaje al cliente acerca de esos cambios.

## Problemas encontrados 
* En general al principio se tuvieron problemas con respecto a una idea erronea que se ten{ia de las listas y de las matrices, se estaban considerando directamente como punteros, y por ende al principio no se guardaban bien las variables. 

* Se tuvieron problemas al inicio con las bolas y cómo se guardaban, ya que no se pueden crear arrays de tamaño variable, despu{es se ideo generar una lista doblemente enlazada, sin embargo se empezar a corromper los datos a lo largo de la codificación. Al final se consideró que el único dato relevante de las pelotas era su velocidad y que su posición en el arreglo serpia lo que lo diferencia de los demás

* Para la creación de los sockets se debía modificar el archivo CMake lists y añadir una bandera necesaria, hasta que se encontró esto, tuvimos dificultades en entender qué se debía modificar. 





