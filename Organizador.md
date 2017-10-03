Proceso encargado de llevar el detalle de cada partido jugado en el día. Mantendrá una mirada sobre los participantes que se encuentran dentro del predio y la tabla de resultados, para de esta manera poder detectar parejas que compitan entre si. Es el encargado de avisar cuando termino el torneo.

### Estados
 - Esperando tarea
 - Resolviendo tarea

### Acciones
 - **Buscar pareja**: busca dos participantes que no hayan jugado juntos anteriormente.
 - **Notifica pareja encontrada**: notifica a cada ***Participante*** sobre su cancha asignada
 - **Notifica pareja no encontrada**: notifica al participante que debe irse del predio
 - **Notifica partidos terminados**: notifica al participante que jugo todos sus partidos
 - **Actualizar tabla de resultados**: comunica a la tabla de resultados los puntos que se van sumando.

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
 - **Nuevo resultado** -> Actualiza la tabla de resultados y espera evento **Nuevo resultado**