## 14. Modelado de la interacción: realización en análisis de escenarios de casos de uso

Este apartado incluimos la especificación textual de los casos de uso aportados y los diagramas de secuencia que representan el modelado de la interacción de la realización en análisis de los escenarios que define la secuencia principal de cada caso de uso.

### Primer caso de uso para el modelado de la interacción del escenario principal

**CU-12 Anotar kilometraje de vehículo** 

* **Descripción y disparador:** El sistema deberá comportarse como se describe en el caso de uso cuando un vigilante al inicio o fin de su turno de patrulla vaya a dejar registrado el kilometraje del vehículo que ha utilizado en la patrulla. 

* **Precondiciones:** El actor Vigilante está autenticado en el sistema. 

* **Secuencia normal / escenario principal:** 
    1. El actor indica que va a realizar la actualización del kilometraje del vehículo de patrulla. 
    2. El sistema comprueba que el actor se encuentra en un turno de patrulla en curso y también comprueba que no se han realizado ya dos actualizaciones de kilometraje al inicio y fin del turno. 
    3. El sistema muestra los datos del vehículo asignado a la patrulla del vigilante, y los datos de la última actualización de kilometraje que se tienen registrados para el vehículo, y solicita el kilometraje a registrar.
    4. El actor introduce el kilometraje. 
    5. El sistema comprueba que se ha introducido un número entero positivo mayor que el último kilometraje registrado y solicita confirmación.
    6. El actor confirma. 
    7. El sistema añade el nuevo registro realizado en el momento actual, dado por la fecha y hora del sistema, y el caso de uso finaliza. 

* **Postcondición escenario de éxito:** se ha creado un nuevo registro de kilometraje para el vehículo asignado a la patrulla del turno del vigilante con el kilometraje indicado por el vigilante y el momento actual con la fecha y hora del sistema. 

* **Alternativas y Excepciones:** 
    * 1a, 4a, 6a - Si el actor cancela, el caso de uso finaliza. 
    * 2a - Si el sistema comprueba que el actor no se encuentra en turno de patrulla en curso, informa de la situación y el caso de uso finaliza sin efecto. 
    * 2b - Si el sistema comprueba que se han realizado ya dos registros de kilometraje del vehículo asignado a la patrulla del vigilante en el turno actual, informa de la situación y el caso de uso finaliza.
    * 5a - Si el sistema comprueba que no se ha aportado un número entero positivo, informa del error y el caso de uso continúa por el paso 4. 
    * 5b - Si el sistema comprueba que el kilometraje aportado no es un número mayor que el último kilometraje registrado, informa del error y el caso de uso continúa por el paso 4.
    * 6b - Si el actor no confirma, el caso de uso continúa por el paso 4. 
    * 7a - Si el sistema comprueba que no se ha actualizado el kilometraje del vehículo asignado a la patrulla del vigilante en el turno actual y que ya han pasado más de 10 minutos desde el inicio del turno, marca el registro de kilometraje con incidencia. 
    * 7b - Si el sistema comprueba que ya hay un registro de kilometraje del vehículo en el turno actual, y que quedan más de 20 minutos para el final del turno, informa de la situación indicando que se espere a que queden menos de 10 minutos para finalizar el turno para realizar el registro de kilometraje, y el caso de uso finaliza.

### Diagrama de Secuencia: CU-12 Anotar kilometraje de vehículo

![modelado_interaccion](../images/DiagramaSecuencia.png)

**Descripción del modelado de interacción (La secuencia Principal):**
El diagrama representa la realización en análisis de la secuencia principal para el CU-12. La interacción cuenta con el actor `Vigilante` y los objetos `Sistema`, `Patrulla`, `Vehiculo` y la creación final del objeto `ActualizacionDeKilometraje`. 
Mediante el uso de fragmentos combinados `opt`, se verifica progresivamente el cumplimiento de las condiciones de la secuencia principal:
1. `[autenticacion() == true]`: Verifica la precondición.
2. `[estaEnCurso() == true AND numActualizaciones < 2]`: Valida que el turno esté activo y sea posible registrar un nuevo kilometraje (Paso 2).
3. `[km > 0 AND km > ultimoKilometro]`: Comprueba la validez de los datos introducidos (Paso 5) antes de proceder a la creación del registro final (`<<create>> CreateMessage()`).