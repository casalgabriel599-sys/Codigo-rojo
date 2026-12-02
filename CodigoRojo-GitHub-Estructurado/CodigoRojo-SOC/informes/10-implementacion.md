# Implementación y validación de controles

[← Volver al inicio](../README.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Herramientas y tecnologías

| Herramienta | Función | Estado |
| :--- | :--- | :--- |
| Ubuntu Desktop | Sistema operativo del laboratorio | Utilizado |
| Windows Server 2022 | Endpoint y servidor de archivos | Por verificar |
| Wazuh | SIEM/XDR y monitoreo | Por verificar |
| Sysmon | Telemetría de Windows | Por verificar |
| Docker Compose | Administración de servicios | Por verificar |
| VMware Workstation | Virtualización | Por verificar |
| GLPI | Inventario de activos | Por verificar |
| Wazuh SCA | Evaluación de configuraciones | Por verificar |
| Fedora Linux | Entorno de trabajo | Utilizado |
| Visual Studio Code | Edición del informe Markdown | Utilizado |
| GitHub | Documentación y control de versiones | Publicación pendiente |

## Sistema de monitoreo Wazuh

Wazuh permite recopilar y analizar eventos de seguridad, administrar alertas, supervisar la integridad de archivos y evaluar configuraciones de los equipos.

Para este reto se contempla utilizar sus funciones de monitoreo, correlación de eventos y respuesta defensiva. El estado de instalación y funcionamiento debe respaldarse mediante capturas del dashboard y de los agentes.

**Evidencia:** pendiente de incorporar.

<!-- ![Wazuh Dashboard](../evidencias/wazuh.png) -->

## Monitoreo con Sysmon

Sysmon proporciona registros detallados de actividades del sistema Windows que pueden ayudar a investigar comportamientos anómalos.

| Evento de referencia | Descripción |
| :---: | :--- |
| 1 | Creación de procesos |
| 3 | Conexiones de red |
| 11 | Creación de archivos |
| 13 | Modificación de valores del registro |
| 22 | Consultas DNS |

Estos eventos son ejemplos de telemetría de interés. Su recopilación efectiva depende de la configuración utilizada.

**Evidencia:** pendiente de incorporar.

<!-- ![Sysmon](../evidencias/sysmon.png) -->

## Monitoreo de integridad de archivos (FIM)

El FIM permite detectar cambios en archivos y directorios supervisados. Dentro del escenario, su propósito es ayudar a identificar modificaciones no autorizadas de información crítica.

La validación se realizará únicamente con archivos de prueba, comprobando que las actividades normales de creación, edición o eliminación generen los registros esperados.

**Evidencia:** pendiente de incorporar.

<!-- ![Monitoreo FIM](../evidencias/fim.png) -->

## Indicadores de ransomware

El reto solicita tres reglas personalizadas de detección en Wazuh y una respuesta activa. La siguiente tabla identifica los comportamientos defensivos que deben evaluarse.

| Indicador | Fuente de información prevista | Validación |
| :--- | :--- | :--- |
| Intentos reiterados de acceso fallidos | Registros de Windows y Wazuh | Pendiente |
| Actividad anómala relacionada con respaldos | Sysmon y Wazuh | Pendiente |
| Cambios masivos de archivos | Wazuh FIM | Pendiente |

### Referencia MITRE ATT&CK

| Técnica | Descripción |
| :--- | :--- |
| T1110 | Fuerza bruta |
| T1490 | Inhibición de la recuperación del sistema |
| T1486 | Cifrado de datos para causar impacto |

Una alerta aislada no confirma necesariamente un ataque. Se requiere analizar su contexto y correlacionar los eventos disponibles.

### Registro de reglas y respuesta activa

| Control | ID o nombre real | Evidencia de validación | Estado |
| :--- | :--- | :--- | :--- |
| Regla 1: intentos fallidos de RDP | — | — | Pendiente |
| Regla 2: actividad sobre instantáneas y respaldos | — | — | Pendiente |
| Regla 3: renombrado masivo de archivos | — | — | Pendiente |
| Respuesta activa de contención | — | — | Pendiente |

Incorporar únicamente las configuraciones defensivas realmente utilizadas, sin credenciales ni datos sensibles.


