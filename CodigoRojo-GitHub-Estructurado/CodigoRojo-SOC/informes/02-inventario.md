# Inventario de activos y análisis de riesgos

[← Volver al inicio](../README.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Inventario de activos

Inventario preliminar del escenario ficticio, no un registro de equipos verificados.

| Activo | Tipo | Criticidad propuesta | Justificación |
| :--- | :--- | :---: | :--- |
| Expedientes médicos | Información | Crítica | Contienen información sensible. |
| Copias de seguridad | Información | Crítica | Permiten recuperar los datos. |
| Servidor de archivos | Infraestructura | Alta | Mantiene disponibles los documentos. |
| Ubuntu Desktop | Sistema operativo | Alta | Plataforma de trabajo del laboratorio. |
| Wazuh | Software | Alta | Centraliza y analiza eventos. |
| Sysmon | Software | Alta | Aporta registros del endpoint. |
| Equipos administrativos | Hardware | Media | Apoyan las operaciones de la clínica. |

### Tríada CIA

- **Confidencialidad:** evitar accesos no autorizados a los expedientes.
- **Integridad:** preservar la exactitud de la información y detectar cambios indebidos.
- **Disponibilidad:** mantener accesibles los servicios y recuperar los datos cuando sea necesario.

## Análisis de riesgos

La siguiente tabla contiene una valoración preliminar del escenario. Los niveles deberán revisarse de acuerdo con los hallazgos del laboratorio.

| Riesgo | Consecuencia | Nivel propuesto |
| :--- | :--- | :---: |
| Ransomware | Interrupción de servicios | Crítico |
| Pérdida de respaldos | Dificultad para recuperar datos | Crítico |
| Accesos no autorizados | Exposición de información | Alto |
| Cambios indebidos de archivos | Pérdida de integridad | Alto |
| Software desactualizado | Exposición a vulnerabilidades | Alto |
| Configuración insegura | Incremento de la superficie de riesgo | Alto |


