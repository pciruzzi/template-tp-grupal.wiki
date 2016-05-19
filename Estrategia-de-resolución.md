# Idea general
En la segunda entrega del Trabajo Práctico, decidimos hacer un cambio en el modelo propuesto. Ahora, en vez de trabajar con estados más "globales", tratamos de utilizar estados más atómicos. Decidimos dar este giro ya que veíamos que la implementación que teníamos para la primera entrega no era lo suficientemente flexible como para soportar algunos de los juegos propuestos (Como el Temple Quest) más algunas funcionalidades pedidas en el enunciado y en clase, como lo son la configuración de un juego fácilmente desde un archivo independiente al resto. Veíamos que se podía llegar a tornar en algo inmanejable al tener que toparse con, posiblemente, un número exponencial de estados.

Actualmente, por cómo vimos los juegos, notamos que el factor común eran los contenedores; es decir, elementos que contengan a otros elementos. Partimos de un escenario que contiene todas los posibles _Element_ (Habitaciones, stacks, orillas). Luego, dentro de cada una de ellas habrá una cierta cantidad de _Element_ que pueden contener o no a otros y a los que se les asigna una serie de únicos comandos que pueden interactuar con ese _Element_. Contamos con una lista con características generales obtenidas a partir de las acciones posibles en los juegos de la primera entrega.

Para poder ampliar la funcionalidad de estos comandos se le agregó un _Interpreter_ configurable a cada uno que se le será asignado a la hora de configurar un juego. Dicho _Interpreter_ contiene las reglas/condiciones/eventos que ocasionan que ese comando se pueda realizar o no, ya que el comando no conoce el contexto del juego, sino que éste es seteado a través del _Interpreter_. El mismo también se utiliza para la determinación de ganar o perder un juego a través de cláusulas lógicas que dependen del contexto del juego.

### Red
Para la parte de la conexión por red, se utilizaron las clases ServerSocket y Socket proveídas por Java. La idea del servidor es tener un Thread principal escuchando los juegos que se quieran cargar al mismo por consola. Cada juego se carga en un puerto distinto. Luego, cada cliente que quiera jugar a ese juego se tendrá que conectar al servidor en el puerto correspondiente, pudiendo jugar simultáneamente más de un jugador a cada juego (Aunque cada uno se encuentre en su propia partida).

### Jars
Los .jars creados son 3: uno para el Engine, otro para el Server y otro para el Client. El jar del Server requiere del jar del Engine. En el Engine **no** se encuentran las clases de configuración de los juegos, sino que estos están cada uno en un jar aparte, el cual se elegirá a la hora de ejecutar el Server.

Los archivos son generados por fuera de gradle, ya que luego de investigar mucho, no se logró llegar a ninguna forma de incluirlo dentro del proyecto. Por ello, se decidió hacerlo desde consola, con la forma en que se hace habitualmente con el comando _jar_ de java. Para facilitar dicho proceso se hicieron algunos scripts de forma de generarlos y luego utilizarlos para ejecutar tanto el Server como el Client.

# Diagrama de clases
![](https://github.com/pciruzzi/template-tp-grupal/blob/master/Diagrama%20de%20Clases%20(2).png)

# Patrones
### Interpreter
El patrón se utiliza para ampliar la abstracción de cada juego, asumiendo la responsabilidad de "entender" el contexto del juego y tener poder de decisión sobre los comandos ejecutados por el jugador. Además de conocer el "estado" del juego que se requiere para ganar o para perder. La fortaleza de este patrón está en poder configurar los contextos posibles del juego al momento de crearlo y que toda la responsabilidad ejecutar o no un comando se reduzca a un solo método _interpret()_ el cual devuelve Verdadero si el contexto es favorable o Falso en caso contrario.

### State
Este patrón se presenta de forma fuerte en todo el desarrollo del proyecto. Es claro de reconocer, ya que el comportamiento de los Elementos dentro del juego van variando dependiendo del estado que tienen. Por ejemplo, no se puede tirar al piso un elemento que ya está en él.

### Facade
Se identifica la utilización de este patrón en el GameDriver, ya que provee una _fachada_ para poder interactuar con el Engine y por lo tanto con el Game, de una manera "controlada" y sólo a través de la interfaz que ésta provee.