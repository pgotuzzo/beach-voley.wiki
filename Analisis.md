# Procesos
## Participante
Va a haber un proceso por cada participante que se anote en el torneo. 
De esta manera se va a poder centralizar el tracking del estado de cada uno de ellos.

### Estados & Acciones
 - Incripcion al torneo: **TBD**
 - Espera al inicio del torneo: **TBD**
 - Intenta ingresar al predio: **TBD**
 - Abandona el predio: **TBD**
 - Espera asignacion de pareja: **TBD**
 - Espera asignacion de cancha: **TBD**
 - Espera resultado final: **TBD**

### Eventos
 - Inscripcion al torneo exitosa ->
    + **Si el torneo inicio** -> intenta ingresar al predio
    + **Si el torneo NO inicio** -> espera al inicio del torneo
 - Inscripcion al torneo fallida -> finaliza (EXCEPTION!)
 - Inicio del torneo -> 
    + **Si esta en el predio** -> espera asignacion de pareja
    + **Si no esta en el predio** -> intenta ingresar al predio
 - Ingreso al predio -> busca una pareja
 - Pareja no disponible -> 
    + **Si hay participantes en lista de espera** -> Abandona el predio por una tiempo aleatorio y vuelve a intentar ingresar al predio
    + **Si NO hay participantes en lista de espera** -> espera asignacion de pareja 
 - Pareja encontrada -> Espera de asignacion de cancha
 - Cancha asignada -> Espera del resultado final
 - Partido cancelado -> Espera asignacion de cancha
 - Partido terminado ->  
    + **Si jugo k partidos** -> abandona el predio y termina
    + **Si jugo menos de k partidos** -> espera asignacion de pareja

## Cancha
Por cada cancha disponible (C x F) habra un proceso que se encargara de gestionar los partidos asociados a la misma. 
Permitiendo a la vez accionar ante potenciales subidas de la marea

### Estados & Acciones
 - (Des)Habilita: **TBD**
 - Comienzo del partido: **TBD**
 - Cancela partido en curso: **TBD**
 - Comunican resultados: **TBD**

### Eventos
 - Parejas asignadas -> Se deshabilita la cancha y comienzo del partido
 - Subida de la marea ->
    + **Si hay un partido en curso** -> Cancela partido
    + **Si NO hay un partido en curso** -> Se deshabilita la cancha
 - Bajada de la marea -> Se habilita la cancha
 - Finaliza partido -> Se habilita la cancha y se comunican los resultados

## Organizador
Proceso encargado de llevar el detalle de cada partido jugado en el dia.

### Estados & Acciones
 - Actualizar resultado

### Eventos
 - Nuevo resultado -> Actualiza la tabla de resultados

## Tabla de posiciones
Proceso encargado de mantener la tabla de posiciones de los jugadores actualizada y
ordenada por puntaje.

### Estados & Acciones
 - Actualizar posiciones

### Eventos
 - Nuevo resultado -> Actualiza la tabla de posiciones

## Monitor de Marea
Proceso encargado de hacer subir/bajar la marea de manera aleatoria.
Nivel de marea dentro del rango **[0 - C-1]**

### Estados & Acciones
 - Sube el nivel
 - Baja el nivel

### Eventos
 - Sube el nivel -> 
   + **Si esta en el nivel maximo** -> No hace nada
   + **Si NO no esta en el nivel maximo** -> Sube su nivel actual y **notifica** (a quien notifica?)
 - Baja el nivel -> 
   + **Si esta en el nivel minimo** -> No hace nada
   + **Si NO no esta en el nivel minimo** -> Baja su nivel actual y **notifica** (a quien notifica?)

## Torneo
Sera el **proceso principal** ya que coordinara toda la informacion que se genere por parte de los demas procesos.
Ademas sera el encargado de lanzar cada uno de los sub-procesos antes mencionados.

### Estados & Acciones
 - Preparacion: **TBD**
 - Inicio del torneo: **TBD**

### Eventos
 - Inscripcion de un participante -> 
   + **Si esta en estado preparacion y los participantes inscriptos NO alcanzan a (CANTIDAD MINIMA - 1)** -> No hace nada
   + **Si esta en estado preparacion y los participantes inscriptos alcanzan a (CANTIDAD MINIMA - 1)** -> Inicio del torneo

## Patova
A cargo del ingreso/salida del predio. Gestiona una lista de espera. Capacidad maxima M.

### Estados & Acciones
 - Ingreso del participante al predio: **TBD**
 - Salida del participante del predio: **TBD**
 - Actualizacion de la lista de espera: **TBD**

### Eventos
 - Inscripcion de un participante a lista de espera -> 
   + **Si el participante esta en el predio** -> finaliza (EXCEPTION!)
   + **Si se alcanzo la capacidad maxima (M) y el participante esta en lista de espera** -> finaliza (EXCEPTION!)
   + **Si se alcanzo la capacidad maxima (M) y el participante NO esta en lista de espera** -> agrega participante a lista de espera
   + **Si no se alcanzo la capacidad maxima (M)** -> Ingreso del participante al predio
 - Intento de salida de un participante ->
   + **Si hay un participante en lista de espera** -> Salida del participante e Ingreso del participante en lista de espera
   + **Si NO hay un participante en lista de espera** -> Salida del participante

## Cupido
Mantendra una mirada sobre los participantes que se encuentran dentro del predio y la tabla de resultados, para de esta manera poder detectar parejas que compitan entre si.

### Estados & Acciones
 - Buscar pareja para un participante: **TBD**
 - Asigna cancha: **TBD**
 - Ingreso de un participante al predio: **TBD**

### Eventos
 - Pareja encontrada ->
   + **Si hay una pareja en espera y hay una cancha disponible** -> Asigna cancha a las parejas
   + **Si hay una pareja en espera y NO hay cancha disponible** -> Espera a que una cancha se habilite
   + **Si no hay una pareja en espera** -> Forma pareja y Busca una pareja retadora
 - Cancha habilitada -> 
   + **Si hay 2 parejas a la espera** -> Asigna cancha
 - Pareja no encontrada -> notifica al participante que no hay pareja disponible
   + **Si hay un participante sin pareja** -> Busca pareja para el mismo
   + **Si NO hay un participante sin pareja** -> Espera que ingrese un participante nuevo al predio
 - Ingreso de un participante al predio -> Busca pareja para el participante ingresante 