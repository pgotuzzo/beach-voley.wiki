Por cada cancha disponible (C x F) habra un proceso que se encargara de gestionar los partidos asociados a la misma. 
Permitiendo a la vez accionar ante potenciales subidas de la marea

### Estados (TODO - UML)
 - Deshabilitada
 - Habilitada
   + Ocupada
   + Vacia

### Acciones
 - **Cancela partido**: notifica a cada ***Participante*** de cada pareja que el partido se cancelo
 - **Jugar partido**: se espera una cantidad aleatoria de tiempo y se genera un resultado aleatorio posible.
 - **Comunica resultados**: notifica a ***Organizador*** sobre el detalle del partido

## IPCs
### [Organizador](https://github.com/pgotuzzo/beach-voley/wiki/Organizador)
#### El organizador tiene un _fifo_ o _pipe_ donde recibe tareas
Avisa el resultado de los partidos por esta cola. Si se inunda la cancha avisa por esta cola. (Como la cancha no sera asignada hasta que no vuelva el resultado del partido, no debería haber riesgo de que se asigne una cancha inundada, ya que en vez del mensaje de fin de partido llega el de que esta inundada).

### [Participante](https://github.com/pgotuzzo/beach-voley/wiki/Participante)
#### Los participantes que tienen asignada una cancha tienen dos semáforos
La cancha esta en un _for_ con cuatro waits sobre "semaforoIrACancha", a medida que los jugadores van llegando hacen un signal sobre este semáforo. una vez que la cancha sale de los 4 waits se espera el tiempo aleatorio que deba durar el partido, se generan los resultados y se hacen cuatros sinal sobre "semaforoEsperarFinPartido" que es donde esperan los jugadores.

### [Monitor de Marea](https://github.com/pgotuzzo/beach-voley/wiki/Monitor-de-Marea)
#### La cancha tiene un signal handler por si se inunda
Cuando la marea sube o baja el monitor de marea manda una señal. Si la marea tapo la cancha y hay un partido en curso se liberan los participantes y manda un mensaje al organizador avisando que se inundo. Si la marea bajo manda un mensaje al organizador avisando que ya puede ser asignada nuevamente.