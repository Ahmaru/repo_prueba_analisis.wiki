---
title: Matriz valor/esfuerzo y mapa de historias
---









## 1. Matriz valor/esfuerzo:

![matriz_esfuerzolol](uploads/0d1593d78bf92fc9403db5c61cd2cf3b/matriz_esfuerzolol.png)

| HU | Funcionalidad | Rol | **Valor** | **Esfuerzo | **Cuadrante** | Justificación del valor|
| ------ | ------ | ------ | ------ | ------ | ------ | ------ |
| HU-01  | F-01 | Usuario Consumidor  | Alto | Bajo | 1 | La revision del catalogo es fundamental para la reserva de recursos. Cumple con el objetivo de facilitar la obtencion de informacion |
| HU-02  | F-01 | Usuario Consumidor  | Alto | Bajo | 1 | Esta ligado al objetivo principal, evitando la friccion al reservar canchas. Es la caracteristica principal |
| HU-03  | F-01 | Usuario Privilegiado| Alto | Alto | 2 | Esta ligado al objetivo principal, permitiendo la reserva para actividades organizadas por la propia universidad |
| HU-04  | F-01 | Usuario Consumidor  | Alto | Bajo | 1 | Es necesario para cumplir con el objetivo principal, ya que afecta directamente a la optimizacion del uso de los recursos |
| HU-05  | F-02 | Fiscalizador        | Alto | Alto | 2 | Permite que el registro llevado corresponda con la realidad |
| HU-06  | F-02 | Fiscalizador        | Alto | Alto | 2 | Permite castigar el mal uso de los recursos, disminuyendo la perdida de material (Objetivo principal) |
| HU-07  | F-03 | Administrador       | Alto | Alto | 2 | Permite establecer cual es la cantidad real de recursos dentro de cada sede, siendo el punto de partida para todas las otras caracteristicas |
| HU-08  | F-03 | Administrador       | Alto | Bajo | 1 | Permite establecer un marco claro de penalizaciones, estrictamente necesario para incentivar el buen uso de recursos |
| HU-09 | F-03 | Administrador | Alto | Bajo | 1 | Cubre cancelaciones por arreglo de cancha o gimnasio, problemas climaticos entre otros, manteniendo la integridad del sistema y el usuario |
| HU-10 | F-03 | Administrador | Alto | Alto | 2 | Permite el correcto funcionamiento logico del sistema, manteniendo la integridad de los usuarios |

## 2. Mapa de Historias de Usuario:

![mapa_HUs](uploads/e100b0066b86d264b2f8a0adeb92f49e/mapa_HUs.png)

## 3. Justificación de las Historias de Usuarios priorizadas

Como se puede apreciar en la tabla, se considero que todas las historias de usuario proporcionan un alto valor para el usuario, por esto mismo, se tuvo que discernir que tan fundamental era cada una de estas para el funcionamiento del sistema. El analisis realizado para escoger las tres historias de usuario priorizadas es el siguiente:

**HU-01 Consultar disponibilidad de canchas y materiales:**  
Esta historia de usuario fue priorizada debido a que proporciona un alto valor para el usuario, siendo la visualizacion de un catalogo indispensable para la planificacion de una reserva. Ademas esta es una de las historias de usuario ubicadas en el cuadrante de alto valor y bajo esfuerzo (Se considero de bajo esfuerzo debido a que se basa principalmente en una consulta y el despligeue de la informacion obtenida) y tiene una implicancia directa en el cumplimiento del objetivo de facilitar a la comunidad estudiantil la obtencion de informacion sobre recursos disponibles.

**HU-02: Reservar cancha o material para uso individual:**
Esta historia de usuario representa el nucleo del sistema. De manera tecnica, su desarrollo temprano es ideal para poder hacer pruebas e intentar hacer un funcionamiento lineal del sistema para las reservas, y tambien resuelve uno de los objetivos iniciales, optimizar el tiempo y los pasos para poder hacer una reserva, con el desarrollo temprano de esta historia de usuario podemos asegurar un sistema fluido y funcional desde el inicio para los usuarios.

**HU-10: Inscripcion calendarizada especial:**
Esta HU es crítica para el despliegue inicial y representa un alto valor de negocio, ya que garantiza la jerarquía operativa del recinto. Técnicamente requiere un alto esfuerzo al implicar la carga masiva y recurrente de datos, pero es un prerrequisito absoluto: el sistema necesita poblar la base de datos con las actividades institucionales para bloquear esos recursos antes de abrir el flujo de reserva natural a los alumnos, evitando así cualquier fricción o tope de horarios

## 4. Justificación de Priorización en la Matriz Valor/Esfuerzo

**Sobre la clasificación de valor:** Aunque todas las HU cumplen un rol importante en el sistema, se reevaluó la matriz para diferenciar aquellas que entregan un impacto crítico directo en el negocio (como la HU-01 de consulta, HU-02 de reserva individual y HU-10 de inscripcion espcial con valor Alto) frente a capacidades de apoyo o configuración que tienen un valor moderado para la operación diaria.
**Justificación de selección :** 
Decidimos las HU-01,HU-02 y HU-10 por su importancia al momento de hacer pruebas iniciales y considerando el funcionamiento a largo plazo del sistema, entonces desarrollar de manera temprana estas HUs nos permitira poder mantener el desarrollo fluido del sistema teniendo una base fuerte cumpliendo con algunos objetivos iniciales. 