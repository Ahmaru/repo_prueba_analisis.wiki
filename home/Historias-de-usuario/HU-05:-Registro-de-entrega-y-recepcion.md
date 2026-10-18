---
title: 'HU 05: Registro de entrega y recepcion de material | F-02'
---
Como fiscalizador quiero registrar la entrega y recepción exitosa de material reservado para mantener un control sobre el material en uso. 

**Criterios de aceptación:**

1. Dado una reserva exitosa, cuando un usuario reciba el material y el fiscalizador lo registre, entonces el sistema debe confirmar la entrega exitosa y descontar el material del inventario por el bloque reservado.
2. Dado una entrega exitosa, cuando el usuario devuelva el material y el fiscalizador lo registre, entonces el sistema debe confirmar la recepción exitosa y volver a contabilizar el material en el inventario.
3. Dado una reserva exitosa, cuando el usuario no llegue a recibir el material y el fiscalizador registre la no entrega y la incidencia, entonces el sistema debe confirmar la falla en la entrega y no descontar el material del inventario.

**Funcionalidad principal:** F-02 Control y fiscalización de uso

**Valor para el usuario:** Optimiza el control sobre el material en uso, asegurando que los materiales se entreguen y reciban correctamente o por su defecto poder penalizar correctamente las incidencias.