## 15. Modelado Conceptual del Dominio enriquecido con operaciones

Aquí está incluido el diagrama de clases enriquecido con el modelo conceptual del dominio. Se han incorporado las operaciones necesarias para dar soporte a los mensajes enviados en el modelado de la interacción analizado en el punto 14.

A partir de los diagramas de secuencia, las operaciones que deben integrarse en las respectivas clases del modelo son:

* **Clase `Sistema`** (como controlador o fachada):
    * `iniciarActualizacion()`
    * `introducirKilometros(km: int)`
    * `confirmar()`
* **Clase `Patrulla`**:
    * `iniciarActualizacion()`
    * `estaEnCurso(): boolean`
* **Clase `Vehiculo`**:
    * `getNumeroActualizaciones(turnoActual: Turno): int`
    * `getUltimaActualizacion(): ActualizacionDeKilometraje`
    * `introducirKilometros(km: int): void`
    * `confirmar(): void`



![modelado dominio op](../images/DomainConceptualModel.png)


**MODIFICACIÓN: AÑADIDO EL CASO DE USO 36: AÑADIR URBANIZACIÓN.
* **Clase `Sistema` ** (como controlador o fachada):
    * `introducirDatos()`
    * `confirmar()`
* **Clase `URBANIZACIÓN`**:
    * `vinculaContrato()`
    * `añadirZonaComún`
    * `creaUrbanización`

![modelado dominio op](../images/Domain_conceptual_model_class_diagram.png)