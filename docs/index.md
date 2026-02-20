# Fundamentos de Git

El control de versiones es una herramienta que registra todos los cambios realizados en un proyecto, permitiendo recuperar versiones específicas y trabajar en equipo sin conflictos.

!!! abstract "Sistemas de Control de Versiones (CVS)"
    Git es un sistema distribuido que gestiona el histórico de cambios, facilitando la colaboración entre múltiples programadores en un mismo código.

## Comandos Esenciales

Basado en la guía de clase, estos son los comandos de flujo de trabajo:

* **Configuración**: `git config --global user.name "Tu Nombre"`
* **Preparación**: `git add .` (Añade los ficheros al área de preparación).
* **Confirmación**: `git commit -m "Mensaje"` (Guarda los cambios en el repositorio).
* **Sincronización**: `git push` y `git pull` para interactuar con repositorios remotos como GitHub.

!!! success "Gestión de Ramas"
    El uso de ramas (`git branch`) permite mantener una versión de producción estable mientras se desarrollan nuevas funcionalidades en paralelo.

!!! warning "Conflictos"
    Cuando dos programadores modifican la misma línea, Git genera un conflicto que debe ser resuelto manualmente antes de realizar el *merge*.