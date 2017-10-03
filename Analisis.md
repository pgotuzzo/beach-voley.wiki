# Problema

Se va a resolver la simulación teniendo en cuenta los siguientes requerimientos funcionales y no funcionales (agregar el enunciado de alguna forma).

Los datos que no se especificaron en el enunciado están redactados en las [Hipotesis](https://github.com/pgotuzzo/beach-voley/wiki/Hipotesis).

# Procesos

***Notar que: "esperar", en este contexto significa "no hacer nada" hasta que otro proceso nos notifique que "algo sucedió". Y por ende si se esperan múltiples "eventos" se deberán crear sub-procesos paralelos que escuchen simultáneamente y sepan auto-relacionarse o que preferentemente nucleen en un mismo bloque de código el análisis de la notificación recibida***

Se van correr los siguientes procesos:

- [Participante](https://github.com/pgotuzzo/beach-voley/wiki/Participante)
- [Cancha](https://github.com/pgotuzzo/beach-voley/wiki/Cancha)
- [Organizador](https://github.com/pgotuzzo/beach-voley/wiki/Organizador)
- [Tabla de posiciones](https://github.com/pgotuzzo/beach-voley/wiki/Tabla-de-posiciones)
- [Monitor de Marea](https://github.com/pgotuzzo/beach-voley/wiki/Monitor-de-Marea)
- [Patova](https://github.com/pgotuzzo/beach-voley/wiki/Patova)
- [Torneo](https://github.com/pgotuzzo/beach-voley/wiki/Torneo)
- [Cupido](https://github.com/pgotuzzo/beach-voley/wiki/Cupido)
