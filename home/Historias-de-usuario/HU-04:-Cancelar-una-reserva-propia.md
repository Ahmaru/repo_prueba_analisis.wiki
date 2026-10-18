---
title: 'HU 04: Cancelar una reserva propia | F-01'
---
Como Usuario consumidor (Alumno), quiero cancelar una reserva de cancha o material previamente realizada, para evitar posibles sanciones por inasistencia.

**Criterios de Aceptación**:
1. Dado que un alumno tiene una reserva confirmada, cuando solicita la cancelación con anticipación de la reserva, entonces el sistema libera el bloque de horario en el que se reservó el recurso.
2. Dado que un alumno tiene una reserva confirmada, cuando solicita la cancelación fuera del plazo requerido, entonces el sistema rechaza la solicitud y mantiene activa la reserva en su bloque de horario.
3. Dado que una reserva se canceló con éxito, cuando se actualiza el catálogo de horarios disponibles, entonces el espacio o material quedan a disposición inmediatamente para otros usuarios.

**Funcionalidad Principal:** F-01 Gestión de reservas

**Valor para el usuario o negocio:** Promueve la responsabilidad del alumno y optimiza la disponibilidad de los recursos, reduciendo canchas o materiales sin ocupar.