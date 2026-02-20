# Diagrama de Casos de Uso

El diagrama de casos de uso describe "qué" hace el sistema desde el punto de vista de un observador externo. Según los materiales del curso, es fundamental para detectar errores de diseño antes de la implementación, funcionando como los "planos de una casa".

!!! info "Definición Técnica"
    Un caso de uso representa una unidad de funcionalidad que el sistema realiza y que proporciona un resultado observable y de valor para un actor específico.

## Componentes Principales

* **Actores**: Representan roles externos (Usuarios, otros Sistemas o incluso el Tiempo).
* **Casos de Uso**: Funcionalidades o servicios que el sistema ofrece.
* **Sistema**: El límite que separa las funcionalidades internas de los entes externos.

!!! tip "Dato Clave: Actores"
    Un actor no es necesariamente una persona física, sino un **rol** que interactúa con el sistema. Por ejemplo, en el sistema de gestión de notas, tanto el "Professor" como el "Alumne" son actores con permisos distintos.

## Relaciones entre Casos de Uso

Las relaciones permiten estructurar la funcionalidad para evitar redundancias:

* **Include (Incluir)**: Indica que un caso de uso base requiere obligatoriamente de otro para completarse.
* **Extend (Extender)**: Indica una funcionalidad opcional que solo ocurre bajo ciertas condiciones.
* **Generalización**: Se utiliza para representar herencia entre actores o entre casos de uso.

!!! success "Ejemplo: Sistema de Notas"
    En un flujo real, el caso de uso **"Introducir Notes"** tiene una relación de tipo **Include** con el caso de uso **"Autenticar"**, ya que es obligatorio estar identificado para operar.

!!! failure "Error a Evitar"
    No utilices los diagramas de casos de uso para representar el orden de los pasos (algoritmos). Para eso se utilizan los diagramas de secuencia o de actividad.

![Diagrama de Casos de Uso](./img/casosuso.png)

---
[Referencia oficial: Especificación OMG UML](https://www.uml.org/)