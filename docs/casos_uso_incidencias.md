# 11. Descripción textual de los casos de uso para crear incidencias

---

## CU-01 — Abrir incidencia

| Campo | Contenido |
|---|---|
| **Identificador** | CU-01 |
| **Nombre** | Abrir incidencia |
| **Actores** | Operador (iniciador) |
| **Precondiciones** | El operador está autenticado en el sistema. Se ha recibido una llamada o aviso de incidencia. |
| **Flujo normal** | 1. El operador introduce el número de teléfono del llamante.<br> 2. El sistema ejecuta CU-03 (Identificar residente).<br> 3. El sistema muestra los datos del residente y su urbanización.<br> 4. El operador selecciona el tipo de incidencia (alarma de intrusión, alarma de humo, accidente, causa natural, solicitud de asistencia u otro).<br> 5. El operador introduce una descripción libre del problema.<br6. El sistema registra automáticamente la fecha y hora de creación.<br> 7. El operador confirma la creación de la incidencia.<br> 8. El sistema registra la incidencia con estado "Abierta".<br> 9. El sistema ejecuta CU-04 (Derivar incidencia a un vigilante). |
| **Flujos alternativos** | A1 (número no reconocido): Si en el paso 2 el número no está registrado, el sistema informa al operador y ofrece la opción de ejecutar CU-03b (Registrar datos residente). El operador recoge los datos manualmente y continúa desde el paso 4. |
| **Postcondiciones** | La incidencia queda registrada en el sistema con estado "Abierta" y con un vigilante asignado. |

---

## CU-02 — Abrir incidencia automática

| Campo | Contenido |
|---|---|
| **Identificador** | CU-02 |
| **Nombre** | Abrir incidencia automática |
| **Actores** | Sistema de alarmas (iniciador) |
| **Precondiciones** | La alarma está registrada en el sistema con su tipo y vivienda o ubicación GPS asociada. El sistema está operativo y con conexión al sistema de alarmas. |
| **Flujo normal** | 1. El sistema de alarmas envía una señal de disparo al sistema. 2. El sistema identifica la alarma por su identificador: tipo (intrusión, humo o pánico), vivienda o ubicación GPS asociada. 3. El sistema crea automáticamente una incidencia con los datos de la alarma, la fecha y hora actuales, y estado "Abierta". 4. El sistema notifica a los operadores de la central del disparo de la alarma. 5. El sistema ejecuta CU-04 (Derivar incidencia a un vigilante). |
| **Flujos alternativos** | A1 (fallo de conexión): Si la señal de la alarma no llega al sistema, el residente puede llamar a la central y el operador abre la incidencia manualmente mediante CU-01. |
| **Postcondiciones** | La incidencia queda registrada automáticamente con estado "Abierta" y con un vigilante asignado. |

---

## CU-03 — Identificar residente

| Campo | Contenido |
|---|---|
| **Identificador** | CU-03 |
| **Nombre** | Identificar residente |
| **Actores** | Operador |
| **Precondiciones** | El operador está autenticado. Se dispone de un número de teléfono del llamante. |
| **Flujo normal** | 1. El sistema busca el número de teléfono en la base de datos de residentes. 2. El sistema muestra el nombre completo del residente, su dirección y la urbanización a la que pertenece. 3. El operador verifica los datos y confirma la identificación. |
| **Flujos alternativos** | A1 (número no reconocido): Si el número no está registrado, el sistema informa al operador. Se extiende con CU-03b (Registrar datos residente) si el operador decide registrar el nuevo número. |
| **Postcondiciones** | El residente queda identificado y sus datos están disponibles para la creación de la incidencia. |

---

## CU-04 — Derivar incidencia a un vigilante

| Campo | Contenido |
|---|---|
| **Identificador** | CU-04 |
| **Nombre** | Derivar incidencia a un vigilante |
| **Actores** | Operador, Sistema de notificaciones |
| **Precondiciones** | Existe una incidencia en estado "Abierta" sin vigilante asignado. Hay al menos un vigilante de servicio en la urbanización afectada. |
| **Flujo normal** | 1. El sistema muestra la lista de vigilantes en servicio en la urbanización afectada, indicando cuál está más cercano y si ya atiende otra incidencia. 2. El operador selecciona el vigilante más conveniente. 3. El sistema envía una alerta a la app móvil del vigilante a través del sistema de notificaciones. 4. El vigilante confirma la recepción de la alerta (CU — Confirmar recepción de alerta). 5. El sistema actualiza el estado de la incidencia a "Asignada". |
| **Flujos alternativos** | A1 (sin respuesta del vigilante): Si el vigilante no confirma la recepción en menos de 2 minutos, el sistema alerta al operador. El operador selecciona otro vigilante y se repite desde el paso 3. A2 (sin vigilantes disponibles): Si no hay vigilantes en servicio en esa urbanización, el sistema lo notifica al operador para que tome una decisión manual. |
| **Postcondiciones** | La incidencia queda en estado "Asignada" con un vigilante que ha confirmado la recepción. |

---

## CU-05 — Autoasignar incidencia

| Campo | Contenido |
|---|---|
| **Identificador** | CU-05 |
| **Nombre** | Autoasignar incidencia |
| **Actores** | Vigilante (iniciador) |
| **Precondiciones** | El vigilante está autenticado en la app móvil y de servicio en una urbanización. |
| **Flujo normal** | 1. El vigilante detecta una anomalía durante su patrulla. 2. El vigilante accede a la opción de crear incidencia en la app. 3. El vigilante introduce el tipo de incidencia y una descripción de lo observado. 4. El sistema registra automáticamente la fecha, hora y posición GPS del vigilante. 5. El vigilante se autoasigna como responsable de atender la incidencia. 6. El sistema registra la incidencia con estado "Asignada" y notifica a la central. |
| **Flujos alternativos** | A1 (sin cobertura): Si el vigilante no tiene cobertura en el momento de crear la incidencia, la app almacena los datos localmente y los sincroniza en cuanto se recupere la conexión. |
| **Postcondiciones** | La incidencia queda registrada con estado "Asignada", el vigilante como responsable, y la central ha sido notificada. |
