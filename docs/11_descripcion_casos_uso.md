# 11. Descripción Textual de los Casos de Uso para Crear Incidencias

---

## CU-01: Abrir Incidencia

| Campo | Descripción |
|---|---|
| **Identificador** | CU-01 |
| **Nombre** | Abrir Incidencia |
| **Actores** | Operador |
| **Descripción** | El operador crea una nueva incidencia en el sistema a partir de una llamada de un residente o de una persona externa. |
| **Precondiciones** | El operador ha iniciado sesión en el sistema. Existe al menos una urbanización configurada en el sistema. |
| **Postcondiciones** | Se registra una nueva incidencia en el sistema con estado «Abierta». |

### Escenario Principal (Éxito)

| Paso | Actor | Acción |
|---|---|---|
| 1 | Operador | Recibe una llamada entrante y accede al formulario de nueva incidencia. |
| 2 | Sistema | Muestra el formulario de apertura de incidencia. |
| 3 | Operador | Ejecuta el caso de uso **CU-02 Identificar Residente** para asociar al llamante. |
| 4 | Sistema | Rellena automáticamente los campos de urbanización y dirección a partir del residente identificado. |
| 5 | Operador | Selecciona el tipo de incidencia (alarma de intrusión, alarma de humo, accidente, problema de causa natural, solicitud de asistencia general, otro) y añade una descripción libre del problema. |
| 6 | Operador | Confirma la apertura de la incidencia. |
| 7 | Sistema | Registra la incidencia con fecha y hora actuales, identificador único y estado «Abierta», y muestra la ficha de la incidencia creada. |
| 8 | Operador | Ejecuta el caso de uso **CU-04 Derivar Incidencia a un Vigilante**. |

### Escenario Alternativo A: El llamante no es residente registrado

| Paso | Actor | Acción |
|---|---|---|
| 3a | Operador | Ejecuta CU-02 pero el sistema no encuentra al llamante (p. ej. visita, repartidor). |
| 3b | Operador | Introduce manualmente los datos del llamante (nombre y teléfono) como datos opcionales. |
| 3c | Operador | Introduce manualmente la urbanización y dirección del incidente. |
| 4–8 | | Continúa como en el escenario principal desde el paso 5. |

### Escenario Alternativo B: El residente no está registrado pero se identifica durante la llamada

| Paso | Actor | Acción |
|---|---|---|
| 3a | Operador | El sistema no encuentra al llamante. El residente indica que vive en la urbanización. |
| 3b | Operador | Ejecuta **CU-03 Registrar Datos Residente** para dar de alta al nuevo residente. |
| 3c | Sistema | Completa automáticamente los campos de urbanización y dirección con los datos recién registrados. |
| 4–8 | | Continúa como en el escenario principal desde el paso 5. |

### Escenario Alternativo C: Fallo al guardar la incidencia

| Paso | Actor | Acción |
|---|---|---|
| 7a | Sistema | Detecta un error al persistir la incidencia (p. ej. pérdida de conexión con la base de datos). |
| 7b | Sistema | Muestra un mensaje de error indicando que no se ha podido guardar la incidencia y solicita reintentar. |
| 7c | Operador | Reintenta la confirmación. Si el error persiste, anota la incidencia de forma manual para registrarla después. |

---

## CU-02: Identificar Residente

| Campo | Descripción |
|---|---|
| **Identificador** | CU-02 |
| **Nombre** | Identificar Residente |
| **Actores** | Operador |
| **Descripción** | El sistema intenta identificar automáticamente al llamante mediante su número de teléfono. Si no es posible, el operador realiza una búsqueda manual. |
| **Precondiciones** | El operador ha iniciado sesión. Se ha iniciado el proceso de apertura de incidencia (CU-01). |
| **Postcondiciones** | El llamante queda asociado a la incidencia, bien como residente registrado, bien como llamante externo con datos mínimos. |

### Escenario Principal (Éxito — Identificación automática)

| Paso | Actor | Acción |
|---|---|---|
| 1 | Sistema | Captura el número de teléfono entrante de la llamada en curso. |
| 2 | Sistema | Busca el número en la base de datos de residentes (incluyendo todos los teléfonos asociados a cada vivienda). |
| 3 | Sistema | Encuentra una coincidencia y muestra al operador el nombre del residente, su dirección y la urbanización. |
| 4 | Operador | Confirma que el residente mostrado corresponde al llamante. |
| 5 | Sistema | Asocia el residente a la incidencia en curso y retorna al flujo de CU-01. |

