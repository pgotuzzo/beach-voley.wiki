Va a haber un proceso por cada participante que se anote en el torneo. 
De esta manera se va a poder centralizar el tracking del estado de cada uno de ellos.

### Estados (TODO - UML)
 - No inscripto 
 - Inscripto 
   + Fuera del predio 
     - Lista de espera
   + En el predio
     - Sin pareja
     - Pareja asignada
       + Sin cancha asignada
       + Cancha asignada

### Acciones
 - **Inscripción al torneo**: envía solicitud de inscripción a ***Torneo***
 - **Intenta ingresar al predio**: envía solicitud de ingreso a ***Patovica***
 - **Chequeo de transición entre estados**: Se debe chequear que las transiciones sean validas entre estados. Chequeo interno

### Excepciones
 - **Inscripción al torneo no valida**: no se pudo inscribir al torneo
 - **Ingreso al predio ignorado**: intento de ingreso al predio ignorado
 - **Transición entre estados no valida**: no se respetan el diagrama de estados. 

### Eventos
 - **Inscripción exitosa** -> 
    + Si el torneo inicio -> Intenta ingresar al predio
    + Sino -> Espera evento **Inicio del torneo**
 - **Inscripción fallida** -> **Excepción** (Inscripción al torneo no valida)
 - **Inicio del torneo** -> Intenta ingresar al predio
 - **En lista de espera** -> Espera evento **Ingreso al predio**
 - **Ingreso al predio fallido** -> **Excepción** (Ingreso al predio ignorado) 
 - **Ingreso al predio** -> Espera evento **Pareja asignada** o **Expulsado del predio**
 - **Expulsado del predio** -> 
    + Si jugo K partidos -> **Finaliza**
    + Sino -> Intentar ingresar al predio
 - **Pareja asignada** -> Espera evento **Cancha asignada**
 - **Cancha asignada** -> Espera evento **Partido terminado** o **Partido cancelado**
 - **Partido cancelado** -> Espera evento **Cancha asignada**
 - **Partido terminado** -> Espera evento **Pareja asignada** o **Expulsado del predio**

## IPCs
### Patova
- **Tienen un _pipe_ en el cual el participante le escribe al patova que quiere entrar** -> El _pipe_ o lo que se use para crear el _pipe_ se pasa por parámetro cuando se crea el participante (especificar cuando se defina). En el mensaje que le manda al patova tiene que tener alguna forma de identificar el _fifo_ (especificar cuando se defina) al que debe reponder para dejarlo pasar (propongo esto, pq me parece medio caco que ya lo sepa desde que se crean todos los participantes).
- **Tienen un _fifo_ en que el patova le escribe avisandole al participante que lo deja ingresar** -> Después de que el participante manda el mensaje al patova de que quiere entrar, se queda esperando con un mensaje sobre el _fifo_ que le paso al patova en el mensaje anterior. El patova le manda un mensaje cuando puede ingresar al predio y le da alguna acceso a un semaforo o un _fifo_ o algun otro ipc para que avise cuando se va (de vuelta hago que se lo pase el patova pq no me parece que tenga sentido que el participante conozca el ipc ni bien se crea). El mensaje también debería darle información de sobre como comunicarse con cupido (cupido deberia crear un _fifo_ para comunicarse o algo asi).

otra opción (sin patova):
- **Todos los participantes comparten un semáforo que representa la entrada al campo** ->  Cuando un participante intenta entrar (esto puede ser con o sin el tiempo de espera) hace un _wait_ sobre este semáforo que se encuentra inicializado con M (capacidad máxima del campo), cuando se va del campo hace un _signal_


### Cupido
#### Los participantes que entran al predio tienen un _fifo_ para pedir un participante como compañero
Cuando un participante quiere armar grupo le manda un mensaje por un _fifo_ a cupido, informandole con cuantas personas jugo (con este numero cupido puede esperar esa cantidad de mensajes), cupido espera un mensaje de largo #cantDeJugadore*sizeof(pid) que es la lista con los pids con los que ya jugo (esta informacion sino podria sacarla del que va llevando los partidos del dia, pero tendria que hacer una especia de query de la onda dame todos los pids que jugaron con este pid, me parece que esto la puede llegar a complicar mas, no?).

Con esta info mas la cantidad de personas que hay en el predio cupido deberia poder determinar si le puede dar equipo o se tiene que ir.

El jugador se queda esperando en el mismo _fifo_ que cupido le conteste si tiene equipo o se tiene que ir. En el mensaje que le contesta, si tiene equipo le manda después otro mensaje que informa una forma de comunicarse con la cancha y cual fue el jugador con el que le toco el equipo.

Aca el jugador o se va a buscar su cancha o se va del predio. Si se va del predio le avisa al patova que se fue con el mecanismo de comunicación que hayan arreglado en el punto anterior o le hace un _signal_ al semáforo que representa la entrada al predio si se eligió la opción de no usar el patova.


### Cancha
#### Los participantes que tienen asignada una cancha tienen un _fifo_ para comunicarse
Por el _fifo_ que tienen para comunicarse con la cancha le van avisando que llegaron, y quien es su equipo. Cuando se encuentran los 4 jugadores en la cancha, la cancha espera la duración del partido con un sleep (hay que agregar otra variable de config para generar el tiempo aleatorio) y les devuelve a cada jugador el resultado por el mismo fifo (esta info también se la va a mandar a los organizadores del torneo). La cancha también puede contestar antes que termine el partido avisando que el partido se cancelo. Si le escribís a una cancha inundada debería consestarte inmediatamente que el partido esta cancelado.

Acá el jugador debería almacenar esta info y volver a cupido siempre.