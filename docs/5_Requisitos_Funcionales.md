# Requisitos Funcionales del Sistema GesSec

## RF-01 – Gestión de urbanizaciones clientes
**Descripción:**  
El sistema deberá permitir registrar y gestionar la información relativa a las urbanizaciones privadas que contratan los servicios de la empresa GesSec. Cada urbanización deberá estar asociada a un conjunto de datos estructurados que permitan identificarla y caracterizar el servicio prestado. Entre la información almacenada se incluirán, al menos, el nombre de la urbanización, dirección, datos de contacto de la administración o presidencia de la comunidad, número aproximado de viviendas y servicios de seguridad contratados.

El sistema deberá permitir realizar operaciones de alta, consulta, modificación y baja de urbanizaciones dentro de la base de datos corporativa. Asimismo, cada urbanización deberá poder vincularse con otros elementos del sistema, como residentes, incidencias registradas o patrullas asignadas.

Esta funcionalidad permitirá a la empresa mantener una visión estructurada de su cartera de clientes y facilitará la gestión operativa de los servicios de seguridad prestados.

---

## RF-02 – Gestión de residentes asociados a urbanizaciones
**Descripción:**  
El sistema deberá permitir registrar y gestionar la información de los residentes pertenecientes a cada urbanización cliente. Para cada residente se deberán almacenar datos relevantes como nombre, vivienda asociada, teléfono de contacto y cualquier otra información necesaria para facilitar la comunicación en caso de incidencia o emergencia.

Los operadores de la central deberán poder consultar rápidamente la lista de residentes de una urbanización concreta cuando se produzca una incidencia o cuando sea necesario contactar con algún propietario. Asimismo, el sistema deberá permitir actualizar o modificar los datos de contacto de los residentes cuando estos cambien.

Esta funcionalidad permitirá mejorar la capacidad de respuesta ante incidentes y facilitar la comunicación entre la empresa de seguridad y los propietarios de las viviendas.

---

## RF-03 – Registro de incidencias de seguridad
**Descripción:**  
El sistema deberá permitir registrar incidencias relacionadas con la seguridad de las urbanizaciones gestionadas por la empresa. Estas incidencias podrán originarse a partir de distintos eventos, como señales procedentes de sistemas de alarma instalados en las viviendas, llamadas telefónicas de residentes o detecciones realizadas por los vigilantes durante sus patrullas.

Cada incidencia deberá registrarse con información detallada, incluyendo fecha y hora de detección, tipo de incidencia, urbanización afectada, descripción del problema y estado actual de la incidencia. El sistema deberá permitir clasificar las incidencias según su naturaleza (intrusión, alarma falsa, problema técnico, emergencia médica, etc.) con el fin de facilitar su gestión y análisis posterior.

El registro adecuado de incidencias constituye una función crítica del sistema, ya que permite documentar las actuaciones realizadas y coordinar la respuesta operativa de la empresa.

---

## RF-04 – Gestión del ciclo de vida de las incidencias
**Descripción:**  
El sistema deberá permitir gestionar el ciclo de vida completo de cada incidencia registrada, desde su detección inicial hasta su resolución final. Para ello, cada incidencia deberá disponer de un estado que refleje su situación actual dentro del proceso de gestión (por ejemplo: registrada, en proceso, vigilante asignado, resuelta o cerrada).

Los operadores de la central deberán poder actualizar el estado de una incidencia a medida que se desarrollen las actuaciones necesarias para su resolución. Además, el sistema deberá registrar todas las actualizaciones realizadas, incluyendo la fecha, el operador responsable y cualquier comentario o información adicional.

Esta funcionalidad permitirá mantener una trazabilidad completa de la gestión de incidentes y facilitar la supervisión del servicio prestado por la empresa.

---

## RF-05 – Asignación de vigilantes a incidencias
**Descripción:**  
El sistema deberá permitir a los operadores de la central asignar vigilantes de seguridad disponibles para atender incidencias registradas en el sistema. Durante este proceso, el operador deberá poder consultar qué vigilantes se encuentran en servicio en ese momento y en qué zona están operando.

