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
- **Tienen un _pipe_ en el cual el participante le escribe al patova que quiere entrar** -> El _pipe_ o lo que se use para crear el _pipe_ se pasa por parámetro cuando se crea el participante (especificar cuando se defina). En el mensaje que le manda al patova tiene que tener alguna forma de identificar el _lock_ (especificar cuando se defina)(puede ser otra forma de ipc si se les ocurre) que debe activar para dejarlo pasar.
- **Tienen un lock que el patova puede liberar avisandole al participante que lo deja ingresar** -> Después de que el participante manda el mensaje al patova de que quiere entrar, se queda esperando con un _wait_ sobre el _lock_ que creo (inicializado en cero) que le avisa que puede entrar cuando el patova haga un _signal_.
- **



### Cupido
### Cancha
