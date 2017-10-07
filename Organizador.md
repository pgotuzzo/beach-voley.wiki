Proceso encargado de llevar el detalle de cada partido jugado en el día. Mantendrá una mirada sobre los participantes que se encuentran dentro del predio y la tabla de resultados, para de esta manera poder detectar parejas que compitan entre si. Es el encargado de avisar cuando termino el torneo.

### Estados
 - Esperando tarea
 - Resolviendo tarea

### Acciones
 - **Buscar pareja**: busca dos participantes que no hayan jugado juntos anteriormente.
 - **Notifica pareja encontrada**: notifica a cada ***Participante*** sobre su cancha asignada
 - **Notifica pareja no encontrada**: notifica al participante que debe irse del predio
 - **Notifica partidos terminados**: notifica al participante que jugo todos sus partidos
 - **Actualizar tabla de resultados**: comunica a la tabla de resultados los puntos que se van sumando.
 - **Finalizar torneo**: comunica a todos que termino el torneo.

## IPCs
### [Participante](https://github.com/pgotuzzo/beach-voley/wiki/Participante)
#### El organizador tiene un _fifo_ o _pipe_ donde recibe tareas
Como el único que lee de acá es este proceso asi que no debería ser necesario un lock. (Comprobar que no este flaiando)

Las tareas pueden venir del participante o de la cancha.

Los mensajes deberian tener una estructura tipo: (es un struct simple)

{pid, fifoRespuesta, resultadoEquipo1, resultadoEquipo2, canchaInundada}

Con la info del pid se deberia poder saber si es una cancha o un participante, si es mucho quilombo buscar los pids en listas, podemos agregar un bool al tipo de datos que diga si es cancha o participante.

Cuando un participante quiere armar grupo le manda un mensaje por este _fifo_ su pid. Si el torneo ya empezó el organizador trata de armarle pareja, si no le consigue pareja y ya esta el predio lleno le dice que se vaya a uno de los que esta esperando pareja al azar (que no sea el que le mando el mensaje, tipo para que haya recambio), si el predio no esta lleno lo deja al jugador esperando y se queda el esperando por una tarea nueva. Si le consigue pareja anota en algun lugar que esos dos jugadores pueden ir juntos y les busca oponentes buscando otros dos que ya estén marcados para ir juntos, si no encuentra oponentes, trata de armar otra pareja, si no puede se va a buscar otra tarea. Si consigue dos parejas que puedan jugar les busca cancha, si no encuentra va a buscar otra tarea, si encuentra les avisa a los participantes y trata de crear mas parejas y armar mas partidos, cuando no puede va a esperar otra tarea.

#### Los participantes tienen un _fifo_ para escuchar la respuesta del organizador
Cuando el organizador tiene algo para avisarles: que les encontró equipo (con la info del semaforo que representa la cancha), que terminaron los partidos o que se vayan del predio lo hace por este _fifo_.

El mensaje de respuesta debería ser algo así:

{Columna, Fila, Accion}

Accion es un enum: Jugar, IrseDelPredio, IrseDelTorneo Columna y fila, es la posicion de la cancha. El participante en el constructor recibe una matriz con las canchas (un mapa con las posiciones de las canchas)

El comienzo del torneo lo debería poder manejar el organizador sabiendo cuando ya entraron 10 personas al predio, en la tabla de info que tiene puede saber que personas entraron (las que mandaron mensaje pidiendo equipo) y que personas se fueron (pq el las saco), los que están jugando los que ya están emparejadas etc.

Lo de como armar las parejas lo tire asi no mas, se puede mejorar o hacer diferente.

### [Cancha](https://github.com/pgotuzzo/beach-voley/wiki/Cancha)
#### El organizador tiene un _fifo_ o _pipe_ donde recibe tareas
Cuando se completa un partido la cancha manda un mensaje informando el resultado. Se marcan a los participantes y la cancha como libres.

Cuando la cancha se inunda también le avisa por este _fifo_. Se marcan a los participantes como libres y la cancha como inundada.

Cuando deja de estar inundada también le avisa por este _fifo_. Se marca la cancha como libre.

### [Tabla de posiciones](https://github.com/pgotuzzo/beach-voley/wiki/Tabla-de-posiciones)
#### Tiene una memoria compartida con la tabla de posiciones
Cada vez que una cancha le informa que se termino un partido, actualiza los datos de los equipos que jugaron juntos y los puntos de cada jugador, los puntos se encuentran en esta memoria compartida. Hay un lock asociado a la memoria.
