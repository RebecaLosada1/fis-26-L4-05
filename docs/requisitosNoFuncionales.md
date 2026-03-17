## **8. Requisitos No Funcionales (RNF)**

Los requisitos no funcionales describen restricciones y propiedades de calidad que afectan al sistema en su conjunto. Se presentan clasificados bajo dos metodologías: **Sommerville** y el marco **FURPS+**.

---

### **8.1 Clasificación según Sommerville**

#### **A. Requisitos de Producto**

****Usabilidad****
* **RNF-01 — Facilidad de uso en aplicación móvil:** La aplicación móvil deberá permitir registrar la resolución de una incidencia en un máximo de **5 interacciones** desde la pantalla principal.
* **RNF-02 — Tiempo de aprendizaje:** Un vigilante deberá poder utilizar las funciones básicas del sistema tras un máximo de **2 horas de formación**.

****Eficiencia (Rendimiento)****
* **RNF-03 — Tiempo de respuesta del sistema:** El sistema deberá mostrar la información completa de una incidencia en menos de **2 segundos** bajo carga nominal.
* **RNF-04 — Entrega de notificaciones:** Las notificaciones de asignación de incidencias deberán llegar al dispositivo móvil en un tiempo máximo de **5 segundos**.

****Dependabilidad (Fiabilidad y disponibilidad)****
* **RNF-05 — Disponibilidad del sistema:** El sistema deberá estar disponible al menos el **99,5 % del tiempo mensual**, excluyendo mantenimientos programados.
* **RNF-06 — Recuperación ante fallos:** Tras una caída del sistema, el servicio deberá restablecerse en un tiempo máximo de **10 minutos** sin pérdida de datos confirmados.

****Seguridad****
* **RNF-07 — Control de acceso:** El sistema deberá bloquear una cuenta tras **5 intentos fallidos** consecutivos de autenticación.

#### **B. Requisitos Organizacionales**

****Entorno operativo****
* **RNF-08 — Aplicación web de central:** El sistema de central deberá funcionar mediante **navegador web moderno** sin requerir instalación local.
* **RNF-09 — Plataforma móvil corporativa:** La aplicación móvil deberá ser compatible con dispositivos **Android versión 10 o superior**.

#### **C. Requisitos Externos**

****Legislativos****
* **RNF-10 — Protección de datos personales:** El sistema deberá cumplir estrictamente el **Reglamento General de Protección de Datos (RGPD)** en el almacenamiento y tratamiento de datos personales.

---

### **8.2 Clasificación según FURPS+**

A continuación se reclasifican los mismos requisitos utilizando el modelo **FURPS+**:

* ****F — Functionality (Funcionalidad)****
    * **RNF-07**: Control de acceso seguro.
    * **RNF-10**: Cumplimiento legal RGPD.
    *(Restricciones sobre la seguridad funcional del sistema).*

* ****U — Usability (Usabilidad)****
    * **RNF-01**: Registro de incidencias en ≤ 5 interacciones.
    * **RNF-02**: Aprendizaje en ≤ 2 horas.
    *(Factores humanos y facilidad de uso).*

* ****R — Reliability (Fiabilidad)****
    * **RNF-05**: Disponibilidad ≥ 99,5 %.
    * **RNF-06**: Recuperación tras fallo ≤ 10 min.
    *(Estabilidad y continuidad del servicio).*

* ****P — Performance (Rendimiento)****
    * **RNF-03**: Tiempo de respuesta ≤ 2 s.
    * **RNF-04**: Notificaciones ≤ 5 s.
    *(Rendimiento temporal y velocidad).*

* ****S — Supportability (Soportabilidad)****
    * **RNF-06**: Recuperación rápida del sistema (mantenibilidad operativa).
    * **RNF-08**: Uso vía navegador (facilidad de despliegue).

* ****+ — Plus (Restricciones adicionales)****
    * **RNF-08**: Aplicación web sin instalación previa.
    * **RNF-09**: Compatibilidad con Android corporativo.
    * **RNF-10**: Restricción legal de privacidad.