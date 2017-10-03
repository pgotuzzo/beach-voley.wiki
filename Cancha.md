Por cada cancha disponible (C x F) habra un proceso que se encargara de gestionar los partidos asociados a la misma. 
Permitiendo a la vez accionar ante potenciales subidas de la marea

### Estados (TODO - UML)
 - Deshabilitada
 - Habilitada
   + Ocupada
   + Vacia

### Acciones
 - **Cancela partido**: 
   + notifica a ***Cupido*** que las dos parejas están disponibles para ser re-asignados
   + notifica a cada ***Participante*** de cada pareja que el partido se cancelo
 - **Comunica resultados**: 
   + notifica a ***Organizador*** sobre el detalle del partido 
   + notifica a ***Tabla de posiciones*** sobre los puntajes
   + notifica a cada ***Participante*** de cada pareja que el partido finalizo
   + notifica a ***Cupido*** que las dos parejas están disponibles para ser re-asignadas y la cancha esta disponible
 - **Comunica cancha disponible**: notifica a ***Cupido*** que la cancha esta disponible

### Excepciones
 - **Cancelación del partido ignorado**: intento de cancelar partido ignorado/fallido
 - **Finalización del partido ignorado**: intento de finalizar el partido ignorado/fallido

### Eventos
 - **Subida de la marea** ->
    + Si esta **Ocupada** -> Cancela partido
    + Sino -> Espera evento **Bajada de marea**
 - **Bajada de la marea** -> Espera eventos: **Subida de la marea** o **Parejas asignadas**
 - **Parejas asignadas** -> Espera eventos: **Subida de la marea** o **Partido terminado**
 - **Partido terminado** -> Comunica resultados y espera eventos: **Subida de la marea** o **Parejas asignadas**