Una vez asignado un vigilante a una incidencia, el sistema deberá registrar dicha asignación y actualizar el estado de la incidencia para indicar que está siendo atendida. También deberá ser posible reasignar una incidencia a otro vigilante si la situación lo requiere.

Este requisito permitirá coordinar de forma eficiente la respuesta ante incidentes y optimizar el uso de los recursos humanos disponibles.

---

## RF-06 – Planificación y gestión de patrullas preventivas
**Descripción:**  
El sistema deberá permitir planificar y gestionar los servicios de patrulla preventiva que realizan los vigilantes en las urbanizaciones. Estos servicios consisten en recorridos periódicos realizados por los vigilantes con el objetivo de disuadir posibles incidentes y garantizar la seguridad de las instalaciones.

Para cada patrulla programada, el sistema deberá registrar información como el vigilante asignado, la urbanización que será patrullada, el horario del turno y la duración prevista del servicio. Asimismo, deberá permitir consultar las patrullas programadas para un periodo determinado y registrar la realización efectiva de dichas patrullas.

Esta funcionalidad permitirá garantizar una correcta organización del servicio de vigilancia preventiva y facilitar el seguimiento del trabajo realizado por el personal de seguridad.

---

## RF-07 – Registro de actividad de los vigilantes
**Descripción:**  
El sistema deberá permitir registrar la actividad realizada por los vigilantes durante sus turnos de trabajo. Esto incluye tanto las patrullas realizadas como las incidencias atendidas y cualquier observación relevante detectada durante el servicio.

Los vigilantes o los operadores de la central deberán poder introducir reportes que documenten lo sucedido durante cada turno. Esta información deberá almacenarse de forma estructurada para permitir su posterior consulta por parte de la dirección de la empresa o del personal de supervisión.

El registro de actividad permitirá evaluar el desempeño del personal de seguridad y disponer de evidencia documental sobre las actuaciones realizadas en caso de reclamaciones o auditorías.

---

## RF-08 – Monitorización de la operación desde la central
**Descripción:**  
El sistema deberá proporcionar a los operadores de la central de operaciones una visión global del estado del servicio en tiempo real. Esta vista deberá mostrar información relevante como incidencias activas, vigilantes en servicio, patrullas programadas y urbanizaciones bajo vigilancia.

La interfaz de monitorización deberá permitir identificar rápidamente situaciones que requieran intervención inmediata, facilitando así la toma de decisiones operativas por parte de los operadores.

Esta funcionalidad contribuirá a mejorar la capacidad de supervisión y coordinación del servicio de seguridad ofrecido por la empresa.

**Actores principales:** Operadores de la central  
**Prioridad:** Alta  
**Fuente:** Operadores

---

## RF-09 – Gestión del personal de la empresa
**Descripción:**  
El sistema deberá permitir gestionar la información relacionada con el personal de la empresa, incluyendo vigilantes de seguridad, operadores de la central y otros empleados relevantes. Para cada miembro del personal se deberá almacenar información básica como datos identificativos, rol dentro de la organización y estado laboral.

Asimismo, el sistema deberá permitir registrar los turnos asignados a cada vigilante, así como consultar su disponibilidad para la asignación de patrullas o la atención de incidencias.

Esta funcionalidad permitirá mejorar la organización del personal y facilitar la planificación de los servicios de seguridad.

---

## RF-10 – Generación de informes y análisis de actividad
**Descripción:**  
El sistema deberá permitir generar informes sobre la actividad del servicio de seguridad prestado por la empresa. Estos informes podrán incluir información como el número de incidencias registradas en un periodo determinado, tiempos de respuesta, número de patrullas realizadas y actividad de los vigilantes.

Los informes deberán poder consultarse a través del sistema y, preferiblemente, exportarse en formatos adecuados para su distribución o análisis posterior.

Esta funcionalidad permitirá a la dirección de la empresa evaluar la calidad del servicio prestado, identificar posibles mejoras en la operación y proporcionar información relevante a las comunidades de propietarios que contratan los servicios de seguridad.