### Escenario Alternativo A: El número no está registrado — búsqueda manual

| Paso | Actor | Acción |
|---|---|---|
| 2a | Sistema | No encuentra el número en la base de datos. Notifica al operador. |
| 3a | Operador | Busca manualmente al residente por nombre o dirección usando el buscador del sistema. |
| 4a | Sistema | Muestra los resultados de la búsqueda. |
| 4b | Operador | Selecciona al residente correcto de la lista. |
| 4c | Operador | Opcionalmente, registra el nuevo número de teléfono en el perfil del residente. |
| 5 | Sistema | Asocia el residente a la incidencia y retorna al flujo de CU-01. |

### Escenario Alternativo B: El número no está registrado y el llamante no es residente

| Paso | Actor | Acción |
|---|---|---|
| 2a | Sistema | No encuentra el número en la base de datos. |
| 3a | Operador | Realiza la búsqueda manual sin resultado. El llamante confirma que no es residente. |
| 4a | Operador | Indica al sistema que el llamante es externo e introduce nombre y teléfono de forma libre. |
| 5 | Sistema | Marca la incidencia como originada por llamante externo y retorna al flujo de CU-01. |

### Escenario Alternativo C: Número asociado a múltiples residentes (teléfono compartido)

| Paso | Actor | Acción |
|---|---|---|
| 3a | Sistema | Encuentra el número asociado a más de una vivienda o residente (p. ej. teléfono de portería). |
| 4a | Sistema | Muestra la lista de residentes asociados a ese número. |
| 4b | Operador | Confirma con el llamante su identidad y selecciona el residente correcto de la lista. |
| 5 | Sistema | Asocia el residente seleccionado a la incidencia y retorna al flujo de CU-01. |

---

## CU-03: Registrar Datos Residente

| Campo | Descripción |
|---|---|
| **Identificador** | CU-03 |
| **Nombre** | Registrar Datos Residente |
| **Actores** | Operador |
| **Descripción** | El operador registra en el sistema los datos de un nuevo residente que no estaba previamente dado de alta, generalmente durante la atención de una llamada. Este caso de uso extiende a CU-02. |
| **Precondiciones** | El operador ha iniciado sesión. CU-02 ha determinado que el llamante no está registrado. |
| **Postcondiciones** | El nuevo residente queda registrado en el sistema y asociado a su vivienda y urbanización. |

### Escenario Principal (Éxito)

| Paso | Actor | Acción |
|---|---|---|
| 1 | Operador | Accede al formulario de alta de residente desde la pantalla de identificación (CU-02). |
| 2 | Sistema | Muestra el formulario con los campos: nombre completo, DNI/NIE, urbanización, dirección (vivienda), y lista de teléfonos de contacto. |
| 3 | Operador | Rellena los datos proporcionados por el llamante durante la llamada. |
| 4 | Operador | Confirma el alta. |
| 5 | Sistema | Valida que el DNI/NIE no esté ya registrado y que la vivienda indicada pertenece a la urbanización seleccionada. |
| 6 | Sistema | Crea el registro del residente y muestra confirmación. Retorna al flujo de CU-02 con el nuevo residente ya identificado. |

### Escenario Alternativo A: El DNI/NIE ya existe en el sistema

| Paso | Actor | Acción |
|---|---|---|
| 5a | Sistema | Detecta que el DNI/NIE introducido ya corresponde a un residente registrado. |
| 5b | Sistema | Avisa al operador mostrando los datos del residente existente. |
| 5c | Operador | Comprueba si se trata del mismo residente (posible error de búsqueda previa) y, en ese caso, lo selecciona directamente. En caso contrario, revisa los datos con el llamante. |

### Escenario Alternativo B: La vivienda ya tiene residente asignado

| Paso | Actor | Acción |
|---|---|---|
| 5a | Sistema | Detecta que la dirección indicada ya tiene asignado otro residente activo. |
| 5b | Sistema | Avisa al operador de la situación. |
| 5c | Operador | Confirma con el llamante que se ha producido un cambio de residencia o un error, y decide si procede dar de baja al residente anterior o registrar ambos en la misma vivienda. |
| 6 | Sistema | Actualiza el registro conforme a la decisión del operador. |

### Escenario Alternativo C: Datos incompletos durante la llamada

