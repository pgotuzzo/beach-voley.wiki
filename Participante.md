Va a haber un proceso por cada participante que se anote en el torneo. 
De esta manera se va a poder centralizar el tracking del estado de cada uno de ellos.

## Estados
 - Esperando para entrar
 - Esperando pareja
 - Jugando

## Acciones
 - **Ingresar al predio**: espera en el acceso hasta poder entrar al predio.
 - **Pedir asignación de pareja**: enviá solicitud de pareja a ***Cupido***.
 - **Jugar partido**: va a una cancha a jugar un partido.
 - **Salir del predio**: se retira del predio.

## IPCs
### Participante
- **Todos los participantes comparten un semáforo que representa la entrada al campo** ->  Cuando un participante intenta entrar (esto puede ser con o sin el tiempo de espera) hace un _wait_ sobre este semáforo que se encuentra inicializado con M (capacidad máxima del campo), cuando se va del campo hace un _signal_


### [Cupido](https://github.com/pgotuzzo/beach-voley/wiki/Cupido)
#### Los participantes que entran al predio tienen un _fifo_ para pedir un participante como compañero
Cuando un participante quiere armar grupo le manda un mensaje por un _fifo_ a cupido, informandole con cuantas personas jugo (con este numero cupido puede esperar esa cantidad de mensajes), cupido espera un mensaje de largo #cantDeJugadore*sizeof(pid) que es la lista con los pids con los que ya jugo (esta informacion sino podria sacarla del que va llevando los partidos del dia, pero tendria que hacer una especia de query de la onda dame todos los pids que jugaron con este pid, me parece que esto la puede llegar a complicar mas, no?).

Con esta info mas la cantidad de personas que hay en el predio cupido deberia poder determinar si le puede dar equipo o se tiene que ir.

El jugador se queda esperando en el mismo _fifo_ que cupido le conteste si tiene equipo o se tiene que ir. En el mensaje que le contesta, si tiene equipo le manda después otro mensaje que informa una forma de comunicarse con la cancha y cual fue el jugador con el que le toco el equipo.

Aca el jugador o se va a buscar su cancha o se va del predio. Si se va del predio le avisa al patova que se fue con el mecanismo de comunicación que hayan arreglado en el punto anterior o le hace un _signal_ al semáforo que representa la entrada al predio si se eligió la opción de no usar el patova.


### [Cancha](https://github.com/pgotuzzo/beach-voley/wiki/Cancha)
#### Los participantes que tienen asignada una cancha tienen un _fifo_ para comunicarse
Por el _fifo_ que tienen para comunicarse con la cancha le van avisando que llegaron, y quien es su equipo. Cuando se encuentran los 4 jugadores en la cancha, la cancha espera la duración del partido con un sleep (hay que agregar otra variable de config para generar el tiempo aleatorio) y les devuelve a cada jugador el resultado por el mismo fifo (esta info también se la va a mandar a los organizadores del torneo). La cancha también puede contestar antes que termine el partido avisando que el partido se cancelo. Si le escribís a una cancha inundada debería consestarte inmediatamente que el partido esta cancelado.

Acá el jugador debería almacenar esta info y volver a cupido siempre.