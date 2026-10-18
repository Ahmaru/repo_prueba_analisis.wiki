---
title: 'HU 08: Gestionar las reglas de penalizacion | F-03'
---


Como administrador DEFIDER, quiero definir y actualizar los motivos y rangos de duración de los parámetros de penalización, para regular el mal uso o la inasistencia a los recintos deportivos de forma automatizada.

**Criterios de aceptacion:**

1. Dado que el Administrador DEFIDER requiere configurar las normas del recinto, cuando crea o modifica una regla con un determinado motivo y establece una duración determinada, entonces el sistema registra el nuevo parámetro para la creación de futuras penalizaciones.
2. Dado que existe una regla de penalización activa en el sistema, cuando el Administrador DEFIDER modifica el rango de duración de la sanción asociada a un motivo, entonces el sistema actualiza el parámetro y lo aplica automáticamente a los nuevos registros de incidencias que se procesen a partir de ese momento.
3. Dado que el administrador DEFIDER elimina o deshabilita una regla de penalización, cuando guarde los cambios, entonces el sistema no aplicará esta norma a nuevos incidentes.

**Funcionalidad Principal:** F-03 Administración del sistema

**Valor para el usuario o negocio:** Permite la generacion de normas claras para los usuarios, lo que ayuda a cuidar los materiales y espacios de DEFIDER, garantizando una buena experiancia para los alumnos y profesores.