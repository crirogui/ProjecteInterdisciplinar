# Diagrama de Clases

El diagrama de clases es un tipo de diagrama estático que describe la estructura de un sistema mostrando sus clases, atributos, operaciones y las relaciones entre los objetos. Según los apuntes, es la base para la construcción del software.

!!! info "¿Qué es una Clase?"
    Una clase es una unidad básica que encapsula estado (atributos) y comportamiento (operaciones). En el modelo, se utiliza para representar conceptos del mundo real o del dominio del software.

## Anatomía de una Clase

Una clase se representa mediante un rectángulo dividido en tres áreas:

1. **Nombre de la clase**: Identificador de la entidad.
2. **Atributos**: Propiedades o datos (ej. `- nombre: String`).
3. **Operaciones**: Funciones o métodos (ej. `+ calcularTotal()`).

!!! abstract "Clases Abstractas"
    Una clase abstracta es aquella que no puede tener instancias (objetos) directos. En UML, se reconoce porque su nombre aparece en *cursiva* o lleva la etiqueta `{abstract}`.

## Relaciones entre Clases

Para que el sistema funcione, las clases deben interactuar mediante distintos tipos de conexiones:

* **Asociación**: Una relación estructural básica entre dos clases.
* **Generalización (Herencia)**: Relación "es un", donde una subclase hereda de una superclase.
* **Agregación y Composición**: Relaciones de "todo-parte", donde una clase contiene a otra.

!!! note "Interfaces"
    Una interfaz es una colección de operaciones que representan servicios ofrecidos por una clase o componente. Se representa con el estereotipo `<<interface>>` y, a diferencia de las clases, no tiene atributos.

![Estructura de Clases UML](./img/clases.png)

### Ejemplo de Estructura (Python)

```python
class Factura:
    """
    Ejemplo de implementación de una clase Factura con sus atributos y métodos.
    """
    def __init__(self, numero: int, importe: float):
        self.numero = numero
        self.importe = importe

    def imprimir_resumen(self):
        print(f"Factura {self.numero}: {self.importe}€")