# Requisitos Funcionales del sistema 

## RF 01 -- Gestión de residentes y viviendas
**Descripción:**  
Se permitirá modificar en cualquier momento los datos de una vivienda cuando haya cambios en esta, incluyendo el alta o baja de un residente en la urbanización. Los datos básicos a registrar serán el nombre completo, DNI/NIE, vivienda y los teléfonos de contacto.

--- 

## RF 02 -– Gestión de plantilla de patrulla
**Descripción:**  
El sistema debe tener registrado los vigilantes y vehículos que formarán las patrullas. De los vigilantes se registrará el nombre completo, DNI, domicilio, teléfono y disponibilidad. De los vehículos  se registra la matrícula, marca y modelo, año de compra, y kilómetros recorridos. Los kilómetros los apuntará el vigilante al empezar y acabar su turno.

---

## RF 03 -– Gestión de ausencias y vacantes del personal
**Descripción:**  
El sistema debe permitir registrar y gestionar las ausencias del personal (vacaciones, bajas, excedencias, etc.), así como consultar su disponibilidad en cada momento. Esta información deberá ser utilizada para evitar la asignación de personal no disponible en la planificación de patrullas y en la asignación de incidencias.

--- 

## RF 04 -– Planificación de patrullas 
**Descripción:**  
El sistema debe permitir planificar de forma semanal, asignando a cada turno y urbanización uno o varios vigilantes y un vehículo, validando la disponibilidad de los recursos y avisando de posibles conflictos.

---

## RF 05 –- Recepción automática de llamadas
**Descripción:**  
El sistema debe registrar las llamadas que llegan, según el número de teléfono se identifica automáticamente el nombre del residente, su dirección y la urbanización a la que pertenece. Se tiene en cuenta de que un residente puede tener asociados más de un número de teléfono. 

---

## RF 06 -– Integración de alertas automáticas 
**Descripción:**  
El sistema permite registrar automáticamente como incidencias las alertas de las alarmas que estan instaladas en algunas de las viviendas. Deberá registrar que tipo de alarma es, la vivienda de la que se ha dado alerta y su identificador. En caso de no llegar automáticamente, el residente puede llamar o si el vigilante lo detecta puede registrar la incidencia de la forma manual.

Asi mismo hay alertas automaticas en el perimetro de la urbanización o en zonas comunes, funcionarán como las anteriores y también deberá registrarse sus coordenadas GPS.

--- 

## RF 07 -- Registro y clasificación de incidencias 
**Descripción:**  
El sistema debe permitir registrar incidencias relacionadas con la seguridad de las urbanizaciones gestionadas. Estas incidencias podrán crearse por diferentes motivos ya sean automaticas (debido a alarmas), porque alguien de un aviso de alerta o simplemente una solicitud de asistencia. Sin embargo el vigilante que este realizando la patrulla puede registrar la propia incidencia.

Cada incidencia debe registrarse con información detallada, incluyendo fecha y hora de detección, tipo de incidencia, urbanización afectada y dirección de la misma y descripción del problema. También se deberá registrar quién da la incidencia ya sea un residente o una llamada. El sistema deberá permitir clasificar las incidencias según su naturaleza (alarma intrusión activada, alarma de humo, accidente, problema de causa natural... etc). 

---

## RF 08 -– Asignación de vigilantes a incidencias 
**Descripción:**  
El sistema permite asignar un vigilante de patrulla a una incidencia registrada. Se mostrará los vigilantes en servicio en la urbanización de la incidencia, indicando el más cercano y si esta atendiendo otra incidencia o no. Se permitirá al operario elegir al mas adecuado dentro de cada situación. Una vez asignado se le notificará al vigilante en su dispositivo móvil.

---

## RF 09 -- Seguimiento de incidencias
**Descripción:**
El sistema debe permitir realizar el seguimiento de las incidencias una vez asignadas, permitiendo al vigilante confirmar la recepción de la incidencia, indicar el inicio del desplazamiento, la llegada al lugar y su resolución. Asimismo, el sistema debe registrar estos cambios de estado y permitir su visualización desde la central.

---

## RF 10 -– Generación de informes 
**Descripción:**  
El sistema debe generar los informes para la futura toma de decisiones. Los informes como mínimo deberán registrar el número de incidencias por urbanización y periodo de tiempo, el tiempo medio desde que se registra la incidencia hasta que el vigilante llega al lugar, el tiempo medio de resolución de las incidencias, número de llamadas recibidas por operador y las urbanizaciones con mayor actividad de alarmas.

---

## RF 11 -- Recepción de notificaciones (NUEVO)
**Descripción:**    
El sistema deberá emitir una notificación sonora lo suficientemente clara para que el responsable de su recepción sea consciente de ella.

---

## RF 12 -- Autenticación (NUEVO)
**Descripción:**    
El sistema deberá permitir a los usuarios autenticarse correctamente para acceder a sus diversas funciones por medio de credenciales.

---

## RF 13 -- Generación de informes de empleados (NUEVO)
**Descripción:**    
El sistema deberá proporcionar un informe con los siguientes datos de los empleados:
* Datos personales: nombre, fecha de nacimiento, DNI, domicilio, teléfonos de contacto.
* Datos laborales: fecha de alta en la empresa, categoría profesional, turno de preferencia.
* Situación actual: activo, baja(médica o no), vacaciones, excedencia, etc.















