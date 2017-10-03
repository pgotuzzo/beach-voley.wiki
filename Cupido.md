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