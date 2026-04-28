## 6. Requisitos de Información (RI)

Los requisitos de información describen los datos que el sistema debe almacenar para permitir la prestación de los servicios definidos.

### RI 01 — Información de urbanizaciones
El sistema deberá almacenar, para cada urbanización:
* **Identificador único**
* **Nombre**
* **Dirección general**
* **Número de viviendas**
* **Contrato asociado**
* **Tiempos de respuesta comprometidos**

### RI 02 — Información de residentes
El sistema deberá almacenar, para cada residente:
* **Nombre completo**
* **DNI/NIE**
* **Vivienda asociada**
* **Urbanización**
* **Lista de teléfonos de contacto activos**

### RI 03 — Información de empleados
El sistema deberá almacenar, para cada empleado:
* **Nombre completo**
* **DNI**
* **Fecha de nacimiento**
* **Domicilio**
* **Teléfonos de contacto**
* **Categoría profesional**
* **Fecha de alta**
* **Estado laboral** (activo, baja, vacaciones, excedencia, baja médica)
* **Días de habilitación** (en caso de vigilantes)

### RI 04 — Información de vehículos
El sistema deberá almacenar, para cada vehículo:
* **Matrícula**
* **Marca y modelo**
* **Año de compra**
* **Kilometraje total registrado**
* **Estado operativo**

### RI 05 — Información de incidencias
El sistema deberá almacenar, para cada incidencia:
* **Identificador único**
* **Fecha y hora de creación**
* **Tipo de incidencia**
* **Descripción inicial**
* **Ubicación**
* **Persona que notifica**
* **Vigilante asignado**
* **Hora de llegada**
* **Descripción de resolución**
* **Hora de cierre**

### RI 06 - Información al presidente de la comunidad 
El sistema deberá almacenar, por cada informe mensual:
* **Las incidencias registradas**
* **Los tiempos de respuesta de dichas incidencias**
* **Las alarmas disparadas**

### RI 07 - Historial de incidencias 
El sistema deberá almacenar, por cada vigilante:
* **El número de incidencias que se ha atendido por dicho vigilante**
* **En que urbanizaciones han ocurrido las incidencias**
* **Si ha habido algún problema con las incidecias atendidas**

### RI 08 - Información sobre alarmas

El sistema deberá almacenar:

* **Alarmas de vivienda: Identificador, Tipo (intrusión o humo) y vivienda asociada.**
* **Alarmas perimetrales: Identificación, tipo y coordenadas GPS y zona perimetral asociada.**
* **Alarmas zonas comunes: Identificación, tipo y coordenadas GPS y zona común asociada.**


### RI 09 - Información sobre los turnos, (planificativa).

El sistema deberá almacenar:

* **La estructura de turnos: las horas en las que empiezan y acaban, la duración...**
* **Las asignaciones de patrullas** 

### RI 10 - Información sobre viviendas

EL sistema tiene que tener la siguiente información sobre las viviendas:

* **Id: Identificador único para cada vivienda.**
* **Número de la vivienda respecto a la urbanización.**
* **Residente(s) que habitan en la misma.**

### RI 11 - Información sobre patrullas

El sistema debe contener la siguiente información sobre las patrullas:

* **Id de la patrulla**
* **Urbanización asignada**
* **Vigilante que la realiza**
* **Vehículo asignado**