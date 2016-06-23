# Idea general
En la segunda entrega del Trabajo Práctico, decidimos hacer un cambio en el modelo propuesto. Ahora, en vez de trabajar con estados más "globales", tratamos de utilizar estados más atómicos. Decidimos dar este giro ya que veíamos que la implementación que teníamos para la primera entrega no era lo suficientemente flexible como para soportar algunos de los juegos propuestos (Como el Temple Quest) más algunas funcionalidades pedidas en el enunciado y en clase, como lo son la configuración de un juego fácilmente desde un archivo independiente al resto. Veíamos que se podía llegar a tornar en algo inmanejable al tener que toparse con, posiblemente, un número exponencial de estados.

Actualmente, por cómo vimos los juegos, notamos que el factor común eran los contenedores; es decir, elementos que contengan a otros elementos. Partimos de un escenario que contiene todas los posibles _Element_ (Habitaciones, stacks, orillas). Luego, dentro de cada una de ellas habrá una cierta cantidad de _Element_ que pueden contener o no a otros y a los que se les asigna una serie de únicos comandos que pueden interactuar con ese _Element_. Contamos con una lista con características generales obtenidas a partir de las acciones posibles en los juegos de la primera entrega.

Para poder ampliar la funcionalidad de estos comandos se le agregó un _Interpreter_ configurable a cada uno que se le será asignado a la hora de configurar un juego. Dicho _Interpreter_ contiene las reglas/condiciones/eventos que ocasionan que ese comando se pueda realizar o no, ya que el comando no conoce el contexto del juego, sino que éste es seteado a través del _Interpreter_. El mismo también se utiliza para la determinación de ganar o perder un juego a través de cláusulas lógicas que dependen del contexto del juego.

### Red
Para la parte de la conexión por red, se utilizaron las clases ServerSocket y Socket proveídas por Java. La idea del servidor es tener un Thread principal escuchando los juegos que se quieran cargar al mismo por consola. Cada juego se carga en un puerto distinto. Luego, cada cliente que quiera jugar a ese juego se tendrá que conectar al servidor en el puerto correspondiente.

En la tercera entrega, se pidió que el servidor sea _multiplayer_, con lo que la estructura del servidor cambió un poco. Cada conexión recibida se deriva en un thread distinto. A través de una cola de eventos multihilo (Cola concurrente donde se controla el acceso a la misma para que solo pueda ser utilizada por un hilo a la vez), cada thread _pushea_ eventos y luego un _desencolador_ se encarga de repartir dicho evento para todas las conexiones. Es decir, cada conexión consiste en un thread que escucha eventos que llegan del cliente y otro que envía respuestas y otros eventos. Por ejemplo, si el player 1 realiza una acción, a él le llega la respuesta correspondiente y a los demás players se les avisa que el player 1 realizó dicha acción, pero no la respuesta que obtuvo.

### Jars
Los .jars creados son 3: uno para el Engine, otro para el Server y otro para el Client. El jar del Server requiere del jar del Engine. En el Engine **no** se encuentran las clases de configuración de los juegos, sino que estos están cada uno en un jar aparte, el cual se elegirá a la hora de ejecutar el Server.

Los archivos se generan como se hace habitualmente, con el comando _jar_ de Java. Finalmente se logró hacer que los scripts creados anteriormente se ejecuten dentro de Gradle, facilitando el tema de la compilación. Se incluyeron comandos para la generación de los mismos (_jars.sh_ y _all.sh_) que son los invocados desde Gradle y otro para la utilización de los mismos para la ejecución tanto del Server como del Client.

