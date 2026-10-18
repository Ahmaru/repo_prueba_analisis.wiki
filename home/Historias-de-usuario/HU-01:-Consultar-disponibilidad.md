---
title: 'HU 01: Consultar disponibilidad de canchas y materiales | F-01'
---

Como alumno, quiero consultar los bloques de horarios y los recursos (canchas y/o materiales) disponibles para una fecha y hora especifica, para planificar una solicitud de reserva sin que hayan topes de horario o falta de materiales.

**Criterios de aceptacion:**
1. Dado que el alumno selecciona una fecha, una sede y un determinado recurso, cuando solicita ver la disponibilidad, entonces el sistema despliega únicamente los horarios que no se cruzan con una reserva activa.
2. Dado que un alumno selecciona una cancha o bloque horario que requiere insumos deportivos, cuando consulta el detalle de disponibilidad del bloque, entonces el sistema muestra el nombre y la cantidad disponible exacta de cada maaterial asignado a esa sede en ese horario.
3. Dado que el alumno posee una enalizacion activa en el sistema en la fecha seleccionada, cuando intente consultar o iniciar la selección de un bloque horario, entonces el sistema le notifica que se encuentra sancionado y le restringe la opción de avanzar hacia la reserva.

**Funcionalidad Principal:** F-01 Gestión de reservas

**Valor para el usuario o el negocio:** La historia importa ya que permite identificar que se cumple el objetivo de facilitar informacion acerca de las canchas e implementos hacia la comunidad.