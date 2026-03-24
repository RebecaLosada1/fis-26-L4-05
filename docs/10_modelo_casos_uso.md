# Justificación del Diagrama de Casos de Uso

En este apartado se explica de forma general cómo se ha planteado el diseño del modelo y por qué se han elegido determinados actores, sus relaciones y dependencias para cumplir con las necesidades del sistema **GesSec S.L.**.

---

## Casos de uso

Todos los casos de uso considerados en el sistema y realizados por los diferentes actores son los siguientes:

* **CU-01 → Abrir Incidencia:** Creación manual de un reporte de emergencia por parte del operador ante una llamada o aviso.
* **CU-02 → Identificar Residente:** Verificación en la base de datos de la identidad y domicilio del vecino que informa del incidente.
* **CU-03 → Registrar Datos Residente:** Alta rápida de la información de contacto de un vecino si este no figura previamente en el sistema.
* **CU-04 → Derivar Incidencia a un Vigilante:** Asignación de una emergencia activa al guardia más cercano o disponible para su intervención.
* **CU-05 → Autoasignar Incidencia:** Registro de una intervención iniciada por el propio vigilante al detectar una anomalía en su patrulla.
* **CU-06 → Abrir Incidencia (Auto):** Generación automática de una alerta en el sistema disparada por los sensores de humo o intrusión.
* **CU-07 → Confirmar Recepción de Alerta:** Acción del vigilante para validar que ha recibido el aviso y que se dirige al lugar del suceso.
* **CU-08 → Visualizar Ruta GPS:** Consulta opcional del mapa y la ruta más rápida desde la posición del vigilante hasta la incidencia.
* **CU-09 → Registrar Cambio de Estado:** Notificación de los hitos temporales del vigilante como "en camino", "llegada" o "en curso".
* **CU-10 → Finalizar Incidencia:** Cierre del caso mediante un informe breve que detalla la resolución y el fin de la emergencia. **CASO DE USO YA CONSIDERADO**
* **CU-11 → Registrar Kilometraje:** Anotación de la lectura del cuentakilómetros del vehículo para el control de mantenimiento de la flota.
* **CU-12 → Gestionar Distribución Semanal:** Planificación de los turnos de trabajo y asignación de vehículos a los vigilantes para la semana.
* **CU-13 → Verificar Disponibilidad:** Validación automática de que el personal asignado no tenga bajas o vacaciones activas en RRHH.
* **CU-14 → Configurar Urbanización:** Definición de los perímetros GPS, tiempos de respuesta contratados y sensores de cada comunidad.
* **CU-15 → Gestionar Expediente Empleado:** Mantenimiento de los datos personales, profesionales y categorías de cada trabajador.
* **CU-16 → Gestionar Vacaciones:** Registro y control de los periodos de descanso, bajas médicas y permisos del personal de la empresa.
* **CU-17 → Consultar Historial de Vigilante:** Revisión por parte de RRHH de las intervenciones pasadas de un empleado para evaluar su desempeño.
* **CU-18 → Consultar Informe de Rendimiento:** Generación de estadísticas sobre tiempos de respuesta y calidad del servicio para directivos.
* **CU-19 → Consultar Informe Urbanización:** Acceso del presidente al historial de seguridad y resolución de incidencias de su comunidad.
* **CU-20 → Autenticarse:** Proceso de login para que los empleados accedan de forma segura según su nivel de permisos.

## Organización de Actores y Jerarquía

Para facilitar la gestión del sistema y evitar repetir funcionalidades, se ha utilizado una generalización de actores tomando como base el actor **Empleado**.

* **Motivo de la herencia:**  
  Todos los perfiles internos (Vigilante, Operador, Jefe de Seguridad, RRHH y Director) forman parte de la empresa, por lo que comparten acciones comunes. En lugar de conectar cada actor directamente con el caso de uso **"Autenticarse"**, todos heredan esta funcionalidad desde el actor Empleado.  

* **Diferenciación de actores externos:**  
  El **Presidente de la Comunidad** y el **Sistema de Alarmas** quedan fuera de esta jerarquía. El primero representa a un cliente con acceso limitado únicamente a consultas, mientras que el segundo es un sistema técnico que genera eventos automáticos dentro de la aplicación.

---

## Justificación de las Relaciones include y extend

Las relaciones de dependencia se han utilizado para organizar mejor las funcionalidades y representar cómo funcionan realmente los procesos del sistema según las reglas de negocio (RN) y los requisitos de información (RI).

* **`<<include>>` Identificar Residente:**  
  Esta acción se separa del caso de uso "Abrir Incidencia" porque identificar al residente es un paso obligatorio.

* **`<<extend>>` Registrar Datos Residente:**  
  Se modela como una acción opcional. Si durante una llamada el operador detecta que el vecino no existe en la base de datos, puede registrarlo rápidamente sin interrumpir la gestión de la incidencia.

* **`<<include>>` Verificar Disponibilidad:**  
  Al organizar la planificación semanal, el sistema debe comprobar obligatoriamente que los vigilantes no tengan vacaciones o bajas registradas por RRHH.

* **`<<extend>>` Visualizar Ruta GPS:**  
  Se plantea como una funcionalidad opcional dentro de la confirmación de alerta. El vigilante puede utilizar el mapa como apoyo, aunque no siempre es necesario si ya conoce la zona.

---

## Participación de Actores Secundarios

Los actores secundarios, situados en la parte derecha del diagrama, representan sistemas externos o dispositivos necesarios para que ciertos procesos funcionen correctamente.

* **Reloj del Sistema:**  
  Supervisa el caso de uso "Confirmar recepción" y, si pasan 2 minutos sin respuesta, activa automáticamente la reasignación de la alerta.

* **Sistema de Alarmas:**  
  Actúa como elemento que inicia incidencias automáticas, como avisos de humo o intrusión, sin necesidad de intervención humana.

* **Sistema de Notificaciones / GPS:**  
  Representan servicios externos utilizados para enviar alertas *push* a los dispositivos móviles y proporcionar información de localización y rutas de patrulla.

---

## Nota 

En el diagrama implementado a continuación puede apreciarse como el **CU-20 → Autenticarse:** no tiene ninguna relación `<<include>>`, cuando debería de tenerla para cada caso de uso que implique la participación de un actor principal con el sistema. Esto se debe a una decisión para evitar congestionar dicho diagrama con todas las relaciones que se formarían.

---

## Visualización del Modelo

El diseño final consolidado puede consultarse en la siguiente imagen:

![Diagrama de Casos de Uso GesSec](images/modelo_casos_uso.jpeg)