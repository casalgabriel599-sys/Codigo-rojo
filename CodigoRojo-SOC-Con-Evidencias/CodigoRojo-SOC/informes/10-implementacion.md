# Implementación y validación de controles

[← Volver al inicio](../README.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Herramientas confirmadas

| Componente | Evidencia |
| --- | --- |
| Ubuntu Desktop | Uso confirmado por el equipo; interfaz y servicios en capturas |
| Windows Server 2022 | Agente activo en Wazuh |
| Wazuh 4.9.2 | Manager, Indexer y Dashboard en Docker |
| Sysmon y FIM | Eventos recibidos por las reglas 100101 y 100102 |
| Docker y Compose | Listados de servicios |
| GLPI y MariaDB | Contenedores, inventario y restauración |
| ModSecurity, Juice Shop, Suricata, Cowrie | Contenedores en ejecución; integración no demostrada |
| FortiGate | No implementado |

## Detección de precursores

| Regla | Nivel | MITRE | Hallazgo |
| --- | ---: | --- | --- |
| 100100 | 10 | T1110 | Fallos de autenticación RDP |
| 100101 | 12 | T1490 | Actividad relacionada con instantáneas |
| 100102 | 12 | T1486 | Cambios masivos de archivos de prueba |

Las tres reglas generaron alertas visibles. Una alerta no equivale a un ataque consumado. No se ha acreditado la ejecución de una respuesta activa ni el tiempo transcurrido desde cada estímulo hasta la alerta.

## Evidencias técnicas

### EV-03. Servicios de seguridad

Listado de los contenedores activos y puertos publicados. No prueba por sí solo la integración de cada servicio con el SIEM.

![Servicios de seguridad](../evidencias/infraestructura/contenedores-seguridad.png)

### EV-05. Servicios Docker Compose

Listado de servicios Wazuh y GLPI mediante Compose; los archivos originales de configuración no fueron adjuntados.

![Servicios Docker Compose](../evidencias/infraestructura/docker-compose.png)

### EV-06. Agente Windows activo

Wazuh identifica el agente 001 win-server-2022, versión 4.9.2, Windows Server 2022 Standard Evaluation y estado activo.

![Agente Windows activo](../evidencias/deteccion/agente-windows.png)

### EV-07. Resumen de alertas

Panel de las últimas 24 horas: 301 alertas en total, 37 de nivel 12 o superior, 7 fallos y 43 éxitos de autenticación. Los contadores no equivalen a incidentes distintos.

![Resumen de alertas](../evidencias/deteccion/dashboard-alertas.png)

### EV-08. Reglas personalizadas

Captura de las tres reglas locales de detección. Se conserva como evidencia, no como archivo XML exportado.

![Reglas personalizadas](../evidencias/deteccion/reglas-locales.png)

### EV-09. Regla 100100

Alerta por fallos repetidos de autenticación RDP, nivel 10, MITRE T1110.

![Regla 100100](../evidencias/deteccion/regla-100100.png)

### EV-10. Regla 100101

Alerta de Sysmon relacionada con instantáneas de volumen, nivel 12, MITRE T1490. No prueba por sí sola el borrado efectivo de respaldos.

![Regla 100101](../evidencias/deteccion/regla-100101.png)

### EV-11. Regla 100102

Alerta de FIM por cambios masivos de archivos de prueba, nivel 12, MITRE T1486. No acredita cifrado real.

![Regla 100102](../evidencias/deteccion/regla-100102.png)

### EV-12. Validación de laboratorio

Captura de reconocimiento de un servicio RDP en el entorno de pruebas; no acredita intrusión, fuerza bruta exitosa ni contención.

![Validación de laboratorio](../evidencias/deteccion/validacion-rdp.png)
