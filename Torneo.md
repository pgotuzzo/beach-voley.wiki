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