| Paso | Actor | Acción |
|---|---|---|
| 3a | Operador | El llamante no dispone en ese momento de su DNI/NIE u otro campo obligatorio. |
| 3b | Operador | Registra los datos disponibles marcando los campos pendientes como «por completar». |
| 6a | Sistema | Crea el registro con estado «incompleto» y retorna al flujo de CU-02. El operador deberá completar el registro posteriormente. |

---

## CU-04: Derivar Incidencia a un Vigilante

| Campo | Descripción |
|---|---|
| **Identificador** | CU-04 |
| **Nombre** | Derivar Incidencia a un Vigilante |
| **Actores** | Operador, Sistema GPS, Sistema de Notificaciones |
| **Descripción** | Una vez abierta la incidencia, el operador selecciona un vigilante de servicio en la urbanización afectada y el sistema le envía la alerta a su dispositivo móvil. |
| **Precondiciones** | Existe una incidencia en estado «Abierta» (CU-01 completado). Hay al menos un vigilante de servicio en la urbanización afectada. |
| **Postcondiciones** | La incidencia queda en estado «Asignada» y el vigilante seleccionado recibe la notificación en su dispositivo móvil. |

### Escenario Principal (Éxito)

| Paso | Actor | Acción |
|---|---|---|
| 1 | Operador | Accede a la pantalla de asignación de vigilante desde la ficha de la incidencia. |
| 2 | Sistema | Consulta al Sistema GPS la posición actual de los vigilantes de servicio en esa urbanización. |
| 3 | Sistema | Muestra la lista de vigilantes disponibles, ordenados por proximidad, indicando si alguno está atendiendo ya otra incidencia. |
| 4 | Operador | Selecciona al vigilante más conveniente. |
| 5 | Sistema | Envía la alerta al móvil del vigilante a través del Sistema de Notificaciones (dirección, tipo de incidencia y datos del residente si los hay). |
| 6 | Sistema | Registra la hora de asignación y actualiza el estado de la incidencia a «Asignada». |
| 7 | Vigilante | Confirma la recepción de la alerta desde su app (CU — Confirmar Recepción de Alerta). |
| 8 | Sistema | Registra la confirmación y notifica al operador. |

### Escenario Alternativo A: El vigilante no confirma en el tiempo límite (2 minutos)

| Paso | Actor | Acción |
|---|---|---|
| 7a | Sistema | Transcurridos 2 minutos sin confirmación del vigilante, activa una alerta visible en la pantalla del operador. |
| 7b | Operador | Selecciona un vigilante alternativo de la lista y repite el proceso desde el paso 5. |
| 7c | Sistema | Registra el cambio de asignación y envía la nueva notificación. |

### Escenario Alternativo B: No hay vigilantes disponibles en la urbanización

| Paso | Actor | Acción |
|---|---|---|
| 3a | Sistema | Comprueba que no hay ningún vigilante de servicio en la urbanización en ese momento (p. ej. turno sin cobertura por incidencia de planificación). |
| 3b | Sistema | Informa al operador de la situación. |
| 3c | Operador | Contacta con el Jefe de Seguridad para gestionar una asignación extraordinaria o registra la incidencia como «Pendiente de asignación». |

### Escenario Alternativo C: Todos los vigilantes disponibles están atendiendo otra incidencia

| Paso | Actor | Acción |
|---|---|---|
| 3a | Sistema | Indica en la lista que todos los vigilantes tienen el estado «Ocupado». |
| 3b | Operador | Valora la urgencia y puede asignar igualmente el vigilante menos ocupado o contactar con el Jefe de Seguridad. |
| 4–8 | | Continúa como en el escenario principal. El sistema registra que el vigilante fue asignado estando ocupado. |

### Escenario Alternativo D: Fallo del Sistema de Notificaciones

| Paso | Actor | Acción |
|---|---|---|
| 5a | Sistema | El Sistema de Notificaciones devuelve un error y no puede entregar la alerta al móvil del vigilante. |
| 5b | Sistema | Notifica al operador del fallo de envío. |
| 5c | Operador | Contacta con el vigilante por vía telefónica directa e indica la incidencia manualmente. |
| 6 | Sistema | Registra la incidencia como asignada con nota de «Notificación manual». |

---

## CU-05: Autoasignar Incidencia

