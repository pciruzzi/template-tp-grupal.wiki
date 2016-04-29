# Idea general
Para resolver el Trabajo Practico se propuso realizar una máquina de estados. Cada juego por si mismo es una diferente, ya que cada uno tiene sus propias transiciones y estados "claves". Para realizar esto, cada elemento tiene un estado y las acciones posibles sobre el, mientras que el estado del juego actual se obtiene armando la combinación de todos los estados de los elementos.

Por ejemplo, en el "Open Door", el estado inicial seria tener la llave en el piso y la puerta cerrada y a su vez el estado final es la puerta abierta y la llave recogida.

### Red
Para la parte de la conexión por red, se utilizaron las clases ServerSocket y Socket proveídas por Java. La idea del servidor es tener un Thread principal escuchando los juegos que se quieran cargar al mismo por consola. Cada juego se carga en un puerto distinto. Luego, cada cliente que quiera jugar a ese juego se tendrá que conectar al servidor en el puerto correspondiente, pudiendo jugar simultáneamente más de un jugador a cada juego (Aunque cada uno se encuentre en su propia partida).

# Diagrama de clases
![](https://github.com/pciruzzi/template-tp-grupal/blob/develop/diagrama%20mejorado.png)

# Patrones
### Builder
Cada juego por si mismo tiene un metodo createGame, el cual es el encargado de construir el objeto, por ejemplo, crea los estados, elementos y las acciones correspondientes a cada uno.

### State
Este patrón se presenta de forma fuerte en todo el desarrollo del proyecto. Es claro de reconocer, ya que el comportamiento de los Elementos dentro del juego van variando dependiendo del estado que tienen. Por ejemplo, no se puede tirar al piso un elemento que ya está en el.