### Paso del tiempo
En la última iteración se nos pidió que el _Engine_ permita que el modelo vaya cambiando de estado con el tiempo (En particular para el juego "The Escape 2", que el personaje del bibliotecario se mueva cada cierta cantidad de tiempo. Esto se realizó teniendo un thread aparte que maneja el tiempo, donde después de un determinado período de tiempo, ocurre una "interrupción" en el programa y se encola ese evento pedido utilizando un "ITimeCommand".

### Random
En cuanto a las situaciones random que ocurren a través del tiempo, se utilizó un "ITimeCommand" que cada tras una determinada cantidad de tiempo se realice la acción correspondiente cuyo resultado es aleatorio. Ejemplificando nuevamente con el juego "The Escape 2", al momento de tener que realizar un cambio de habitación, el bibliotecario tiene que elegir una de las habitaciones lindantes (Que poseen un "Objective element") válidas, eligiendo aleatoriamente a cual de ellas se traslada.

### ICommand e ITimeCommand
Se creó la clase ITimeCommand, de la cual las distintas acciones que suceden al pasar el tiempo, heredan y re-implementan el método doTimeAction(). Se decidió crear una clase separada a ICommand para que el usuario no pueda introducir mediante la consola, una acción que solo se debería ejecutar a través del paso del tiempo. Para que no se repita código, si sucede que se deben realizar dos acciones iguales, una que la ejecute el usuario y otra que se ejecute por el paso del tiempo, el ITimeCommand podría usar agregación con el ICommand que realice dicha acción.

Consideramos que por la naturaleza de las acciones presentadas hasta ahora, no fue necesario realizar esto último, ya que, como se recomienda y se mencionó en este curso, no se deben implementar cosas pensando en cómo va a cambiar el código a futuro, sino en cómo se dan las cosas en la actualidad. De todas formas, este cambio es realizable sin alterar muchas cosas en el código.

### Anti-estados
Otro cambio que surgió en la última entrega es que los elementos deben aceptar múltiples estados, y cada uno tiene su efecto y su anti-efecto particular. Esto implicó un cambio bastante grande en nuestro modelo, ya que en la implementacion anterior sólo se permitía un estado por objeto, lo cual quedó obsoleto debido a este cambio. Nos vimos necesitados a agregar a los elementos un mapa de estados cuya _key_ es el nombre del estado y su _value_, el valor booleano del estado (true = activo, false = inactivo).

Los estados son generados al momento de configurar el juego y pueden ser modificados durante el juego. Poniendo como ejemplo el último juego implementado ("The Escape 2"), el bibliotecario tiene los estados "enojado" y "dormido", los cuales son pre-cargados durante la configuración y cuando el jugador le da licor al bibliotecario, éste pasa a estar dormido y su comportamiento se modifica. Al ampliar la cantidad de estados también es importante ampliar las formas de anularlos, ya sea por comandos o por elementos; estos son los "anti-estados". Estos elementos pueden afectar el estado de otro elemento, pero solo del estado con el que ellos están cargados para anular. Por ejemplo, el veneno es anulado por el antídoto, pero este último sólo puede anular el estado envenenando.

### Mocks
Para la realización de los tests, debido a los nuevos _features_ de eventos random y la simulación del paso del tiempo, se realizaron "Mocks" de los objetos correspondientes para probar que el escenario planteado en el test sea siempre correcto. Caso contrario, el problema que íbamos a tener es que los tests con acciones aleatorias dentro del escenario planteado puedan pasar o no, ya que por el azar incorporado, no siempre se daría el mismo resultado que quisiéramos en el test. En cuanto a las acciones temporales, lo que se iba a tener que hacer en los tests es un "Sleep" para esperar que ocurra la acción y luego validar lo que corresponda.

Para llevar a cabo esto, lo que se realizó fue un _mock_ tanto del _timer_ como del _TimeCommand_ (No confundir con ITimeCommand; éste se encarga de que, cuando el timer indica que hay una "interrupción", ejecutar el comando correspondiente). De esta forma, en los tests, para simular el paso del tiempo, lo único que hay que hacer es `timer.avanzarTiempo(xxx)`, y éste se encargará de disparar los eventos que sean necesarios.

### Player genérico
Con la implementación del _multiplayer_, de repente surgieron algunos problemas. Dado que a partir de la última entrega, habría varios jugadores por juego (Si así se disponía en la configuración del mismo), se complicaba el tema de verificaciones en los _Interpreters_, ya que a la hora de configurar el juego no se sabría, por ejemplo, qué jugador se tendría que verificar que tenga una llave para ver si ganó, etc. De esta forma, se dispuso hablar de un "player genérico".

La idea del mismo es, dicho a groso modo, "acá se debería verificar con un player, pero no sé con cual". De esta forma, a la hora de estar jugando, se debería encargar de hacerle llegar qué jugador se debería utilizar en dicho lado. Es decir, se usa para no generar condiciones repetidas para todos los players al crear la configuración. Para ello, se utilizó la clase _Optional_ de Java, con la que se verifica que, si es un player genérico (Es decir, un `Optional.empty()`), se debe remplazar por el jugador que envió la acción que requirió verificar algo con ese _Interpreter_. Es decir, el player genérico de cada juego se utiliza nada más y nada menos que para eso; ésta fue la mejor forma que encontramos de sobrellevar el problema que había surgido.

# Diagrama de clases
![](https://github.com/pciruzzi/template-tp-grupal/blob/master/Diagrama%20de%20Clases%20(2).png)

# Patrones
### Interpreter
El patrón se utiliza para ampliar la abstracción de cada juego, asumiendo la responsabilidad de "entender" el contexto del juego y tener poder de decisión sobre los comandos ejecutados por el jugador. Además de conocer el "estado" del juego que se requiere para ganar o para perder. La fortaleza de este patrón está en poder configurar los contextos posibles del juego al momento de crearlo y que toda la responsabilidad ejecutar o no un comando se reduzca a un solo método _interpret()_ el cual devuelve Verdadero si el contexto es favorable o Falso en caso contrario.

### State
Este patrón se presenta de forma fuerte en todo el desarrollo del proyecto. Es claro de reconocer, ya que el comportamiento de los Elementos dentro del juego van variando dependiendo del estado que tienen. Por ejemplo, no se puede tirar al piso un elemento que ya está en él.

### Facade
Se identifica la utilización de este patrón en el GameDriver, ya que provee una _fachada_ para poder interactuar con el Engine y por lo tanto con el Game, de una manera "controlada" y sólo a través de la interfaz que ésta provee.