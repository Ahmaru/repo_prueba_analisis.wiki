---
title: 'HU 03: Reserva de cancha y materiales para actividad extracurricular | F-01'
---

Como usuario privilegiado, necesito reservar una cancha y los materiales necesarios para que los alumnos asistentes a la actividad cuenten con el equipo necesario para participar.

**Criterios de aceptación:**

1. Dado un usuario privilegiado consultando la disponibilidad, cuando confirme la reserva, entonces el sistema registrará la reserva a su nombre y comprometerá la disponibilidad del material por el bloque reservado.
2. Dado un usuario privilegiado intentando hacer una reserva para cancha, cuando el bloque seleccionado ya tenga una reserva previamente confirmada, entonces el sistema rechazara la reserva y le informara que la cancha esta ocupada en ese bloque.
3. Dado un usuario privilegiado intentando hacer una reserva, cuando el bloque que este seleccionando este fuera del horario de trabajo, entonces el sistema rechaza la reserva y le informa que el bloque que esta intentando reservar no esta disponible.

**Funcionalidad Principal:** F-01 Gestión de reservas

**Valor para el usuario:** Asegura que la actividad sea realizada sin problemas, automatizando la prioridad de la reserva y evitando friccion en las reservas.