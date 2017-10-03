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
