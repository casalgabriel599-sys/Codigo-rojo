# 07. Resultados y comprobaciones pendientes

[Inicio de la guía](README.md) · [Anterior](06-recuperacion-windows.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Paso 28. Consolidar los resultados

| Requisito | Evidencia disponible | Estado |
| --- | --- | --- |
| Ubuntu Desktop y contenedores | Listados y direccionamiento | Documentado |
| Agente Windows activo | Panel Endpoints | Documentado |
| Tres reglas de detección | Alertas 100100, 100101 y 100102 | 3 de 3 con alertas |
| Inventario GLPI | Entidad, equipos, software, red y base | Documentado |
| Recuperación GLPI | Tablas y recuentos restaurados | Documentado parcialmente |
| Integridad de respaldo GLPI | Dos comprobaciones SHA-256 OK | Documentado |
| Recuperación Windows | Tres archivos con tamaños coincidentes | Documentado parcialmente |
| Detección en menos de 5 minutos | Horas de inicio y detección | Pendiente |
| Respuesta activa | Registro de ejecución y resultado | Pendiente |
| Evaluación de postura antes/después | Mediciones comparables | Pendiente |
| Análisis de diez alertas | Triage individual | Faltan siete análisis |
| FortiGate | No utilizado | No implementado |

## Paso 29. Completar las mediciones

| Indicador | Cómo documentarlo | Resultado |
| --- | --- | --- |
| MTTD | Promedio del tiempo entre inicio y detección | Pendiente |
| MTTR | Promedio del tiempo hasta recuperación, con criterio definido | Pendiente |
| RTO | Objetivo de recuperación y comparación con duración real | Pendiente |

## Paso 30. Preparar la defensa

Explicar cómo Ubuntu centraliza el monitoreo, qué función tiene el agente Windows, qué evidencia aporta cada regla, cómo GLPI registra los activos y cómo se comprobaron los respaldos. Reconocer la ausencia de FortiGate y los resultados que todavía no se midieron.

## Alcance de esta guía

Es una reconstrucción ordenada basada en las capturas y en el repositorio anterior, no una bitácora cronológica exacta ni una instalación desde cero. Los comandos de consulta adicionales son recomendaciones. No se incluyen procedimientos de ataque, eliminación de respaldos ni credenciales. Las imágenes son copias para documentación; conserva originales y evidencia sensible fuera del repositorio público.

---

[Inicio de la guía](README.md) · [Anterior](06-recuperacion-windows.md)