| Campo | Descripción |
|---|---|
| **Identificador** | CU-05 |
| **Nombre** | Autoasignar Incidencia |
| **Actores** | Vigilante, Sistema GPS |
| **Descripción** | Un vigilante que detecta una anomalía durante su patrulla abre una nueva incidencia desde su app y se la asigna a sí mismo para acudir al lugar. |
| **Precondiciones** | El vigilante tiene sesión iniciada en la app móvil. El vigilante está de servicio en la urbanización en ese momento. |
| **Postcondiciones** | Se crea una nueva incidencia en estado «Asignada» con el vigilante como responsable y la posición GPS registrada. |

### Escenario Principal (Éxito)

| Paso | Actor | Acción |
|---|---|---|
| 1 | Vigilante | Detecta una anomalía durante la patrulla y accede a la opción «Notificar anomalía» en su app. |
| 2 | Sistema | Captura automáticamente la posición GPS actual del vigilante y la hora. |
| 3 | Vigilante | Selecciona el tipo de incidencia, introduce una descripción breve y confirma la autoasignación. |
| 4 | Sistema | Crea la incidencia con estado «Asignada», vinculada al vigilante, y la registra en la central. |
| 5 | Sistema | Notifica a la central (operador) de la incidencia autoasignada para que quede informada. |
| 6 | Vigilante | Se desplaza al lugar e inicia el proceso de atención de la incidencia. |

### Escenario Alternativo A: Sin cobertura GPS en el momento de la detección

| Paso | Actor | Acción |
|---|---|---|
| 2a | Sistema | No puede obtener la posición GPS del vigilante. |
| 2b | Sistema | Notifica al vigilante que no se ha podido capturar la posición. |
| 3a | Vigilante | Introduce manualmente la ubicación aproximada (p. ej. nombre de la calle o zona dentro de la urbanización). |
| 4–6 | | Continúa como en el escenario principal. La incidencia se registra sin coordenadas GPS precisas. |

### Escenario Alternativo B: Sin cobertura de red en el momento de la notificación

| Paso | Actor | Acción |
|---|---|---|
| 4a | Sistema | La app no puede enviar la incidencia al servidor por falta de cobertura. |
| 4b | Sistema | Almacena la incidencia en la memoria local del dispositivo con estado «Pendiente de sincronización». |
| 4c | Sistema | En cuanto se recupera la cobertura, sincroniza la incidencia con el servidor automáticamente. |
| 5–6 | | Continúa como en el escenario principal una vez sincronizada. |

### Escenario Alternativo C: El vigilante cancela antes de confirmar

| Paso | Actor | Acción |
|---|---|---|
| 3a | Vigilante | Revisa la situación y determina que no es necesario abrir incidencia (p. ej. falsa alarma). |
| 3b | Vigilante | Cancela el formulario. |
| 4a | Sistema | No crea ninguna incidencia. No se genera ningún registro. |

---

## CU-06: Abrir Incidencia (Auto)

| Campo | Descripción |
|---|---|
| **Identificador** | CU-06 |
| **Nombre** | Abrir Incidencia (Auto) |
| **Actores** | Sistema de Alarmas, Sistema de Notificaciones |
| **Descripción** | El Sistema de Alarmas detecta el disparo de una alarma (intrusión, humo o pánico) en una vivienda o zona común y genera automáticamente una incidencia en el sistema sin intervención humana. |
| **Precondiciones** | La alarma está registrada en el sistema con su identificador, tipo, vivienda o coordenadas GPS asociadas, y su conexión con la central está activa. |
| **Postcondiciones** | Se crea una incidencia en estado «Abierta» con el tipo correspondiente, la vivienda o ubicación afectada y la hora del disparo. El operador de turno recibe una notificación. |

### Escenario Principal (Éxito — Alarma de vivienda)

| Paso | Actor | Acción |
|---|---|---|
| 1 | Sistema de Alarmas | Detecta el disparo de una alarma en una vivienda y envía la señal al sistema con el identificador de la alarma, el tipo (intrusión / humo / pánico) y la marca temporal. |
| 2 | Sistema | Identifica la vivienda y el residente asociados al identificador de la alarma. |
| 3 | Sistema | Crea automáticamente una nueva incidencia con: tipo de alarma, dirección de la vivienda, urbanización, fecha y hora del disparo y origen «Automático». |
| 4 | Sistema | Notifica al operador de turno a través del Sistema de Notificaciones con un aviso visual y sonoro en la pantalla de la central. |
| 5 | Operador | Recibe la notificación, revisa la incidencia creada automáticamente y ejecuta CU-04 para derivarla a un vigilante. |

