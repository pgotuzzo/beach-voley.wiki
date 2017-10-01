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
