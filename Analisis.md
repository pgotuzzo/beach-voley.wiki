# Procesos
## Participante
Va a haber un proceso por cada participante que se anote en el torneo. 
De esta manera se va a poder centralizar el tracking del estado de cada uno de ellos.

### Estados & Acciones
 - Busca pareja: **TBD**
 - Intenta ingresar al predio: **TBD**
 - Abandona el predio: **TBD**
 - Espera asignacion de cancha: **TBD**
 - Espera resultado final: **TBD**

### Señales
 - Inicio del torneo -> 
    + **Si esta en el predio** -> busca una pareja
    + **Si no esta en el predio** -> intenta ingresar al predio
 - Ingreso al predio -> busca una pareja
 - Pareja no disponible -> Abandona el predio por una tiempo aleatorio y vuelve a intentar 
 - Pareja encontrada -> Espera de asignacion de cancha
 - Cancha asignada -> Espera del resultado final
 - Partido cancelado -> Espera asignacion de cancha
 - Partido terminado ->  
    + **Si jugo k partidos** -> abandona el predio y termina
    + **Si jugo menos de k partidos** -> busca pareja

## Cancha
Por cada cancha disponible (C x F) habra un proceso que se encargara de gestionar los partidos asociados a la misma. 
Permitiendo a la vez accionar ante potenciales subidas de la marea

### Estados & Acciones
 - (Des)Habilita: **TBD**
 - Comienzo del partido: **TBD**
 - Cancela partido en curso: **TBD**
 - Comunican resultados: **TBD**

### Señales
 - Parejas asignadas -> Se deshabilita la cancha y comienzo del partido
 - Subida de la marea ->
   + **Si hay un partido en curso** -> Cancela partido
   + **Si NO hay un partido en curso** -> Se deshabilita la cancha
 - Bajada de la marea -> Se habilita la cancha
 - Finaliza partido -> Se habilita la cancha y se comunican los resultados

## Organizador
Proceso encargado de llevar el detalle de cada partido jugado en el dia.

## Tabla de posiciones
Proceso encargado de mantener la tabla de posiciones de los jugadores actualizada y
ordenada por puntaje.

## Marea
Proceso encargado de hacer subir/bajar la marea de manera aleatoria.

## Torneo
Sera el **proceso principal** ya que coordinara toda la informacion que se genere por parte de los demas procesos.
Ademas sera el encargado de lanzar cada uno de los sub-procesos antes mencionados