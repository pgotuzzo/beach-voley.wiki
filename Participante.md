Va a haber un proceso por cada participante que se anote en el torneo. 

## Estados
 - Esperando para entrar
 - Esperando pareja
 - Jugando

## Acciones
 - **Ingresar al predio**: espera en el acceso hasta poder entrar al predio.
 - **Pedir asignación de pareja**: enviá solicitud de pareja a ***Organizador***. Se queda esperando la respuesta.
 - **Jugar partido**: va a una cancha a jugar un partido. Luego vuelve a pedir asignación de pareja.
 - **Salir del predio**: se retira del predio. Luego vuelve a intentar ingresar al predio.
 - **Irse del torneo*: se retira del torneo. El proceso se termina.

## IPCs
### Participante
#### Los participantes comparten un semáforo que representa la entrada al campo
Cuando un participante intenta entrar hace un _wait_ sobre este semáforo que se encuentra inicializado con M (capacidad máxima del campo), cuando se va del campo hace un _signal_. Este semáforo se puede crear en el main que crea todos los procesosy se pasa cuando se crean los participantes.

### [Organizador](https://github.com/pgotuzzo/beach-voley/wiki/Organizador)
#### Los participantes tienen un _fifo_ o _pipe_ para pedir un participante como compañero
Cuando un participante quiere armar grupo le manda un mensaje por un _fifo_ al organizador, informándole cual es su pid.
El que implemente esto que elija o usa un _pipe_ que se crea en el main y se pasa a los participantes (que lo abren como escritura) y al organizador (que lo abre como lectura) o se pasa un nombre de archivo a los participantes y al organizador y se crea un _fifo_. TIENE QUE SER LA MISMA IMPLEMENTACIÓN QUE SE USE EN CANCHA.

Los mensajes deberian tener una estructura tipo: (es un struct simple)

{pid, fifoRespuesta, resultadoEquipo1, resultadoEquipo2, canchaInundada}

#### Los participantes tienen un _fifo_ para escuchar la respuesta del organizador
El participante se queda esperando en otro _fifo_ que el organizador le conteste si tiene pareja, se tiene que ir o si ya completo todos sus partidos.

El mensaje de respuesta debería ser algo así:

{Columna, Fila, Accion}

Accion es un enum: Jugar, IrseDelPredio, IrseDelTorneo
Columna y fila, es la posicion de la cancha. El participante en el constructor recibe una matriz con las canchas (un mapa con las posiciones de las canchas) 

El participante tiene que crear un archivo temporal cuando se crea en /tmp y abrir un _fifo_ ahí, cuando le escribe al organizador le pasa el nombre de este archivo.

### [Cancha](https://github.com/pgotuzzo/beach-voley/wiki/Cancha)
#### Los participantes que tienen asignada una cancha tienen dos semáforos
Hace un _signal_ sobre el semáforo de archivo "archivoSemaforoIrACancha" que le dio el organizador que representa un lugar en la cancha. Se queda esperando sobre le semáforo de "archivoSemaforoEsperarFinPartido". Cuando se encuentran los 4 jugadores en la cancha se empieza a jugar el partido. Cuando termina el partido la cancha hace un _signal_ sobre el semáforo que esperan los jugadores.

Si se usa un solo semáforo para notificar la llegada a la cancha y después se quedan esperando sobre el mismo semáforo un participante podría hacerle _signal_ a otro antes de que jueguen el partido. Por eso se usa un semáforo para avisar a la cancha que llegaron y otro para que la cancha avise que terminaron.

Cuando termina el partido el jugador debería volver al organizador por una nueva pareja.