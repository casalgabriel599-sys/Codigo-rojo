# Bitácora y lecciones aprendidas

[← Volver al inicio](../README.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Registro reconstruido a partir de capturas

Los registros se agrupan por actividad y no representan cuatro semanas de trabajo comprobadas. Las fechas exactas de ejecución y responsables deben confirmarse con el equipo. Las capturas contienen fechas del 2 y 3 de diciembre de 2026.

| Fecha documentada | Actividad | Resultado | Evidencia |
| --- | --- | --- | --- |
| 2–3 dic. 2026 | Infraestructura Docker y conectividad | Servicios en ejecución | EV-01 a EV-05 |
| 2–3 dic. 2026 | Monitoreo Windows y Wazuh | Un agente activo; alertas visibles | EV-06 a EV-11 |
| 2–3 dic. 2026 | Inventario GLPI | Entidad, equipos, software y red | EV-13 a EV-17 |
| 2–3 dic. 2026 | Respaldo y restauración GLPI | Hashes OK; registros recuperados | EV-18 a EV-24 |
| 2–3 dic. 2026 | Recuperación Windows | Tres archivos de prueba en destino | EV-25 a EV-28 |

## Lecciones aprendidas

El monitoreo centralizado aporta visibilidad, pero una alerta requiere contexto. La existencia de una copia no garantiza su recuperación: se debe verificar la integridad y comprobar el acceso a datos restaurados. La documentación de tiempos y responsables resulta indispensable para demostrar la eficacia del procedimiento. Se deben retirar las credenciales de las evidencias públicas y evitar publicar volcados o datos sensibles.
