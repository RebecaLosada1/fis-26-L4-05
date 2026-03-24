# 9. Definición de Actores del Sistema

## 9.1. Actores Principales

**Empleado (General):** Es el actor base del sistema del que heredan todos los trabajadores de la empresa, permitiendo que todos compartan la funcionalidad común de autenticación para acceder de forma segura a la plataforma.

**Vigilante:** Es el usuario que opera desde la aplicación móvil en campo, encargado de recibir y confirmar alertas, reportar sus movimientos, registrar el kilometraje de los vehículos y cerrar los informes de las incidencias una vez resueltas.

**Operador de Central:** Gestiona la operativa desde la consola web, atendiendo las llamadas de los residentes para identificarles, registrando sus datos si es necesario, y derivando las incidencias manualmente al vigilante que mejor pueda atender el aviso.

**Jefe de Seguridad:** Responsable de configurar los parámetros técnicos de cada urbanización y de planificar los cuadrantes semanales de trabajo, supervisando además que el rendimiento de todo el equipo se ajuste a los objetivos marcados.

**Responsable de RRHH:** Se encarga de la administración del personal, manteniendo sus expedientes al día, gestionando las vacaciones o bajas para bloquear disponibilidad en el cuadrante y consultando el historial de intervenciones para evaluar el desempeño.

**Director General:** Perfil estratégico que accede al sistema principalmente para extraer informes globales de rendimiento, analizando la rentabilidad y la calidad del servicio ofrecido por la empresa en todas sus urbanizaciones.

**Presidente de la Comunidad:** Actor externo que representa al cliente final y tiene acceso restringido al sistema, permitiéndole consultar únicamente el historial de incidencias que han ocurrido en su propia urbanización.

## 9.2. Actores Secundarios

**Sistema de Alarmas:** Dispositivo técnico externo que actúa como sensor de intrusión o de incendios, disparando de forma automática una nueva incidencia en el sistema sin que sea necesaria la intervención humana.

**Reloj del Sistema:** Es un servicio interno de monitorización que controla los tiempos de respuesta; si un vigilante no confirma una alerta en el plazo máximo de 2 minutos, este actor notifica al sistema para que se tome una medida correctiva.

**Sistema de Notificaciones:** Es el servicio técnico que actúa como puente de comunicación, enviando las alertas push a los dispositivos móviles de los vigilantes para que reciban la información de las nuevas incidencias al instante.

**Sistema GPS (Google Maps):** Proveedor de servicios geográficos que aporta al sistema la cartografía y el cálculo de rutas óptimas, facilitando que el vigilante localice y llegue con rapidez al lugar exacto del incidente.