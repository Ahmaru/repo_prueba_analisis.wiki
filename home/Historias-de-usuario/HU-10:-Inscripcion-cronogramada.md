---
title: 'HU 10: Inscripción calendarizada especial | F-03'
---

Como administrador del sistema, necesito inscribir horarios calendarizados para talleres, ramos, selecciones y eventos para garantizar su disponibilidad para esas actividades y evitar fricción en la reserva natural de usuarios.

**Criterios de Aceptación**:
1. Dado el administrador que necesita programar una actividad calendarizada por todo el semestre, cuando registre la calendarización de la cancha y materiales requeridos, entonces el sistema bloquea los bloques respectivos y los mostrará ocupados en las consultas de disponibilidad de usuarios.
2. Dado que existen reservas de usuarios ya confirmadas dentro de un bloque horario, cuando el administrador intente inscribir un horario calendarizado para un taller, ramo, selección o evento en ese mismo rango, entonces el sistema alerta al administrador sobre el tope de horarios previniendo que se sobrescriban reservas sin previo aviso.
3. Dado que existe una actividad calendarizada registrada en el sistema, cuando el administrador modifique o elimine el horario de dicha actividad, entonces el sistema libera los bloques y materiales respectivos dejándolos disponibles nuevamente para reservas de usuarios.

**Funcionalidad Principal:** F-03 Administración del sistema

**Valor para el usuario o negocio:** Garantizar la disponibilidad de los materiales para las actividades, evitar fricción con reservas de usuarios y mantener información trasparente sobre los horarios a los usuarios. 

**Origen:** Corrección directa del ayudante y necesario para mantener la idea de automatizar el sistema.