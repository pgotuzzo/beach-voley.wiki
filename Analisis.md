# Procesos

***Notar que: "esperar", en este contexto significa "no hacer nada" hasta que otro proceso nos notifique que "algo sucedió". Y por ende si se esperan múltiples "eventos" se deberán crear sub-procesos paralelos que escuchen simultáneamente y sepan auto-relacionarse o que preferentemente nucleen en un mismo bloque de código el análisis de la notificación recibida***

## Participante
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

## Cancha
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

## Organizador
Proceso encargado de llevar el detalle de cada partido jugado en el dia.

### Acciones
 - **Actualizar tabla de resultados**: imprime el resultado de un partido

### Eventos
 - **Nuevo resultado** -> Actualiza la tabla de resultados y espera evento **Nuevo resultado**

## Tabla de posiciones
Proceso encargado de mantener la tabla de posiciones de los jugadores actualizada y
ordenada por puntaje.

### Acciones
 - **Actualizar tabla de posiciones**: imprime toda la tabla de posiciones actualizada

### Eventos
 - **Nuevo resultado** -> Actualiza la tabla de posiciones y espera evento **Nuevo resultado**

## Monitor de Marea
Proceso encargado de hacer subir/bajar la marea de manera aleatoria.
Nivel de marea dentro del rango **[0 - C-1]**

### Acciones
 - **Notificar subida**: notifica la subida de la marea a cada ***Cancha*** afectada 
 - **Notificar bajada**: notifica la bajada de la marea a cada ***Cancha*** afectada

### Excepciones
 - **Cambio en la marea ignorado**: intento de notificar cambios en la marea ignorado/fallido

### Eventos
 - **Cambio en la marea** ->
   + Si **NO** esta en el nivel MÁXIMO (C - 1) y sube la marea -> Notifica subida y espera evento **Cambio en la marea**
   + Si **NO** esta en el nivel MÍNIMO (0) y baja la marea -> Notifica bajada y espera evento **Cambio en la marea**

## Torneo
Sera el **proceso principal** ya que coordinara toda la información que se genere por parte de los demas procesos.
Ademas sera el encargado de lanzar cada uno de los sub-procesos antes mencionados.

### Estados
 - Preparación
 - En curso

### Acciones
 - **Iniciar torneo**: Notifica a cada ***Participante*** ya inscripto sobre el inicio del torneo

### Eventos
 - **Inscripción de un participante** -> 
   + Si los participantes inscriptos NO alcanzan a (CANTIDAD MÍNIMA - 1) -> Espera evento **Inscripción de un participante**
   + Si los participantes inscriptos alcanzan a (CANTIDAD MÍNIMA - 1) -> Iniciar torneo y espera evento **Inscripción de un participante**

## Patova
A cargo del ingreso/salida del predio. Gestiona una lista de espera. Capacidad maxima M.

### Acciones
 - **Ingresar al predio**: 
   + Notifica al ***Participante*** que esta en el predio
   + Notifica a ***Cupido*** sobre la entrada
 - **Expulsar del predio**: 
   + Notifica al ***Participante*** que fue expulsado
   + Notifica a ***Cupido*** sobre la salida
   + Si hay alguien en lista de espera ejecuta **Ingresar al predio**
 - **Ingresar a lista de espera**: Notifica al ***Participante*** que esta en lista de espera

### Excepciones
 - **Ingreso reiterado**: participante intenta ingresar estando dentro del predio
 - **Entrada en lista de espera reiterado**: participante intenta ingresar estando ya en lista de espera

### Eventos
 - **Intento de acceso** -> 
   + Si el participante esta en el predio -> **Excepción** (Ingreso reiterado)
   + Si se alcanzo la capacidad máxima (M) y el participante esta en lista de espera -> **Excepción** (Entrada en lista de espera reiterado)
   + Si se alcanzo la capacidad máxima (M) y el participante NO esta en lista de espera -> Ingresar a lista de espera y espera eventos **Intento de acceso** o **Intento de expulsar**
   + Si no se alcanzo la capacidad máxima (M) -> Ingresar al predio y espera eventos **Intento de acceso** o **Intento de expulsar**
 - **Intento de expulsar** -> 
   + Si el participante jugo K partidos -> Expulsar del predio
   + Si hay un participante en lista de espera -> Expulsar del predio

## Cupido
Mantendrá una mirada sobre los participantes que se encuentran dentro del predio y la tabla de resultados, para de esta manera poder detectar parejas que compitan entre si.

### Estados
 - Buscando local
 - Buscando visitante
 - Esperando cancha

### Acciones
 - **Buscar pareja**: busca dos participantes que no hayan jugado juntos anteriormente.
 - **Notifica pareja encontrada**: notifica a cada ***Participante*** sobre su estado
 - **Notifica pareja no encontrada**: notifica a ***Patova*** para que lo expulse del predio
 - **Asigna cancha**: 
    + Notifica a cada ***Participante*** sobre su estado
    + Notifica a la ***Cancha*** sobre las parejas asignadas
 - **Disuelve parejas**: notifica a cada ***Participante*** sobre su estado

### Eventos
 - **Ingreso de participante** -> Buscar pareja  
 - **Salida de participante** -> Buscar pareja
 - **Pareja encontrada** -> 
   + Si esta en estado Buscando local -> Espera evento **Pareja encontrada** 
   + Si esta en estado Buscando visitante y **NO** hay cancha disponible -> Espera evento **Cancha disponible** 
   + Sino -> Espera evento **Cancha disponible**
 - **Cancha disponible** 
   + Si esta en estado Esperando Cancha -> Asigna cancha
   + Sino espera evento -> **Pareja encontrada**
 - **Pareja no encontrada** -> Notifica pareja no encontrada, espera eventos **Ingreso de participante** o **Salida de participante**
 - **Partido cancelado** -> Espera evento **Cancha disponible**
 - **Partido terminado** -> Disuelve parejas