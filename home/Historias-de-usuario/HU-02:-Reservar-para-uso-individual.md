---
title: 'HU 02: Reservar cancha o material para uso individual | F-01'
---
Como usuario consumidor (Alumno), quiero reservar una cancha o material del DEFIDER en un bloque horario disponible, para asegurar su uso sin tener que gestionarlo presencialmente.

**Criterios de aceptación:**
1. Dado que un recurso está disponible en un bloque horario, cuando el alumno confirma su reserva, entonces la reserva queda registrada a su nombre con el recurso, la cantidad (si es material) y el bloque, y el recurso pasa a estar ocupado en ese bloque.
2. Dado que un recurso ya está ocupado en ese bloque por otra reserva o por una actividad (ramo, selección, taller o evento), cuando el alumno intenta reservarlo, entonces el sistema rechaza la reserva e informa que no está disponible.
3. Dado un material con una cantidad limitada de unidades disponibles, cuando el alumno solicita más unidades de las disponibles, entonces el sistema rechaza la solicitud y no modifica el inventario.
4. Dado que una reserva fue confirmada, cuando cualquier otro usuario consulta la disponibilidad de ese bloque, entonces el recurso reservado ya no aparece como disponible.

**Funcionalidad Principal:** F-01 Gestión de reservas

**Valor para el usuario o negocio:** La reserva digital reemplaza el proceso presencial y evita que dos personas ocupen el mismo recurso a la vez, lo que apunta al objetivo principal del DEFIDER.