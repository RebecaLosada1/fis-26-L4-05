# 11. Descripción textual de los casos de uso para crear incidencias

---

## CU-01 — Abrir incidencia

| Campo | Contenido |
|---|---|
| **Identificador** | CU-01 |
| **Nombre** | Abrir incidencia |
| **Actores** | Operador (iniciador) |
| **Precondición** | El operador está autenticado en el sistema y ha recibido una llamada o aviso de incidencia. |

| | Paso | Acción |
|---|---|---|
| **Secuencia normal** | 1 | El operador introduce el número de teléfono del llamante. |
| | 2 | El sistema busca el número y muestra el nombre del residente, su dirección y urbanización (CU-03). |
| | 3 | El operador selecciona el tipo de incidencia (alarma de intrusión, alarma de humo, accidente, causa natural, solicitud de asistencia u otro). |
| | 4 | El operador introduce una descripción libre del problema. |
| | 5 | El sistema registra automáticamente la fecha y hora de creación. |
| | 6 | El operador confirma la creación de la incidencia. |
| | 7 | El sistema registra la incidencia con estado "Abierta". |
| | 8 | El sistema ejecuta CU-04 (Derivar incidencia a un vigilante). |

| | Paso | Acción |
|---|---|---|
| **Flujos alternativos** | 2a | Si el número no está registrado, el sistema informa al operador. El operador recoge los datos del llamante manualmente y puede registrar el nuevo número (CU-03b). El caso de uso continúa en el paso 3. |

| Campo | Contenido |
|---|---|
| **Postcondición** | La incidencia queda registrada con estado "Abierta" y con un vigilante asignado. |

---

## CU-02 — Abrir incidencia automática

| Campo | Contenido |
|---|---|
| **Identificador** | CU-02 |
| **Nombre** | Abrir incidencia automática |
| **Actores** | Sistema de alarmas (iniciador) |
| **Precondición** | La alarma está registrada en el sistema con su tipo y vivienda o ubicación GPS asociada. El sistema está operativo y conectado al sistema de alarmas. |

| | Paso | Acción |
|---|---|---|
| **Secuencia normal** | 1 | El sistema de alarmas envía una señal de disparo al sistema. |
| | 2 | El sistema identifica la alarma por su identificador: tipo (intrusión, humo o pánico) y vivienda o ubicación GPS asociada. |
| | 3 | El sistema crea automáticamente una incidencia con los datos de la alarma, la fecha y hora actuales, y estado "Abierta". |
| | 4 | El sistema notifica a los operadores de la central del disparo. |
| | 5 | El sistema ejecuta CU-04 (Derivar incidencia a un vigilante). |

| | Paso | Acción |
|---|---|---|
| **Flujos alternativos** | 1a | Si la señal de la alarma no llega al sistema por fallo de conexión, el residente puede llamar a la central y el operador abre la incidencia manualmente mediante CU-01. El caso de uso termina. |

| Campo | Contenido |
|---|---|
| **Postcondición** | La incidencia queda registrada automáticamente con estado "Abierta" y con un vigilante asignado. |

---

## CU-03 — Identificar residente

| Campo | Contenido |
|---|---|
| **Identificador** | CU-03 |
| **Nombre** | Identificar residente |
| **Actores** | Operador |
| **Precondición** | El operador está autenticado y dispone del número de teléfono del llamante. |

| | Paso | Acción |
|---|---|---|
| **Secuencia normal** | 1 | El sistema busca el número de teléfono en la base de datos de residentes. |
| | 2 | El sistema muestra el nombre completo del residente, su dirección y la urbanización a la que pertenece. |
| | 3 | El operador verifica los datos y confirma la identificación. |

| | Paso | Acción |
|---|---|---|
| **Flujos alternativos** | 1a | Si el número no está registrado, el sistema informa al operador. Si el operador decide registrar el nuevo número, se extiende con CU-03b (Registrar datos residente). El caso de uso termina. |

| Campo | Contenido |
|---|---|
| **Postcondición** | El residente queda identificado y sus datos están disponibles para la creación de la incidencia. |

---

## CU-04 — Derivar incidencia a un vigilante

| Campo | Contenido |
|---|---|
| **Identificador** | CU-04 |
| **Nombre** | Derivar incidencia a un vigilante |
| **Actores** | Operador, Sistema de notificaciones |
| **Precondición** | Existe una incidencia en estado "Abierta" sin vigilante asignado. Hay al menos un vigilante de servicio en la urbanización afectada. |

| | Paso | Acción |
|---|---|---|
| **Secuencia normal** | 1 | El sistema muestra la lista de vigilantes en servicio en la urbanización afectada, indicando cuál está más cercano y si ya atiende otra incidencia. |
| | 2 | El operador selecciona el vigilante más conveniente. |
| | 3 | El sistema envía una alerta a la app móvil del vigilante a través del sistema de notificaciones. |
| | 4 | El vigilante confirma la recepción de la alerta desde su app. |
| | 5 | El sistema actualiza el estado de la incidencia a "Asignada". |

| | Paso | Acción |
|---|---|---|
| **Flujos alternativos** | 1a | Si no hay vigilantes en servicio en esa urbanización, el sistema lo notifica al operador para que tome una decisión manual. El caso de uso termina. |
| | 4a | Si el vigilante no confirma la recepción en menos de 2 minutos, el sistema alerta al operador. El operador selecciona otro vigilante y el caso de uso continúa en el paso 3. |

| Campo | Contenido |
|---|---|
| **Postcondición** | La incidencia queda en estado "Asignada" con un vigilante que ha confirmado la recepción. |

---

## CU-05 — Autoasignar incidencia

| Campo | Contenido |
|---|---|
| **Identificador** | CU-05 |
| **Nombre** | Autoasignar incidencia |
| **Actores** | Vigilante (iniciador) |
| **Precondición** | El vigilante está autenticado en la app móvil y de servicio en una urbanización. |

| | Paso | Acción |
|---|---|---|
| **Secuencia normal** | 1 | El vigilante detecta una anomalía durante su patrulla. |
| | 2 | El vigilante accede a la opción de crear incidencia en la app. |
| | 3 | El vigilante selecciona el tipo de incidencia e introduce una descripción de lo observado. |
| | 4 | El sistema registra automáticamente la fecha, hora y posición GPS del vigilante. |
| | 5 | El vigilante se autoasigna como responsable de atender la incidencia. |
| | 6 | El sistema registra la incidencia con estado "Asignada" y notifica a la central. |

| | Paso | Acción |
|---|---|---|
| **Flujos alternativos** | 6a | Si el vigilante no tiene cobertura, la app almacena los datos localmente y los sincroniza en cuanto se recupere la conexión. El caso de uso termina localmente. |

| Campo | Contenido |
|---|---|
| **Postcondición** | La incidencia queda registrada con estado "Asignada", el vigilante como responsable, y la central ha sido notificada. |
