Para resolver el Trabajo Practico se propuso realizar una máquina de estados.
Cada juego por si mismo es una diferente, ya que cada uno tiene sus propias transiciones y estados "claves".
Para realizar esto, cada elemento tiene un estado y las acciones posibles sobre el, mientras que el estado del juego actual se obtiene armando la combinación de todos los estados de los elementos.

Por ejemplo, en el "Open Door", el estado inicial seria tener la llave en el piso y la puerta cerrada y a su vez el estado final es la puerta abierta y la llave recogida.

Además cada juego se construye a si mismo, indicando los estados que tiene que tener para llegar al final del mismo. Aquí se puede reconocer que se ha utilizado el patrón Builder para llevarlo a cabo.
A su vez, la parte creacional de los juegos es recibida por Engine, quien tiene la responsabilidad de invocar el juego correcto. Para ello, como cada Juego por si mismo sabe cual es su nombre, es el encargado de preguntarle a cada juego si el fue elegido y pedir una copia de este ultimo para comenzar a utilizarla. 

Para la parte de la conexión por red, se utilizaron las clases ServerSocket y Socket proveídas por Java.
