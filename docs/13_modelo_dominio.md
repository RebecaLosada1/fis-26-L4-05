# Modelo de Dominio – Explicación del Diseño

## 1. Visión General

El núcleo del sistema gira en torno a la clase **Incidencia**, que conecta los distintos elementos del sistema (personas, urbanizaciones, vigilantes y alarmas).

---

## 2. Jerarquía de Personas

### Clase `Persona`

Se introduce como superclase para representar atributos comunes:

- dni  
- nombreCompleto  
- telefono  

### Justificación
Evita duplicación entre:
- residentes
- empleados  

Y permite modelar correctamente a cualquier persona que interactúe con el sistema (incluyendo notificadores de incidencias externos).

---

### Subclases

#### `Residente`

Representa a los habitantes de una vivienda.

- Se relaciona con `Vivienda`
- Puede notificar incidencias

---

#### `Empleado`

Incluye información laboral:

- fechaNacimiento  
- domicilio  
- categoriaProfesional  
- fechaAlta  
- estado  

---

#### Especialización de Empleado

##### `Vigilante`
- Atributo: `habilitacionActiva`
- Atiende incidencias
- Trabaja en patrullas

##### `OperadorCentral`
- Gestiona incidencias desde la central

---

## 3. Estructura Territorial

### `Urbanizacion`

Representa el entorno donde se presta el servicio:

- id, nombre, dirección  
- número de viviendas  
- contrato  

### Relaciones:
- Contiene viviendas  
- Tiene incidencias  
- Tiene alarmas perimetrales  

---

### `Vivienda`

Unidad residencial:

- id  
- número  

### Relaciones:
- Pertenece a una urbanización  
- Tiene residentes  
- Puede tener alarmas  

---

## 4. Gestión de Incidencias

### `Incidencia` (CLASE CENTRAL)

Contiene toda la información relevante del evento:

- tipo  
- fechas  
- descripción  
- ubicación  
- resolución  

### Relaciones:

- Ocurre en una urbanización  
- Es gestionada por un operador  
- Es atendida por un vigilante  
- Puede ser notificada por una persona  
- Puede ser generada por una alarma  

### Justificación
Es el núcleo del sistema, ya que conecta:
- operación (vigilantes)
- gestión (operadores)
- clientes (residentes)
- infraestructura (alarmas)

---

## 5. Sistema de Alarmas

### `Alarma` (superclase)

- id  
- tipo
- coordenadaGPS  

---

#### Subclases

##### `AlarmaVivienda`
- Asociada a una vivienda  

##### `AlarmaPerimetral`
- Asociada a una zona perimetral  

##### `AlarmaZonaComun`
- Asociada a una zona común (piscina, polideportivo, etc)

### Justificación
Uso de herencia para distinguir:
- alarmas internas (viviendas)
- alarmas externas (zonas comunes y perimetrales)

---

## 6. Operativa del Servicio

### `Patrulla`

Agrupa a un vigilante y un vehiculo y se asocia a un turno

-idPatrulla 

### `Turno`

Define el periodo de trabajo:

- fecha  
- horaInicio  
- horaFin  

### Relaciones:

- Una patrulla se asigna a un turno  
- Un turno se desarrolla en una urbanización 

---

### `Vehiculo`

- matrícula  
- marca, modelo  
- kilometraje  
- estado  

### Relación:

- Se asigna a patrullas  

---

## 7. Enumeraciones

El uso de enumeraciones mejora la claridad y evita errores.

### `TipoIncidencia`

- Intrusión  
- Humo  
- Accidente  
- CausaNatural  
- SolicitudAsistencia  

---

### `EstadoVehiculo`

- Disponible  
- Ocupado  
- Inoperativo  

---

### `EstadoLaboral`

- Activo  
- Baja  
- Vacaciones  
- Excedencia  
- Baja Medica

---

### `TipoAlarma`

- Intrusión  
- Humo  

---

## 8. Tipos de Datos

### `Fecha` y `DataTime`

Se han definido como tipos propios para:

- Representar fechas  
- Representar tiempo con mayor precisión  

---

## 9. Decisiones de Diseño Importantes

- Uso de generalización (`Persona`) para evitar duplicidad  
- Incidencia como clase central del sistema  
- Uso de enumeraciones para mayor consistencia  
- Separación de tipos de alarma mediante herencia  

---

## 10. Diagrama:

El diagrama final se puede consultar en la siguiente imagen:

![modelo_dominio](../images/modeloDominioEntrega3.jpg)

