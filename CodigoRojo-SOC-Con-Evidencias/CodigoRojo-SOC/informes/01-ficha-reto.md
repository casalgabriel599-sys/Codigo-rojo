# Ficha del reto y planificación

[← Volver al inicio](../README.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Planteamiento del problema

La clínica necesita detectar comportamientos anormales antes de que un incidente comprometa la información de los pacientes. Sin registros centralizados y procedimientos de respuesta, identificar el origen y el alcance de un problema resulta más complicado.

### Pregunta esencial

> ¿Cómo detectar un ransomware antes de que cifre los datos críticos de un hospital?

### Criterio de éxito del reto

Detectar al menos tres precursores de ransomware en menos de cinco minutos, aplicar al menos una respuesta activa, documentar un playbook y comprobar la restauración desde una copia de seguridad. Estos son objetivos de la guía, no resultados alcanzados.

## Objetivos

### Objetivo general

Implementar un esquema de detección y respuesta en endpoints mediante Wazuh y Sysmon, orientado a reducir el impacto de posibles incidentes de ransomware sobre los activos críticos de la clínica.

### Objetivos específicos

- Identificar y clasificar los activos según su criticidad.
- Centralizar los registros de seguridad de Windows.
- Evaluar el monitoreo de integridad de archivos (FIM).
- Configurar y validar tres reglas de detección defensiva.
- Configurar y validar al menos una respuesta activa, acompañada de un procedimiento de contención.
- Elaborar un playbook de ransomware.
- Verificar la recuperación desde copias de seguridad y registrar los tiempos obtenidos.

## Alcance y limitaciones

El alcance se concentra en la protección de endpoints, el monitoreo de eventos y la respuesta ante incidentes dentro de un laboratorio académico autorizado.

### Adaptaciones de la infraestructura

- Se utilizó **Ubuntu Desktop** en lugar de Ubuntu Server.
- FortiGate no fue implementado. Por tanto, no se presentan configuraciones, pruebas ni resultados de este firewall.
- La versión de Ubuntu y los demás componentes instalados quedan sujetos a verificación mediante evidencias.

La ausencia de FortiGate representa una diferencia respecto al núcleo común solicitado por el docente y limita la validación de la seguridad perimetral.

## Metodología de trabajo

Se utiliza el Aprendizaje Basado en Retos (ABR), según la guía de la asignatura.

| Fase | Actividades |
| :--- | :--- |
| Involucrar | Analizar el escenario, formular la pregunta esencial y definir el alcance. |
| Investigar | Identificar activos, riesgos y herramientas; evaluar la postura inicial. |
| Actuar | Implementar controles, verificar alertas y evaluar la respuesta. |
| Reflexionar | Registrar decisiones, dificultades y aprendizajes durante el proyecto. |

## Matriz RACI

Distribución propuesta de responsabilidades. Los nombres y funciones definitivos deben confirmarse con el equipo.

| Actividad | Infraestructura | Analista SOC | Líder GRC |
| :--- | :---: | :---: | :---: |
| Configuración del laboratorio | R/A | C | I |
| Monitoreo de eventos | C | R/A | I |
| Inventario y criticidad | R | C | A |
| Respuesta a incidentes | C | R | A |
| Documentación y comunicación | C | C | R/A |

**Leyenda:** R = responsable de ejecutar; A = responsable de aprobar; C = consultado; I = informado.



## Avance documentado

[Implementación](10-implementacion.md), [inventario](02-inventario.md) y [recuperación](06-tabletop-triage.md) incluyen las capturas recibidas. La matriz RACI sigue propuesta y requiere nombres y aprobación.
