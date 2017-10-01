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
- **Tienen un _pipe_ en el cual el participante le escribe al patova que quiere entrar** -> El _pipe_ o lo que se use para crear el _pipe_ se pasa por parámetro cuando se crea el participante (especificar cuando se defina). En el mensaje que le manda al patova tiene que tener alguna forma de identificar el _pipe_ (especificar cuando se defina) al que debe reponder para dejarlo pasar (propongo esto, pq me parece medio caco que ya lo sepa desde que se crean todos los participantes).
- **Tienen un _pipe_ en que el patova le escribe avisandole al participante que lo deja ingresar** -> Después de que el participante manda el mensaje al patova de que quiere entrar, se queda esperando con un _wait_ sobre el _pipe_ que le paso al patova en el mensaje anterior. El patova le manda un mensaje cuando puede ingresar al predio y le da alguna acceso a un semaforo o un pipe o algun otro ipc para que avise cuando se va (de vuelta hago que se lo pase el patova pq no me parece que tenga sentido que el participante conozca el ipc ni bien se crea)
.
otra opcion (sin patova):
- **Todos los participantes comparten un semaforo que representa la entrada al campo** ->  Cuando un participante intenta entrar (esto puede ser con o sin el tiempo de espera) hace un _wait_ sobre este semaforo que se encuentra inicializado con M (capacidad máxima del campo), cuando se va del campo hace un _signal_

### Cupido
### Cancha
