# Postura de seguridad y reforzamiento

[← Volver al inicio](../README.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Estrategia de reforzamiento (hardening)

Se proponen diez controles priorizados para evaluar y mejorar la postura de seguridad.

| N.º | Control | Antes | Después | Evidencia |
| :---: | :--- | :--- | :--- | :--- |
| 1 | Actualizaciones de seguridad | Sin medir | Sin medir | Pendiente |
| 2 | Políticas de contraseñas | Sin medir | Sin medir | Pendiente |
| 3 | Principio de mínimo privilegio | Sin medir | Sin medir | Pendiente |
| 4 | Revisión de cuentas de usuario | Sin medir | Sin medir | Pendiente |
| 5 | Monitoreo centralizado de eventos | Sin medir | Agente activo y alertas | [EV-06](../evidencias/deteccion/agente-windows.png) |
| 6 | Monitoreo de integridad de archivos | Sin medir | Alerta FIM observada | [EV-11](../evidencias/deteccion/regla-100102.png) |
| 7 | Protección de endpoints | Sin medir | Sin medir | Pendiente |
| 8 | Desactivación de servicios innecesarios | Sin medir | Sin medir | Pendiente |
| 9 | Copias de seguridad y verificación de restauración | Sin medir | Restauración documentada | [EV-24](../evidencias/recuperacion/registros-restaurados.png) |
| 10 | Evaluación de configuraciones de seguridad | Sin medir | Sin medir | Pendiente |

### Comparación de postura

| Sistema | Medición inicial | Medición final | Diferencia |
| :--- | :---: | :---: | :---: |
| Ubuntu Desktop | Pendiente | Pendiente | Sin medir |
| Windows Server 2022 | Pendiente | Pendiente | Sin medir |

Herramientas de evaluación previstas: Wazuh SCA y, cuando corresponda, Lynis o referencias CIS. No se asignan porcentajes sin resultados verificables.



## Hallazgos

Se observan servicios escuchando, monitoreo centralizado, FIM y respaldos. No existen capturas SCA antes y después, por lo que no se puede calcular mejora de postura ni acreditar diez controles aplicados.

### EV-04. Servicios escuchando

Inventario de sockets del host. Permite revisar exposición y servicios; no acredita cierre de puertos.

![Servicios escuchando](../evidencias/infraestructura/servicios-escuchando.png)
