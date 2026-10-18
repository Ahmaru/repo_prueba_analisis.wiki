---
title: 'HU 09: Cancelar cancha o reserva por razones externas | F-03'
---


Como administrador del sistema, necesito cancelar reservas o cerrar reservas a canchas afectadas por razones externas (como inundaciones, clima, etc) para evitar que se generen reservas en horarios afectados, prevenir el cobro de sanciones injustas por inasistencia y mantener la integridad del sistema frente a los usuarios.


**Criterios de Aceptación**:
1. Dado un administrador del sistema teniendo que cerrar una cancha por razones externas (como el clima del día), cuando registre la cancelación de un bloque horario que tiene reservas activas, entonces el sistema cancelará todas las reservas de ese bloque y bloqueará nuevas solicitudes para ese horario.
2. Dado un usuario con reserva efectiva para una cancha, cuando esta cancha se cierre por reparaciones o razones externas, entonces el sistema le avisará que su reserva fue cancelada por razones externas y liberará el material deportivo que tenía asociado.
3. Dado un usuario con reserva efectiva en una cancha afectada, cuando el sistema procesa la cancelación por razones externas, entonces el sistema actualiza el estado de la reserva asegurando que no se genere ninguna incidencia ni penalización por inasistencia.

**Funcionalidad Principal:** F-03 Administración del sistema

**Valor para el usuario o negocio:** Mantiene la integridad del sistema para el usuario, esto genera confiabilidad en el sistema y evita errores lógicos como reservas no canceladas y sanciones innecesarias.

**Origen:** Esta HU viene de parte de una conversación con la profesora Lioubov el día 15 oct, como no consideramos esta posibilidad entonces fue añadida como HU.