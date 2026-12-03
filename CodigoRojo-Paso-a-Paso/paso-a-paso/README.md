# Código Rojo — Guía paso a paso

**Clínica Santa Lucía | Técnicas de Seguridad Informática I (EID1067)**  
ITSE · Reto 1 · 2026

Esta carpeta complementa los informes del proyecto. Organiza el procedimiento técnico por fases y enlaza las capturas en cada apartado. Puede abrirse de forma independiente en GitHub.

> Alcance: Ubuntu Desktop, Windows Server 2022, Wazuh, Sysmon, Docker, GLPI y recuperación de respaldos. FortiGate no se utilizó.

## Índice de la guía

| Fase | Documento |
| --- | --- |
| 01 | [Infraestructura y servicios](01-infraestructura.md) |
| 02 | [Wazuh, Sysmon y agente Windows](02-wazuh-sysmon.md) |
| 03 | [Validación de las tres reglas](03-deteccion.md) |
| 04 | [Inventario de activos con GLPI](04-inventario-glpi.md) |
| 05 | [Respaldo y recuperación de GLPI](05-respaldos-glpi.md) |
| 06 | [Recuperación de archivos Windows](06-recuperacion-windows.md) |
| 07 | [Resultados y comprobaciones pendientes](07-resultados.md) |

## Flujo de trabajo

```mermaid
flowchart LR
    A[Infraestructura] --> B[Monitoreo]
    B --> C[Detección]
    C --> D[Inventario GLPI]
    D --> E[Respaldos y recuperación]
    E --> F[Resultados]
```

## Cómo utilizar esta carpeta

1. Abrir el primer apartado y avanzar mediante los enlaces Siguiente.
2. Revisar las capturas y resultados observados.
3. Completar las verificaciones pendientes con datos reales.

La guía contiene 26 copias de capturas: se omitieron la captura de reconocimiento RDP y la del XML de reglas; la alerta 100101 se recortó para mostrar sus metadatos. Las dos imágenes de restauración conservan las credenciales ocultas del repositorio anterior. Los comandos de consulta no sustituyen los archivos de configuración originales. Las capturas no acreditan la secuencia temporal exacta ni una instalación completa desde cero.

Para añadirla al README principal, usar `[Guía paso a paso](paso-a-paso/README.md)` cuando ambas carpetas estén en la raíz del repositorio.
