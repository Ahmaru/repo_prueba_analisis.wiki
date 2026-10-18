---
title: 'HU 07: Actualizar el catálogo de canchas y materiales disponibles | F-03'
---
Como administrador del sistema, necesito registrar, modificar o deshabilitar canchas y materiales del catálogo según sede, para garantizar que alumnos y profesores puedan solicitar recursos habilitados.

**Criterios de Aceptación:**
1. Dado que un administrador ingresa un nuevo recurso (cancha o material), especificando tipo y sede a la que corresponde, cuando guarda la información, entonces el recurso queda disponible en el catálogo para solicitarlo.
2. Dado que un recurso requiere de mantenimiento, cuando el administrador cambia su estado a "No disponible", entonces el sistema inhabilita el recurso inmediatamente.
3. Dado que se modifica el stock disponible para algún material, cuando se confirman las modificaciones en el sistema, entonces el stock del material se actualiza inmediatamente dentro del catálogo.

**Funcionalidad Principal:** F-03 Administración del sistema

**Valor para el usuario o negocio:** Proporciona integridad de los datos al sistema, evitando problemas como reservas de recursos inexistentes o inhabilitados.