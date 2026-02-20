# Fundamentos de Git

Un sistema de control de versiones (CVS) es una herramienta que registra todos los cambios realizados en un proyecto, permitiendo almacenar versiones en todas sus fases de desarrollo.

!!! info "¿Por qué usar Git?"
    Como indica el material de clase, Git soluciona problemas habituales como cuando dos o más programadores modifican el mismo código generando conflictos, o cuando se necesita mantener versiones de producción y desarrollo en paralelo.

## Ciclo de Trabajo en Git

Basándonos en la Unidad 1 de Entornos de Desarrollo:

1. **Directorio de trabajo**: Donde modificamos nuestros ficheros.
2. **Área de preparación (Staging)**: Donde añadimos cambios con `git add`.
3. **Repositorio**: Donde confirmamos los cambios con `git commit`.

!!! tip "Comandos Útiles"
    *`git status`: Para ver el estado de los ficheros.
    *`git log`: Para ver el historial de confirmaciones.

## Gestión de Ramas y Remotos

Para trabajar con GitHub, utilizamos el comando `git push` para enviar cambios y `git pull` para recibirlos.

!!! warning "Importante"
    Antes de borrar una rama con `git branch -d`, asegúrate de haber fusionado (`merge`) los cambios importantes para no perder información.

![Flujo de trabajo de Git](./img/git_flow.png)