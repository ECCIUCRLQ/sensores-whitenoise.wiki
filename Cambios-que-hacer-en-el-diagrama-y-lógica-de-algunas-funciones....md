# Cambios en el diagrama del diseño del administrador de memoria.

* Agregar tabla de control en Recolector. La tabla está compuesta por pares (Sensor_id, dirección lógica).
  La "dirección lógica" es el índice de alguna de las entradas de la tabla de control en la Interfaz.

* Eliminar tabla de control del administrador de memoria (Dirección física y offset).

* Agregar a las entradas de la tabla de control de la interfaz el campo "tamaño dato". Esto nos va a permitir simplificar los cálculos del offset al guardar datos en la memoria.

# Detalles administrador de memoria.

Ram representada por una lista de lista.

Cálculos para offsets al guardar datos:

Estructura de offsets de la memoria principal.
Una página para cada tipo de sensor.

Página 0: 0      - 76799
Página 1: 76800  - 153599
Página 2: 153600 - 230399
........

* * Para calcular la página donde se va a guardar el dato(el offset inicial de la página), la fórmula es:

    < Dirección física/ Tamaño de página >

    Por ejemplo si en la tabla de control tuvieramos en la entrada 3 la siguiente tripleta (Sensor_id = 0, Tamaño dato = 8, Offset = 231 000), cuando vamos a guardar un dato por ejemplo un 5 para saber a qué sublista debemos ir hacemos el cálculo (230 000 / 76800) (Tamaño página) = Página 3.

* * Para calcular en que dirección física de la página se va a guardar el dato la fórmula es(**Esto es el índice del subarreglo donde se va a guardar el dato**):
(Dirección física mod Tamaño página) / Tamaño dato.

Por ejemplo: supongamos que para el Sensor_id 3, el offset actual en la página 3 es 230 008, vamos a escribir un nuevo dato de 8 bytes en la página. Aplicando la fórmula: (230 008 mod 76800) / 8 = 1. El número 1 es el índice de la lista o arreglo donde se va a guardar el dato(a nivel de implementación).

ToDo

La interfaz le dice al administrador de memoria guárdeme un dato.
A la interfaz no le importa si la página donde se va a guardar su dato en la memoria está llena. La memoria le asegura que siempre se lo va a guardar y no le va a devolver ningún error.
En cuanto al administrador de memoria si se encuentra que la página en memoria principal está llena, se va a encargar de pasarla a memoria secundaria, reiniciar la dirección física donde se van a guardar los datos la próxima vez en memoria principal y guardar el dato.





La interacción cuando se va a guardar un dato en memoria va a quedar así:

Inicialmente el recolector elimina todos los datos innecesarios del paquete. Luego le dice a la
interfaz que lo guarde. La interfaz verificará si ya hay memoria asignada para ese determinado sensor. 

Si no tenía la memoria alojada, entonces la intefaz llama al malloc-maravilloso que se a vez llama al malloc del adm de memoria, este aloja la memoria y devuelve la dirección física, esta dirección física es devuelta a la interfaz y guardada en la tabla de control junto con el sensor id. Ahora el malloc-maravilloso le devuelve la dirección lógica(el índice de una entrada en la tabla de control de la interfaz) y esa dirección lógica es la que se almacena en la tabla de control del recolector.

En caso de que si haya memoria alojada(página) para ese sensor, le dice a la interfaz que guarde el dato. La interfaz le va a solicitar al adm de memoria que guarde, en caso de que la página este llena, le va a devolver por ejemplo un puntero nulo. Luego la interfaz le va a solicitar al adm de memoria una nueva página, el adm de memoria pasará a memoria secundaria la página llena y deja el espacio libre, luego guarda el dato.