### Escenario Alternativo A: Alarma perimetral en zona común

| Paso | Actor | Acción |
|---|---|---|
| 1a | Sistema de Alarmas | Detecta el disparo de una alarma perimetral en una zona común de la urbanización. |
| 2a | Sistema | Identifica la alarma por su identificador y obtiene sus coordenadas GPS registradas, así como la urbanización a la que pertenece. |
| 3a | Sistema | Crea la incidencia con tipo «Alarma perimetral», coordenadas GPS de la alarma y urbanización. No hay residente asociado. |
| 4–5 | | Continúa como en el escenario principal. |

### Escenario Alternativo B: La alarma no está registrada en el sistema

| Paso | Actor | Acción |
|---|---|---|
| 2a | Sistema | No encuentra el identificador de la alarma en la base de datos. |
| 2b | Sistema | Crea igualmente una incidencia de tipo «Alarma desconocida» con el identificador recibido, sin vivienda ni residente asociados, y la hora del disparo. |
| 4a | Sistema | Notifica al operador indicando que la alarma no está registrada. |
| 5a | Operador | Investiga manualmente el origen de la alarma e intenta localizar la vivienda afectada. Actualiza la incidencia con los datos encontrados y ejecuta CU-04. |

### Escenario Alternativo C: Fallo en la conexión con el Sistema de Alarmas

| Paso | Actor | Acción |
|---|---|---|
| 1a | Sistema de Alarmas | Intenta enviar la señal pero la conexión con el sistema está caída. |
| 1b | Sistema de Alarmas | La señal no llega al sistema; no se genera ninguna incidencia automática. |
| — | Residente | El residente o un tercero detecta el disparo y llama a la central. |
| — | Operador | El operador crea la incidencia manualmente mediante CU-01. |

### Escenario Alternativo D: Disparo de alarma duplicado (múltiples señales del mismo sensor)

| Paso | Actor | Acción |
|---|---|---|
| 1a | Sistema de Alarmas | Envía múltiples señales del mismo identificador de alarma en un intervalo muy corto de tiempo. |
| 2a | Sistema | Detecta que ya existe una incidencia abierta vinculada a esa alarma. |
| 2b | Sistema | Descarta las señales duplicadas y registra únicamente un aviso adicional en la incidencia ya existente, sin crear incidencias redundantes. |

## CU-10: Registrar resolución de incidencias

| Campo | Descripción |
|---|---|
| **Identificador** | CU-10 |
| **Nombre** |Registrar resolución de incidencias |
| **Actores** | Vigilante |
| **Descripción** | El Vigilante marca la incidencia como resuelta y rellena los campos necesarios. |
| **Precondiciones** | Existencia de una incidencia abierta y el actor vigilante está correctamente autenticado. |
| **Postcondiciones** | Se cierra correctamente la incidencia y se almacenan los datos en el historial de incidencias. |

### Escenario Principal (Éxito — Registro exitoso)

| Paso | Actor | Acción |
|---|---|---|
| 1 | Vigilante | Vigilante marca la opción de terminar incidencia. |
| 2 | Sistema | Muestra los campos a rellenar sobre dicha incidencia . |
| 3 | Vigilante | El vigilante rellena los campos con los datos correctamente. |
| 4 | Sistema | Se pide confirmación al usuario. |
| 5 | Vigilante | El usuario comprueba que los datos son correctos y pulsa en confirmar. |
| 6 | Sistema | Se almacenan los datos y se añaden al historial de incidencias. |

### Escenario Alternativo A: Datos erroneos introducidos

| Paso | Actor | Acción |
|---|---|---|
| 1-4 | Vigilante y Sistema | Flujo normal de acontecimientos. |
| 5a | Vigilante | Se da cuenta de que los datos introducidos no son correctos y le da a cancelar. Vuelve al paso 2. |
| 2-6 | Sistema y Vigilante | Continúa como en el escenario principal. |

### Escenario Alternativo B: Cancelación de la operación

| Paso | Actor | Acción |
|---|---|---|
| 1-2 | Vigilante y Sistema | Flujo normal de acontecimientos. |
| 3a | Vigilante | El usuario cancela la operación y finaliza el caso de uso. |

