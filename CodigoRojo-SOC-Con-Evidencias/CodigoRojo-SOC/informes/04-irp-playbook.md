# Plan de respuesta a incidentes y playbook

[← Volver al inicio](../README.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Plan de respuesta a incidentes (IRP)

El siguiente procedimiento establece una propuesta de respuesta para la clínica, tomando como referencia NIST SP 800-61 y NIST CSF 2.0.

| Etapa operativa | Acción | Responsable propuesto |
| :--- | :--- | :--- |
| Preparación | Definir contactos, respaldos y procedimientos. | Líder GRC |
| Detección y análisis | Revisar alertas y determinar su alcance. | Analista SOC |
| Contención | Limitar el impacto y aislar el sistema afectado si corresponde. | Infraestructura y SOC |
| Erradicación | Corregir la causa identificada y revisar configuraciones. | Infraestructura |
| Recuperación | Restaurar y verificar los servicios. | Infraestructura |
| Mejora | Documentar resultados y actualizar procedimientos. | Equipo completo |

### Comunicación y escalamiento

Ante un incidente confirmado se informará al responsable del laboratorio y al líder del equipo. En el escenario ficticio se contempla comunicar el impacto a la dirección de la clínica y evaluar las obligaciones de notificación aplicables según la Ley 81 de 2019 y los canales oficiales del CSIRT Panamá. No se enviarán notificaciones reales por un simulacro académico.

## Playbook de ransomware

```mermaid
flowchart TD
    A[Alerta de seguridad] --> B[Analizar registros]
    B --> C{Incidente confirmado?}
    C -->|No| D[Documentar y cerrar alerta]
    C -->|Si| E[Escalar y contener]
    E --> F[Preservar evidencias]
    F --> G[Corregir la causa]
    G --> H[Recuperar servicios]
    H --> I[Verificar funcionamiento]
    I --> J[Registrar lecciones aprendidas]
```

| Severidad | Acción prevista |
| :--- | :--- |
| Baja | Registrar y observar. |
| Media | Investigar y correlacionar eventos. |
| Alta | Escalar y evaluar la contención. |
| Crítica | Activar el plan de respuesta. |



## Estado de validación

Tres alertas de detección y recuperación de datos de prueba documentadas en el [informe de resultados](06-tabletop-triage.md). La respuesta activa y contención efectiva no están acreditadas.
