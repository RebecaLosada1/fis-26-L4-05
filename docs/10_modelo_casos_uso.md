# Justificación del Diagrama de Casos de Uso

En este apartado se explica de forma general cómo se ha planteado el diseño del modelo y por qué se han elegido determinados actores, sus relaciones y dependencias para cumplir con las necesidades del sistema **GesSec S.L.**.

---

## Organización de Actores y Jerarquía

Para facilitar la gestión del sistema y evitar repetir funcionalidades, se ha utilizado una generalización de actores tomando como base el actor **Empleado**.

* **Motivo de la herencia:**  
  Todos los perfiles internos (Vigilante, Operador, Jefe de Seguridad, RRHH y Director) forman parte de la empresa, por lo que comparten acciones comunes. En lugar de conectar cada actor directamente con el caso de uso **"Autenticarse"**, todos heredan esta funcionalidad desde el actor Empleado.  

* **Diferenciación de actores externos:**  
  El **Presidente de la Comunidad** y el **Sistema de Alarmas** quedan fuera de esta jerarquía. El primero representa a un cliente con acceso limitado únicamente a consultas, mientras que el segundo es un sistema técnico que genera eventos automáticos dentro de la aplicación.

---

## Justificación de las Relaciones <<include>> y <<extend>>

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

## Visualización del Modelo

El diseño final consolidado puede consultarse en la siguiente imagen:

![Diagrama de Casos de Uso GesSec](images/modelo_casos_uso.jpeg)