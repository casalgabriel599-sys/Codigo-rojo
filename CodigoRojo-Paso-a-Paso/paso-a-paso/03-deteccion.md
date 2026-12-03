# 03. Validación de las tres reglas

[Inicio de la guía](README.md) · [Anterior](02-wazuh-sysmon.md) · [Siguiente](04-inventario-glpi.md)

> Código Rojo · Clínica Santa Lucía · ITSE 2026

## Paso 8. Revisar las reglas de detección

En el panel de eventos de Wazuh, filtrar por el identificador de cada regla y revisar su descripción, nivel, fecha y clasificación MITRE ATT&CK. El objetivo es documentar alertas existentes sin reproducir acciones destructivas.

| Regla | Nivel | MITRE | Comportamiento observado |
| --- | ---: | --- | --- |
| 100100 | 10 | T1110 | Fallos repetidos de autenticación RDP |
| 100101 | 12 | T1490 | Evento Sysmon relacionado con instantáneas |
| 100102 | 12 | T1486 | Cambios de archivos de prueba detectados por FIM |

## Paso 9. Revisar la alerta 100100

En Threat Hunting, localizar la alerta mediante `rule.id:100100`. Registrar el contexto de autenticación y su severidad. No equivale a una intrusión exitosa.

![Alerta 100100, nivel 10](capturas/deteccion/regla-100100.png)

*Alerta 100100, nivel 10.*
## Paso 10. Revisar la alerta 100101

Filtrar por `rule.id:100101` y comprobar la fuente Sysmon, el nivel y la clasificación. El registro no demuestra por sí solo que se hayan perdido respaldos. La imagen se presenta recortada para centrarse en los metadatos de la alerta.

![Alerta 100101, nivel 12 (recorte de metadatos)](capturas/deteccion/regla-100101.png)

*Alerta 100101, nivel 12 (recorte de metadatos).*
## Paso 11. Revisar la alerta 100102

Filtrar por `rule.id:100102` y comprobar los eventos FIM relacionados con los archivos señuelo. Los cambios registrados no prueban que se haya producido cifrado real.

![Alerta 100102, nivel 12](capturas/deteccion/regla-100102.png)

*Alerta 100102, nivel 12.*
## Paso 12. Registrar el resultado

Las tres reglas cuentan con alertas visibles. Para demostrar el objetivo de detección en menos de cinco minutos, se necesitan las horas de inicio y detección de cada prueba. No se acreditó una respuesta activa ni el tiempo de contención. El archivo XML original de las reglas no fue entregado.

---

[Inicio de la guía](README.md) · [Anterior](02-wazuh-sysmon.md) · [Siguiente](04-inventario-glpi.md)
